# Welcome to the mikron wiki!

**mikron** is a schema-based serialization library for Clojure(Script).

## Features

- [great](https://github.com/moxaj/mikron/wiki/Benchmarks) performance
- compact serialization format
- support for both Clojure and ClojureScript
- wide range of built in types
- flexible and extensible schema system
- extras goodies beyond serialization: data validation, delta compression, random data generation, linear interpolation

### Considered future improvements:

- Node.js implementation

### Not supported (yet?):

- Schema evolution (forward / backward compability)

## Latest version

`[moxaj/mikron "0.3.0"]`

## Installation

Simply add `[moxaj/mikron "x.x.x"]` to your `:dependencies`.

## Quick start

```
;; Require 'defprocessors'
(ns foo.bar
  (:require [mikron.core :refer [defprocessors]]))

;; Define :foo as a vector of ints
;; Bind the packer function to 'pack', the unpacker to 'unpack'
(defprocessors {:pack pack :unpack unpack}
  {:schemas {:foo [:vector :int]}})

;; Pack and unpack a vector of ints
(->> [1 2 3 4 5] (pack :foo) (unpack) :value) ;; => [1 2 3 4 5]
```

For details, please check out [Defining schemas](https://github.com/moxaj/mikron/wiki/Defining-schemas) and [Defining and using processors](https://github.com/moxaj/mikron/wiki/Defining-and-using-processors), or take a look at the [Demo project](https://github.com/moxaj/mikron-demo).

## License

Copyright © 2016 Viktor Magyari

Distributed under the Eclipse Public License v1.0.
