# knave-commandant

A [Knave](https://github.com/knave-lang/knave) library for building command line programs that follow the common conventions by default. See [docs/design.md](docs/design.md) for the design.

## Install

Add the library to the `libraries` section of your `project.knv`:

```clj
(defproject my-tool
  (libraries
    (knave-commandant :git "https://github.com/KarlHarnois/knave-commandant"
                      :rev "<commit>")))
```

Replace `<commit>` with the commit to pin.

## Usage

A command takes arguments and options:

```clj
(use knave-commandant defcommand parse-args)

(defcommand greet "Greets someone."
  :version "1.0.0"
  (who string :about "Who to greet")
  (:loud switch :short l :about "Greets in capitals"))

(defn main ()
  (let (options (parse-args greet))
    (println "Hello, " (:who options))))
```

`defcli` groups commands under one program, and `defchoice` names a fixed set of values:

```clj
(use knave-commandant defchoice defcli defcommand
                      parse-args)

(defchoice log-format text json)

(defcommand build "Builds the site."
  (dir string :default "." :about "The folder to build"))

(defcommand serve "Serves the site."
  :details "Serves every file under the folder and logs each request."
  (examples "site serve" "site serve --port 9000")
  (:port u16
         :short p
         :default 8000
         :env "SITE_PORT"
         :about "The port to listen on")
  (:format log-format
           :default text
           :about "How to print each request"))

(defcli site "Builds and serves a site."
  :version "1.0.0"
  (:verbose count :short v :about "Logs more with each -v")
  (commands build serve))

(defn main ()
  (match (:command (parse-args site))
    ((site-command/build options)
     (println "Building " (:dir options)))
    ((site-command/serve options)
     (println "Serving on port " (:port options)))))
```

`(one-of text file)` says that a command line must give exactly one of the options `--text` and `--file`:

```clj
(defcommand report-add "Adds a report."
  (id string :about "The item to report on")
  (:text string :about "The text of the report")
  (:file string :value-name path :about "Reads the text from a file")
  (one-of text file))
```

The usage line shows the group as a required choice, `report-add [OPTIONS] (--text <TEXT> | --file <PATH>) <ID>`. Giving neither option, or both, is a usage error. An option in a group cannot also take `:required`, `:default` or `:env`, and a switch in a group cannot start `on`, since each would give the option a value without its flag.

A group can carry help topics, for text that belongs to no single command. Each topic is a name, a one-line summary and a body:

```clj
(defcli site "Builds and serves a site."
  (commands build serve)
  (topics (layout "How the site folder is laid out"
                  "Each page is a folder under `pages/`.")))
```

The group's help lists the topics under `Topics:`, and `site help layout` prints the body. A topic cannot share its name with a command or with `help`.

A program can add its own sections to a command's help page, built at run time, such as the exit codes a command can return. A section has a title and either rows of a term and its description, or prose. Add it to the spec, then pass that spec to `parse-args`:

```clj
(use knave-commandant ->help-section ->section-row
                      section-body with-help-section)

(defn refusals ()
  (->help-section
    :title (str "Refusals")
    :body (section-body/rows
            (vec (->section-row :term (str "3")
                                :description (str "A page has that title"))))))

(defn main ()
  (let (spec (unwrap-or (with-help-section (site-spec)
                                           (ref (vec (str "serve")))
                                           (refusals))
                        (site-spec)))
    (parse-args site spec)))
```

`with-help-section` takes the path of command words below the program, and returns `none` when the path names no command. The rows of a section share the columns of the options above them. A section of prose, `(section-body/prose text)`, wraps to the terminal width. `parse-args-from` takes the spec as its fourth argument.

Each program completes its own command line in bash:

```sh
source <(COMPLETE=bash site)
```

See [examples/serve](examples/serve/src/main.knv) for every kind of parameter, and [examples/site](examples/site/src/main.knv) for nested commands.

## Development

Run each check before you push:

```sh
knave check
knave test
knave fmt --check
knave lint
knave task check-file-lengths
```
