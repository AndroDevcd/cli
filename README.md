# cli

Command lines for [Sharp](https://github.com/AndroDevcd/Sharp): options, flags, arguments and sub commands declared on
classes with annotations, the parsing rules, the help page and the error messages of Python's
[click](https://github.com/pallets/click) (its `core.py` parser, `formatting.py` and `exceptions.py`, ported one to one),
with [commander](https://github.com/tj/commander.js) read as the second reference. Written entirely in Sharp, no native
code; the classes are read with `std.reflect` while the program runs - nothing is generated.

## Install

```
hone install github.com/androdevcd/cli
```

```
import ( cli )
```

Needs Sharp 0.8.0 or newer.

## Use

A class with `@command` is a command, its annotated fields are what the command line may say, `run()` is what happens:

```
import ( std.io, cli )

enum mode { dev, prod }

@command("serve", "Serve the folder over HTTP.")
class serve {
    @option("port", "p", "The port to listen on") @env("PORT") @show_default port : long = 8080;
    @flag("verbose", "v", "Say what is served")                       verbose : bool = false;
    @option("mode", "m", "Which configuration to use")                 mode : mode = mode.dev;
    @option("tag", "t", "A tag for the log; may be repeated")          tags : list<string> = new list<string>();
    @argument("folder", "The folder to serve") @optional               folder : file = new file(".");

    def run() : long {
        if(!folder.exists()) { cli.fail("no such folder: " + folder.path); }
        println("serving " + folder.path + " on port " + port + " in " + mode.to_string() + " mode"
            + (verbose ? " (verbose)" : "") + ", tags: " + io_strings.join(tags, ","));
        return 0;
    }
}

@command("build", "Build the site into the output folder.")
class build {
    @option("out", "o", "Where the files go")   out : file = new file("dist");
    @count("verbose", "v", "More output, up to -vvv") @range(0, 3) verbosity : long = 0;

    def run() {
        println("building into " + out.path + " with verbosity " + verbosity);
    }
}

def main(args: string[]) {
    code := cli.run(args) {
        it.name("mytool");
        it.version("1.0.0");
        it.help("A small site tool.");
        it.command<serve>();
        it.command<build>();
    };
    exit(code);
}
```

```
$ mytool serve -p 9000 -v -t a -t b --mode prod .
serving . on port 9000 in prod mode (verbose), tags: a,b

$ mytool serve --help
Usage: mytool serve [OPTIONS] [FOLDER]

  Serve the folder over HTTP.

Positional arguments:
  [FOLDER]  The folder to serve

Options:
  -p, --port INTEGER     The port to listen on  [default: 8080]
  -v, --verbose          Say what is served
  -m, --mode [dev|prod]  Which configuration to use
  -t, --tag TEXT         A tag for the log; may be repeated
  --help                 Show this message and exit.

$ mytool serve --prot 1
Usage: mytool serve [OPTIONS] [FOLDER]
Try 'mytool serve --help' for help.

Error: No such option '--prot'. Did you mean '--port'?

$ mytool serve nowhere
Error: no such folder: nowhere
```

`cli.run(args) { ... }` gives the exit code: 0 when the command ran (or `--help` / `--version` were answered), 2 for a
usage error, 1 when `run()` threw a `cli_exception` (`cli.fail("...")`), or what a `run()` that returns a number returns.
A program of one command is `cli.run<serve>(args)`. The block receives the program as `it`; `cli.program { ... }` makes
one without running it (`it.width(60)`, `it.defaults_shown()`, `it.help_option("-h", "--help")`, `it.output(o)`).

The parsing rules are click's: `--name value`, `--name=value`, `-n value`, `-nvalue`, `-abc` for three short flags, the
last occurrence of an option wins unless the field is a list (then every occurrence is kept), `-vvv` counts, `--no-flag`
switches a flag off, `--` ends the options, a negative number is a value, an argument that takes the rest and the
arguments after it are filled from the right.

The annotations, their values by position or all of them by name (`@option(name: "port", help: "...")`):

| | |
|---|---|
| `@command(name, help)` | on the class; without a name the class's name (`_` as `-`); the first sentence of the help is its line in the parent's commands table |
| `@option(name, short_name, help)` | an option with a value; without a name the field's name; a one-letter name is `-f`, `"++foo"` or `"/debug"` are taken as written |
| `@flag(name, short_name, help)` | a `bool` switched on by its name |
| `@off(name, short_name)` | with `@flag`: what switches it off (`"no-color"` is `--no-color`) |
| `@count(name, short_name, help)` | a whole number that counts the occurrences |
| `@argument(name, help)` | a positional value, required unless `@optional` or `@rest` |
| `@takes(2)` | with `@option` or `@argument` on a list field: two values at a time (`--point 1 2`) |
| `@rest` | the argument takes everything that is left, zero or more (`@required`: one or more) |
| `@optional` | the argument may be left out; the field keeps its value |
| `@required` | the option must be given |
| `@choices({"dev", "prod"})` | the texts a value may be; an enum field has its names as choices anyway |
| `@case_insensitive` | the choices match in any case; the choice as it is written is what the field gets |
| `@env("PORT")` | the environment variable that stands in when the option or argument is not given |
| `@range(0, 3)`, `@at_least(1)` | the bounds of a number: "4 is not in the range 0<=x<=3." |
| `@show_default` | the help ends with `[default: ...]` |
| `@metavar("FILE")` | the placeholder in the help instead of `INTEGER`, `TEXT`, `FLOAT`, `BOOLEAN`, `FILENAME` or the choices |
| `@hidden` | left out of the help: a field, or a whole command class |
| `@parent` | in a sub command: the field gets the object of the command above it |

A value's type is the field's: `long` (and the other whole kinds) is an integer, `double` a float, `bool` a boolean
(`1/0`, `true/false`, `yes/no`, `on/off`, `t/f`, `y/n`), `string` text, a `file` a path, an enum one of its names, and a
`list<...>` of those for an option that may be repeated or an argument of several values. A class with `@command` may hold
sub commands: `it.command<remote>() { it.command<add>(); it.command<remove>(); }`; a parent's `run()` runs before the sub
command's. Help, the version and the errors go to a `cli_output` - the console unless `output(o)` says otherwise; a
`captured_output` keeps them for a test. The help is 78 columns wide unless `width(n)` says otherwise (Sharp cannot ask
the terminal for its size; click uses the terminal's width up to 80, less two).

Errors in the declarations (two options with one name, an optional argument before a required rest, a field whose type
cannot hold a value) are `illegal_state_exception`s with click's words, thrown when the program is built.

## Tests

```
sharpc -p <this folder> -tests -run
```

91 tests in the groups `cli.basic`, `cli.options`, `cli.arguments`, `cli.commands` and `cli.formatting`: click's
`tests/test_basic.py`, `test_options.py`, `test_arguments.py`, `test_commands.py` and `test_formatting.py` as named
rows (one test per rule, every failing row listed), including the help pages compared line by line at a given width,
the text wrapper (Python's `TextWrapper` with `break_long_words` and `break_on_hyphens` off), the short help
(`textwrap.shorten`) and "Did you mean" (`difflib.get_close_matches`).

## What is not here

- Prompting (`prompt=`, `confirmation_prompt`, `hide_input`), progress bars, pagers (`echo_via_pager`), `edit`, `launch`,
  `getchar`, colours and styles, and shell completion (bash / zsh / fish) - the `termui` and `shell_completion` parts of
  click are not ported; `std.io.console` has prompts and colours of its own.
- Options with an optional value (`is_flag=False, flag_value=...`) and feature switches (several flags sharing one
  variable with `flag_value`); `nargs` on an option combined with `multiple` is one thing here (a list field collects
  every value).
- A default that is "unset" (click's `None`): a Sharp field always has a value, so an option that is not given keeps the
  field's; `@required` is the way to insist on one. Nullable numbers (`long?`) are not written.
- `default_map`, `auto_envvar_prefix` (an environment variable has to be named with `@env`), `token_normalize_func`,
  `ignore_unknown_options`, `allow_extra_args`, chained groups (`chain=True`), `invoke_without_command`, result
  callbacks, `ctx.invoke` / `ctx.forward`, parameter callbacks, custom parameter types (a value is one of the field types
  above), `click.Path`'s checks (`exists`, `dir_okay`, ...: a `file` field holds the path, the command checks), `DateTime`,
  `UUID`, `Tuple` types, `IntRange`'s clamping, deprecation marks, epilogs, `no_args_is_help` as a setting (a command with
  sub commands shows its help when given nothing, as click's groups do; a plain command runs).
- A command is a class with a `run()` without parameters: no parameters are passed to it, the values are in its fields.
- Of click's tests: the ones about those features, and those about Python itself (identifier names, `repr`, custom
  classes, `__call__`, the `standalone_mode` flag) are left out; the rows that depend on Python's `float` printing
  (`42.0`) or `True` are written in Sharp's spelling (`42`, `true`).

## License

Apache 2.0, see LICENSE.

The parser, the help layout, the error messages and the tests are a port of click, Copyright 2014 Pallets, released
under the BSD 3-Clause License; its notice is in NOTICE.
