# Serialization methods

method         | binary? | schema? | clj | cljs | notes                                                  | link
-------------- | ------- | ------- | --- | ---- | ------------------------------------------------------ | ----------------------------------------------
java           | ✔       |         | ✔   |      | standard java serialization                            |
edn            |         |         | ✔   | ✔    | `pr-str` + `read-string`                               | [:link:](https://github.com/clojure/tools.reader)
cheshire/json  |         |         | ✔   |      |                                                        | [:link:](https://github.com/dakrone/cheshire)
cheshire/smile | ✔       |         | ✔   |      |                                                        | [:link:](https://github.com/dakrone/cheshire)
nippy          | ✔       |         | ✔   |      |                                                        | [:link:](https://github.com/ptaoussanis/nippy)
transit        |         |         | ✔   | ✔    |                                                        | [:link:](https://github.com/cognitect/transit-clj)
gloss          | ✔       | ✔       | ✔   |      |                                                        | [:link:](https://github.com/ztellman/gloss)
octet          | ✔       | ✔       | ✔   | ✔    |                                                        | [:link:](https://github.com/funcool/octet)
abracad        | ✔       | ✔       | ✔   |      | wrapper around [Apache Avro](https://avro.apache.org/) | [:link:](https://github.com/damballa/abracad)
mikron         | ✔       | ✔       | ✔   | ✔    |                                                        | [:link:](https://github.com/moxaj/mikron)

# Schemas and data

Schemas available at `mikron.benchmark.schema`, data at `mikron.benchmark.data`.

# Results

TODO

# Notes

- you can find all relevant code in the `mikron.benchmark.*` namespaces

- if you believe there's a better way of using library x, please submit a PR!

- JVM benchmarks done by [criterium](https://github.com/hugoduncan/criterium)

- diagrams courtesy of [proto-repl-charts](https://atom.io/packages/proto-repl-charts)
