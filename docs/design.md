# knave-commandant: design notes

The reasons behind the library's shape. The code holds the shapes and the behavior.

## Layers

The spec is a value and parsing is a pure function, so every case is a plain test and a program can build its command line at run time. `defcommand` and `defcli` only write spec values, so anything they express can also be built by hand. `parse-args` is the only entry point that touches the process.

`help/`, `complete/` and `macros/` read the pipeline (`spec/`, `scan/`, `resolve/`, `values/`), and nothing in the pipeline reads them.

## Decisions

1. **Help and version names are reserved**, so a program cannot shadow the conventions every user expects.
2. **`help <command>` exists only in groups**, as in git, cargo and clap. A command named `help` would hide it.
3. **No prefix matching** of options or commands: adding a name would break scripts that relied on a prefix.
4. **Spec mistakes exit 70 before parsing**, so a broken spec never looks like a user error.
5. **Help takes the width as a parameter**, so help text stays pure.
6. **`defcommand` keeps its own grammar.** Accepting `deftask` parameter lists would add a second grammar for the same parameter, and the prelude cannot depend on a git library.
7. **`parse-args` is a macro**, because a generated `run-<name>` per command went unused in every `defcli` program and tripped the unreachable-definition lint.
8. **The program completes its own command line**, so completion logic is written once in Knave. An environment variable triggers it because a `completions` command would read as the first argument of a program without subcommands.
9. **Completion never fails on a half-written line**, and only bash is supported: bash shows no descriptions.
10. **A group run without a command exits 2 on stderr**, because the line is incomplete. Click, clap and argparse do the same.
11. **Every stop is one `early-exit` with a `stop-reason`**, so a caller never parses `:text` to learn what happened. The usage error is the library's own `cli-error`, so a new case breaks an exhaustive `match` on purpose.
12. **A value is read by a plain function, not a trait.** A trait made every program write an `impl` for one function.
13. **A reader can give a reason for refusing a text**, so one sentence carries the whole error for a terminal and for JSON.
14. **Help sections are data, not a callback**, so the spec can still be compared and printed as a value.
15. **A one-of group lives on the command, not on each option**, so one list names it and the macro needs no cross-references. An option that gets a value without its flag cannot join a group, since the group promises one value.
16. **A switch given twice is an error**, so the last flag never wins silently.
17. **A topic's text body prints as written**, so existing topics keep their exact output. A text topic takes no section, because appending to prose written as a whole page prints a page nobody wrote. `defcli` has no static form for sections: rows such as exit codes come from the program's data.
18. **An early exit lists the switches that were on when the parse stopped**, so a program can answer help or an error in the form a switch such as `--json` asks for, whatever spelling the user wrote. Each switch is settled from its flags, then its environment variables, then its default, as a full parse settles it, so `--no-json` and an environment variable mean the same in both. Only the flags the scan read count: a switch written after the word that stopped the scan, as in `-h -j` or `help build -j`, is not on, because the scan never reads past that word. The rest of a short cluster that stops the scan is still read for switches, so `-hj` means what `-jh` means. A completion and a broken spec list no switch, since neither reads the line. The field is a list of long names, so the exit stays one plain value and `switch-on?` only searches it.

## Limits from the compiler

| Limit | Effect here | Issue |
| --- | --- | --- |
| A module that imports `code` cannot define runtime functions of the same names | macro modules are separate from runtime modules | |
| Field inference looks at every struct in the program | functions that read a common field name, such as `:name`, declare their types | #778 |
| A case pattern can resolve to the wrong enum when two share a case name | patterns on such enums are qualified | #777 |
| The prelude cannot read env vars, and `exit` returns unit | two `rust` forms in `run.knv` | #773, #774 |
| `fmt` needs fetched libraries to see their macro shapes | CI runs `knave check` before `knave fmt --check` | #769 |
