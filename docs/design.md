# knave-commandant: design notes

A Knave library for building command line programs that follow the
common conventions by default. This document records the conventions the
library follows and the decisions behind its shape. The code holds the
data shapes: start at `src/spec/shapes.knv` and the two programs under
`examples/`.

## 1. What a well-behaved CLI does

Sources: the POSIX Utility Syntax Guidelines, the GNU Coding Standards
(`--help`, `--version`, long options), and clig.dev. The library should do
everything in the "default" column without the author writing anything.

| Area | Convention | Library behaviour |
| --- | --- | --- |
| Help | `-h` and `--help` on every command and subcommand, plus `prog help <sub>` | default, cannot be turned off |
| Help topics | `prog help <topic>` prints a page that belongs to no single command, as `git help <guide>` does | `(topics ...)` on a group |
| Help output | goes to stdout, exits 0, shows description, usage, arguments, options, subcommands, and each default and env var | default |
| Version | `-V` and `--version` at the root only | default when the app declares a version |
| Long options | kebab-case, `--name value` and `--name=value` | default |
| Short options | one character, `-p 80`, `-p80`, bundled switches `-abc` | opt in per option, `-h` and `-V` reserved |
| End of options | `--` ends option parsing, `-` is a positional meaning stdin | default |
| Ordering | options may come before or after positionals | default |
| Booleans | `--color` on, `--no-color` off when the default is on | default for switches whose default is true |
| Repeats | `-vvv` counts, `--tag a --tag b` and `--tag a,b` collect, `<FILE>...` repeats, any other option given twice is a usage error | `count` and `(vec t)` types, `:delimiter` |
| Conflicts | two options that cannot be given together are a usage error | `:conflicts-with` per option |
| One of | a set of options of which exactly one must be given, shown as `(--a <A> \| --b <B>)` in the usage line | `(one-of a b)` per command |
| Placeholders | values in capitals, as in `--port <PORT>` and `[PATH]` | default |
| Choices | fixed set of values, listed in help and in the error | enum value types |
| Env vars | flag beats env var beats default, both shown in help | `:env` per option |
| Required | positionals are required, options are optional | `:required true` on an option, an `option` type on an argument |
| Usage errors | message on stderr, one usage line, "try --help", exit 2 | default |
| Typos | an unknown name gets a tip, as in "a similar option exists: `--port`" | default, for options and subcommands |
| Exit codes | 0 ok, 1 failure, 2 usage, 130 on Ctrl-C | 0 and 2 built in, and 70 for a broken spec. The app maps its own errors and signals |
| Streams | data on stdout, messages on stderr | help to stdout, errors to stderr |
| Abbreviations | no guessing of subcommand prefixes | never, so new commands never break old scripts |
| Secrets | not passed as flag values | `:env` lets a secret come from the environment. Nothing warns about an option that holds one |
| Completion | Tab completes commands, options and fixed values | default for bash: `source <(COMPLETE=bash prog)` |
| Extras | man page or markdown help generated from the same spec | not built yet, the spec value allows it |

## 2. Libraries worth borrowing from

| Library | Style | What to take |
| --- | --- | --- |
| clap (Rust) | builder API plus derive on structs and enums | A struct is a command, an enum is a set of subcommands, doc comments become help. Closest fit, since Knave compiles to Rust. |
| Cobra (Go) | tree of command structs | Persistent (global) flags inherited by subcommands, completion and doc generation from the tree. |
| Click and Typer (Python) | decorators, Typer reads the function signature | A command is a function and its parameters are the flags. This is what Knave's `deftask` does. |
| Swift ArgumentParser | property wrappers `@Argument`, `@Option`, `@Flag` | A `validate` step after parsing, separate from the run step. |
| optparse-applicative (Haskell) | applicative parser combinators | Parsers compose and help is derived from the parser. Elegant, but needs higher-kinded types that Knave lacks. |
| tools.cli and babashka.cli (Clojure) | the spec is plain data, the result is a map | Spec as data, a dispatch table of `{:cmds [...] :fn f :spec ...}`. The closest Lisp model. |
| Racket `command-line` | one macro form | A single declarative form that reads like the help page. |
| docopt | the help text is the spec | Nice to read, fragile to maintain. Skip. |
| oclif (Node) | one file per command, discovered from a folder | Matches how `deftask` finds tasks under `tasks/`. |

The common winner across them: describe the CLI once, as data, and derive
the parser, the help, the errors, and the completions from that one
description. clap derive adds the part Knave needs most: the parse result is
a typed struct or enum, not a map of strings.

## 3. Two layers

Knave code prefers data over functions over macros, with a macro only
where it binds names. That gives two layers.

**Layer 1: the spec is a value, and parsing is a pure function.** A
`command-spec` describes a command: its arguments, its options and its
subcommands. `(parse-line spec env words)` returns the matches
or an `early-exit`: the text to print, the stream to print it on and
the exit code. Nothing in this layer reads the process, so every case
is a plain test. Programs that build their command line at run time use
this layer directly, and `with-help-section` and `with-topic-section`
add help sections to a spec value before it is parsed.

**Layer 2: `defcommand` and `defcli` bind typed names.** One declaration
gives a struct with a typed field per parameter, the spec and the
conversion from matches. `defcli` groups commands into an enum, with
global options and nested groups. The macros only write layer 1 values,
so anything they express can also be built by hand.

Two entry points sit on top. `parse-args` reads the process, prints
help, versions and usage errors, and exits with 0, with 2 for a usage
error or with 70 for a mistake in the spec. `parse-args-from`
does none of that and returns the typed value or the `early-exit`, for
a program that decides itself when to print and exit, or that tests its
command line. `(exit-early stop)` prints an `early-exit` and exits,
which is all `parse-args` adds.

## 4. Layout

`src/` follows a command line through the library:

| Folder | Stage |
| --- | --- |
| `spec/` | what a command is, the built-in options, and the checks on a spec |
| `scan/` | words to tokens to the options and words found, descending into subcommands |
| `resolve/` | what was found to matches: arguments, defaults, env vars, conflicts |
| `values/` | matches to typed values, with the function that reads one text of each type |
| `errors/` | the usage errors, their report and the "similar name" tips |
| `help/` | the usage line, the help page and the page of a help topic |
| `complete/` | what can complete the word under the cursor, and the bash script that asks |
| `macros/` | `defcommand`, `defcli`, `defchoice` |

`spec/`, `scan/`, `resolve/` and `values/` are the pipeline, in that
order. `errors/` names the errors each of them returns, and
`values/matches.knv` holds the matches `resolve/` builds. `help/`,
`complete/` and `macros/` read the pipeline and nothing in it reads
them. Two modules reach forward: `spec/checks.knv` takes the conflict
rule from `resolve/`, and `errors/report.knv` takes the usage line from
`help/`.

Five modules sit outside the folders. `parse.knv` joins the stages.
`command-line.knv` turns each outcome of a parse into a value or an
`early-exit`, and `run.knv` is the only module that touches the
process.
`env.knv` holds the variables a parse reads, and `sequence.knv`
a vector helper two stages share. `tests/` mirrors `src/` file for
file, and `tests/e2e-tests.knv` goes through the public interface.

## 5. Decisions

1. **Help and version are built in and reserved.** Every command takes
   `-h` and `--help`, and `-V` and `--version` when it declares a version.
   A spec or a `defcommand` that defines one of those names is rejected.
   They live in one table, `spec/builtins.knv`.
2. **`help <command>` exists only in programs with subcommands**, next to
   `<command> --help`, as git, cargo and clap do. A command named `help`
   is rejected.
3. **Global options work before or after the command name.** Each
   subcommand's spec gains its parent's options, and scanning switches
   spec at the command word, so each command reads its own short options.
4. **No prefix matching** of options or commands. Adding a name would
   otherwise break scripts that relied on a prefix.
5. **`:env` takes one name or a list**, tried in order, after the flag
   and before the default.
6. **One `presence`** (`required`, `optional`, `defaulted`) serves
   arguments and options. Whether an argument repeats is a separate
   `repetition`.
7. **Spec mistakes are found before parsing.** Every entry point
   validates the spec first, and a mistake is an `early-exit` with
   code 70, so a broken spec never looks like a user error.
8. **Help takes the width as a parameter.** `command-line.knv` reads
   `COLUMNS` from the environment value and falls back to 80, so help
   text stays pure.
9. **`defcommand` keeps its own grammar.** It reads like `deftask`'s (a
   symbol is an argument, a keyword is an option) without accepting a
   `deftask` parameter list. A second grammar for the same parameter
   would cost more than rewriting a task once. `deftask` itself is
   untouched: the prelude cannot depend on a git library.
10. **`parse-args` is a macro, not a generated function.** A generated
    `run-<name>` per command was unused in every `defcli` program and
    tripped the unreachable-definition lint.
11. **The program completes its own command line.** With `COMPLETE=bash`
    in the environment, `prog` prints a bash script, and
    `prog -- <words>` prints what can complete the last word. The script
    is a fixed stub that calls the program on each Tab, so the logic is
    written once, in Knave, as a pure function of the spec. An
    environment variable is the trigger because a `completions` command
    would be read as the first argument of a program without
    subcommands. The request is answered by the pure parse, so a
    program that calls `parse-args-from` completes like one that calls
    `parse-args`.
12. **Completion never fails on a half-written line.** It skips unknown
    words and options. A value or an argument without choices completes
    as a path, through bash's own completion. Only bash is supported:
    bash shows no descriptions, so candidates carry none.
13. **A group run without a command prints its help, on stderr, with
    exit code 2.** The line is incomplete, so it fails like every other
    usage error, and the help shows which commands exist. `--help`
    still prints on stdout with exit code 0. POSIX only asks for a
    non-zero status, and Click, clap and argparse all use 2 here.
14. **A parse that does not give a value gives one `early-exit`.** Help,
    a version, a usage error, a completion reply and a broken spec all
    come back as the same struct: `:text`, `:stream` and `:code`. The
    caller never has to work out which case it is, what to print or how
    to exit. clap's `Error`, argh's `EarlyExit` and bpaf's
    `ParseFailure` have the same shape. `examples/greet` uses this
    entry point, so CI runs it.
15. **An `early-exit` also says why, as data.** Its `:reason` is a
    `stop-reason`: help with the command path, a version, a completion
    reply, a usage error with its path and its `cli-error`, or a spec
    mistake. A program that prints its own way, such as JSON, reads the
    reason and never parses `:text`, and `error->message` gives the
    error as one sentence. clap does the same with `Error::kind`. The
    usage error is the library's own `cli-error`, not a copy made for
    callers, so a new case there breaks an exhaustive `match` on it.
16. **A value is read by a plain function, not a trait.** A parameter of
    a built-in type needs nothing: `(:port u16)`. A `defchoice` writes
    `text->name` and `name-names` beside its enum, and `defcommand`
    finds them by name. A program's own type gives its function:
    `(:label label :parse text->label)`. A trait made every program
    write an `impl` for what is one function, so there is none. The
    macro cannot tell a program's own type from a choice, so a missing
    `:parse` shows as "cannot find `text->label`". A `defchoice` used
    from another module shows the same error until its two functions
    are imported with it.
17. **A reader can say why it refuses a text.** It returns the value,
    or `(err none)`, or `(err (some reason))`. Without a reason the
    error is the plain "invalid value `abc` for `--port`". With one it
    reads "invalid value `abc` for `--port`: expected a whole number
    from 0 to 65535". Each built-in type gives its own reason and a
    `defchoice` names its cases. The reason replaces the old "possible
    values" tip, so one sentence carries the whole error, for a
    terminal and for a program that prints JSON.
18. **The two entry points are `parse-args` and `parse-args-from`.**
    `(parse-args name)` reads the process and exits on help or an
    error, and nearly every program calls it, so it has the plain name,
    as `parse` does in clap and `parse_args` in argparse.
    `(parse-args-from name env words)` is the pure one, for
    tests and for a program that prints its own way. "Run" was wrong
    for the first: the library parses, and the program runs.
19. **A group can hold help topics.** A topic is a name, a one-line
    summary and a body, in the spec's `:topics`. The group's help lists
    them under `Topics:` in the same columns as its commands, and
    `help <topic>` prints the topic's page on stdout with exit 0, as an
    `early-exit` whose reason is `topic` with the path. Like a command,
    a topic of a nested group is reached as `help <group> <topic>`.
    `help <word>`
    tries the commands first, then the topics, so a topic named like a
    command or like `help` is a spec mistake, as is a repeated topic
    and a topic on a command without subcommands, where no `help`
    command could show it. Completion offers the topics after `help`
    only, since a topic is not a command.
20. **A program adds help sections as data, not as a callback.** A
    `help-section` is a title and either rows of a term and a
    description or prose, in the spec's `:sections`. The page prints
    them after the options, in order, and their rows share the columns
    of the built-in sections. A program computes them at run time,
    adds them with `with-help-section` at a path of command words, and
    hands the spec to `parse-args` or `parse-args-from`, which take it
    in place of `(name-spec)`. A callback would make help depend on
    code the spec cannot show, and the spec could no longer be
    compared or printed as a value.
21. **A one-of group is a list of option names on the command.** The
    spec's `:one-of-groups` holds each group, and `(one-of text file)`
    in `defcommand` writes one. A command line must give exactly one
    option of each group: none is the usage error `missing-one-of`,
    and two is the same `conflicting-options` error as a conflict, with
    the options in the order written. Like a conflict, it counts the
    flags written on the command line, not environment variables or
    defaults, and a switch given as `--no-x` is not given.
    The usage line shows each group after the required options and
    before the arguments, as `(--text <TEXT> | --file <PATH>)`, so it
    keeps the order the usage line already had. These are spec
    mistakes: a group of fewer than two options, a name that is not an
    option or that the group repeats, a `:required` option in a group,
    an option that gets a value without its flag (a default, an env var
    or a switch that starts on), which would hand the program a second
    value from a group that promises one, and a group on a command
    with subcommands, where no command line is checked against it. A
    group lives on the command and not on each option, so one list
    names it once and the macro needs no cross-references.
22. **A switch is given at most once.** `-xx` and `--x --no-x` are
    `repeated-option`, so the last flag never wins silently.
23. **A topic's page is its text, or its summary then help sections.**
    A topic's `:body` is a `topic-body`: `text`, printed as written,
    or `sections`, a vector of the same `help-section` values a command
    page takes. A sections page prints the summary line, then each
    section through `help/sections.knv`, so rows share one term column,
    and rows and prose wrap to `COLUMNS` with the indent of a command
    page. A text page keeps the output of a topic before sections
    existed, byte for byte, so no program's help changes. In `defcli`,
    `(name "summary" "body")` writes a text topic and `(name "summary")`
    a sections topic with no sections yet. A program adds them at run
    time with `with-topic-section`, at the words `help` takes, as
    `with-help-section` adds sections to a command. A text topic takes
    no section, and `with-topic-section` returns `none` for it, as for
    words that name no topic: appending a section to prose written for
    a whole page would print a page nobody wrote. There is no static
    form for sections in `defcli`: rows such as exit codes come from
    the program's own data, and a second grammar for sections would
    copy the one that values already have.

## 6. Limits from the compiler

These shape the code today. Each has an issue on knave-lang/knave.

| Limit | Effect here | Issue |
| --- | --- | --- |
| A module that imports `code` cannot define runtime functions of the same names | macro modules are separate from runtime modules | |
| Field inference looks at every struct in the program | functions that read a common field name, such as `:name`, declare their types, and an application may need to as well | #778 |
| A case pattern can resolve to the wrong enum when two share a case name | patterns on such enums are qualified | #777 |
| The prelude cannot read env vars, and `exit` returns unit | two `rust` forms in `run.knv` | #773, #774 |
| `fmt` needs fetched libraries to see their macro shapes | CI runs `knave check` before `knave fmt --check` | #769 |
