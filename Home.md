Welcome to the clash wiki!

## Getting Started

1. Install Leiningen (for cli/repl): https://leiningen.org/
2. Create a new project (provide a 'project-name'): `lein new 'project-name'`
3. Update **project.clj**
```clojure
(defproject clash "0.1.0-SNAPSHOT"
  :description "A Clojure project doing something..."
  :url ""
  :license {:name "todo"  :url "" }
  :scm {:name "git" :url "" }
  :dependencies [[org.clojure/clojure "1.8.0"]
                 [clash "1.4.1"]]
  :plugins [[lein-ancient "0.6.10"]]
  :jvm-opts ["-Xms256m" "-Xmx256m"]
  :repl-options {:init (do
                         (load-file "src/project-name/core.clj")
                         (use 'project_name.core)
                         (use 'clash.tools)
                         (use 'clash.core)
                         (use 'clash.pivot)
                         (use 'clash.text_tools)
                         (use 'clash.command)
                         (use 'clash.example.web_shop_example)
                         (use 'clash.example.web_shop_example_test)
                         (defn load-local-resource
                           [logfile]
                           (str (System/getProperty "user.dir") logfile))

                         (println "Loaded 'clash' resources")
                         )} 
)
```
4. Update **src/project-name/core.clj**
```clojure
(ns project_name.core
  (:require [clash.core :as c]
            [clojure.string :as s]))
```
5. Add structure and parser
```clojure
;; Sample line
; "2017-05-11T07:00:00.000|field1|field2|field3|field4|field5"

; A pre-defined structure to extract from a line
(defrecord Structure [time session message])

; A function to parse data from a line
(defn parser
  "Parse some of the fields from a simple line structure."
  [line]
  (let [[time _ session _ _ message] (s/split line #"\|")]
  (->Structure time session message)
  ) )
```
6. Launch the command line/repl `lein repl`
```clojure
; Transform the input into an in-memory structure
user=> (def data (c/transform-lines "full/path/to/input/file.txt" parser))
```