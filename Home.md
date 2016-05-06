# Welcome to the mikron wiki!

**mikron** is a schema-based serialization library for Clojure(Script).

## Features:
- Efficient (de)serialization of edn values
- Produces compact binary frames
- Supports both clj and cljs
- Extras goodies: delta compression, random data generation,
  linear interpolation

#### Likely future improvements:
- Node.js implementation

#### Not supported (yet?):
- Schema evolution (forward / backward compability)

## Latest version
`[moxaj/mikron "0.2.1"]`

## Installation
Simply add `[moxaj/mikron "x.x.x"]` to your `:dependencies`.

## Quick start

Using **mikron** is rather straightforward:
```
(ns foo.bar
  (:require [mikron.core :refer [defprocessors]]))

                  ;; or :refer-macros [defprocessors] in cljs

;; define your processors
(defprocessors [pack unpack]
  {:schemas {:foo [:list :int]}})

;; use them
(->> [1 2 3 4 5] (pack :foo) (unpack) :value)
;; => [1 2 3 4 5]
```

For details, please check out
[Creating schemas](https://github.com/moxaj/mikron/wiki/Creating-schemas) and
[Creating and using processors](https://github.com/moxaj/mikron/wiki/Creating-and-using-processors)
in particular.

Also, take a look at the [Demo project](https://github.com/moxaj/mikron-demo).

## License

Copyright © 2016 Viktor Magyari

Distributed under the Eclipse Public License v1.0.
