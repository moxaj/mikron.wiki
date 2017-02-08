# Syntax

Each built-in type has the syntax `[op options & args]`, where
- `op` is the name of the type (see the values in the `Type` column below)
- `options` is an optional map of type specific optional parameters
- `& args` is a list of type specific positional parameters

Furthermore, if a type has no positional parameters and we do not specify any optional parameters, then the type may be represented solely by the `op` keyword. As an example, all of the following are equal:
- `[:int {}]`
- `[:int]`
- `:int`

# Semantics

Type  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                   | Description&nbsp;&nbsp;                                                                                          | Options&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
----------------------- | ---------------------------------------------------------------------------------------------------- | -------------------------
`:byte`                 | an 8-bit signed integer                                                                              |
`:ubyte`                | an 8-bit unsigned integer                                                                            |
`:short`                | a 16-bit signed integer                                                                              |
`:ushort`               | a 16-bit unsigned integer                                                                            |
`:int`                  | a 32-bit signed integer                                                                              |
`:uint`                 | a 32-bit unsigned integer                                                                            |
`:long`                 | a 64-bit signed integer                                                                              |
`:varint`               | a variable length integer                                                                            |
`:float`                | a 32-bit floating point number                                                                       |
`:double`               | a 64-bit floating point number                                                                       |
`:char`                 | a unicode character encoded as an `:int`                                                             |
`:string`               | a string                                                                                             |
`:boolean`              | a boolean                                                                                            |
`:keyword`              | an **edn** keyword                                                                                   |
`:symbol`               | an **edn** symbol                                                                                    |
`:any`                  | any **edn** built-in element                                                                         |
`:nil`                  | the literal `nil`                                                                                    |
`:binary`               | a binary value (an instance of `byte[]` or `js/ArrayBuffer`)                                         |
`[:list x]`             | a list where each element is an `x`                                                                  |
`[:vector x]`           | a vector where each element is an `x`                                                                |
`[:set x]`              | a set where each element is an `x`                                                                   | [`sorted-by`](#sorted-by)
`[:map x y]`            | a map where each key is an `x` and each value is an `y`                                              | [`sorted-by`](#sorted-by)
`[:tuple [x1 ..]]`      | a fixed-length vector with schemas `x1` ..                                                           |
`[:record {:k1 x1 ..}]` | a map with a fixed set of keyword keys mapping to schemas `x1` ..                                    | [`type`](#type)
`[:optional x]`         | an `x` or the literal `nil`                                                                          |
`[:enum [:k1 ..]]`      | a keyword that is one of `:k1` ..                                                                    |
`[:multi f {v1 x1 ..}]` | a union type where the value `u` is serialized as `xi` if `(f u)` returns `vi`                       |
`[:wrapped f g x]`      | anything which can be converted to and from `x` via the functions `f` and `g` respectively           |

# Options

## sorted-by

A function by which to sort.

## type

A vector of symbols where the first one is the name of type (defined by a `deftype` or `defrecord` call) and the rest are the names of its members, in the order they were defined.

# Examples

```clojure
(require '[mikron.core :refer [defschema]])

;; A two-dimensional coordinate
(defschema coord [:tuple [:float :float]])

;; A polygon as a vector of coordinates
(defschema polygon [:record {:coords [:vector coord])]}

;; A circle with a radius and a center coordinate
(defschema circle [:record {:center coord, :radius :float}])

;; A shape which is either a circle or a polygon
(defschema shape [:multi #(some? (:center %)) {true circle, false polygon}])

;; A date as a wrapper around a long
(defschema date [:wrapped #(.getTime ^Date %) #(Date. %) :long])

;; A person schema with type information provided
(defrecord Person [name age quote])

(defschema person [:record {:type [Person name age quote]
                           {:name :string, :age :ubyte, :quote :string}}])
```
