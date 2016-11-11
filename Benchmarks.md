# Serialization methods

method         | binary? | schema? | clj | cljs | notes                                                  | link
-------------- | ------- | ------- | --- | ---- | ------------------------------------------------------ | ----------------------------------------------
java           | ✔       |         | ✔   |      | standard java serialization                            |
edn            |         |         | ✔   | ✔    | `pr-str` + `read-string`                               | [🔗](https://github.com/clojure/tools.reader)
cheshire/json  |         |         | ✔   |      |                                                        | [🔗](https://github.com/dakrone/cheshire)
cheshire/smile | ✔       |         | ✔   |      |                                                        | [🔗](https://github.com/dakrone/cheshire)
nippy          | ✔       |         | ✔   |      |                                                        | [🔗](https://github.com/ptaoussanis/nippy)
transit        |         |         | ✔   | ✔    |                                                        | [🔗](https://github.com/cognitect/transit-clj)
gloss          | ✔       | ✔       | ✔   |      |                                                        | [🔗](https://github.com/ztellman/gloss)
octet          | ✔       | ✔       | ✔   | ✔    |                                                        | [🔗](https://github.com/funcool/octet)
abracad        | ✔       | ✔       | ✔   |      | wrapper around [Apache Avro](https://avro.apache.org/) | [🔗](https://github.com/damballa/abracad)
mikron         | ✔       | ✔       | ✔   | ✔    |                                                        | [🔗](https://github.com/moxaj/mikron)

# Schemas and data

Schemas available at `mikron.benchmark.schema`, data at `mikron.benchmark.data`.

# Results

TODO

# Notes

- you can find all relevant code in the `mikron.benchmark.*` namespaces

- if you believe there's a better way of using library x, please submit a PR!

- JVM benchmarks done by [criterium](https://github.com/hugoduncan/criterium)

- diagrams courtesy of [proto-repl-charts](https://atom.io/packages/proto-repl-charts)
