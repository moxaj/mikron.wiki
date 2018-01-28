# Serialization methods

method                                                | binary? | schema? | clj | cljs | notes
----------------------------------------------------- | ------- | ------- | --- | ---- | ------------------------------------------------------
java                                                  | x       |         | x   |      | standard java serialization
[edn](https://github.com/clojure/tools.reader)        |         |         | x   | x    | `pr-str` + `read-string`
[cheshire/json](https://github.com/dakrone/cheshire)  |         |         | x   |      |
[cheshire/smile](https://github.com/dakrone/cheshire) | x       |         | x   |      |
[nippy](https://github.com/ptaoussanis/nippy)         | x       |         | x   |      |
[transit](https://github.com/cognitect/transit-clj)   |         |         | x   | x    |
[gloss](https://github.com/ztellman/gloss)            | x       | x       | x   |      |
[octet](https://github.com/funcool/octet)             | x       | x       | x   | x    |
[abracad](https://github.com/damballa/abracad)        | x       | x       | x   |      | wrapper around [Apache Avro](https://avro.apache.org/)
[mikron](https://github.com/moxaj/mikron)             | x       | x       | x   | x    |
[protobuf](https://github.com/google/protobuf)        | x       | x       | x   |      | used with interop

# Schemas and data

Schema definitions can be found in the `mikron.benchmark.schema` namespaces, data in the `mikron.benchmark.data` namespace.

# Results

## [`doubles`](https://github.com/moxaj/mikron/blob/master/benchmark/cljc/mikron/benchmark/schema.cljc#L10)

## [`quartet`](https://github.com/moxaj/mikron/blob/master/benchmark/cljc/mikron/benchmark/schema.cljc#L17)

## [`snapshot`](https://github.com/moxaj/mikron/blob/master/benchmark/cljc/mikron/benchmark/schema.cljc#L34)

## [`snapshot2`](https://github.com/moxaj/mikron/blob/master/benchmark/cljc/mikron/benchmark/schema.cljc#L69)

# Notes

- you can find all relevant code in the `mikron.benchmark.*` namespaces

- if you believe there's a better way of using library x, please submit a PR!

- JVM benchmarks are done by [criterium](https://github.com/hugoduncan/criterium)
