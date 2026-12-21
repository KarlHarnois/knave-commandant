# knave-commandant

A [Knave](https://github.com/knave-lang/knave) library for building command line programs that follow the common conventions by default. See [docs/design.md](docs/design.md) for the design.

## Install

```clj
(defproject my-tool
  (libraries
    (knave-commandant :git "https://github.com/KarlHarnois/knave-commandant"
                      :rev "<commit>")))
```

## Usage

```clj
(use knave-commandant defcommand parse-args)

(defcommand greet "Greets someone."
  (who string :about "Who to greet")
  (:loud switch :short l :about "Greets in capitals"))

(defn main ()
  (println "Hello, " (:who (parse-args greet))))
```

`parse-args-from` returns help, a version or a usage error as an `early-exit` value. `(switch-on? stop "json")` says whether `--json` was on when the parse stopped.

See [examples/](examples) for groups of commands, choices and every kind of parameter.

## Development

```sh
knave check
knave test
knave fmt --check
knave lint
knave task check-file-lengths
```
