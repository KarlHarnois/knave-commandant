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

See [examples/](examples) for groups of commands, choices and every kind of parameter.

### Help topics

A `defcli` can list help topics, which `help <topic>` prints. A topic with a body prints the body as written. A topic without a body prints its summary, then the help sections the program adds at run time with `with-topic-section`. A section of rows lines up in columns like the Options section of a command's help.

```clj
(defcli site "Builds and serves a static site."
  (commands build serve)
  (topics (layout "How the site folder is laid out"
                  "Each page is a folder under `pages/`.")
          (exit-codes "What each exit code means")))

(defn exit-codes ()
  (->help-section :title (str "Codes")
                  :body (section-body/rows
                          (vec (->section-row :term (str "0") :description (str "Done"))
                               (->section-row :term (str "2") :description (str "The command line was wrong"))))))

(defn main ()
  (prn (parse-args site (unwrap-or (with-topic-section (site-spec)
                                                       (ref (vec (str "exit-codes")))
                                                       (exit-codes))
                                   (site-spec)))))
```

[examples/site](examples/site/src/main.knv) shows both kinds of topic.

## Development

```sh
knave check
knave test
knave fmt --check
knave lint
knave task check-file-lengths
```
