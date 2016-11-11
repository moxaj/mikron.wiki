This page describes the building blocks from which you can assemble your schemas.

As a general rule, **mikron** is _strict_ when accepting values, less so when producing values. This means that a `:vector` will **NOT** accept lists, a `:record` with a `type` provided will **NOT** accept regular maps, etc.

# Simple types

Type       | Description
---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------
`:byte`    | 8-bit signed integer
`:ubyte`   | 8-bit unsigned integer
`:short`   | 16-bit signed integer
`:ushort`  | 16-bit unsigned integer
`:int`     | 32-bit signed integer
`:uint`    | 32-bit unsigned integer
`:long`    | 64-bit signed integer
`:varint`  | variable length integer
`:float`   | 32-bit floating point number
`:double`  | 64-bit floating point number
`:char`    | unicode character encoded as an `:int`
`:boolean` | boolean
`:string`  | string
`:keyword` | **edn** keyword
`:symbol`  | **edn** symbol
`:any`     | any **edn** [built-in element](https://github.com/edn-format/edn#built-in-elements)
`:nil`     | the literal `nil`
`:binary`  | binary value (an instance of `byte[]` or [`js/ArrayBuffer`](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer))

# Complex types

The second argument to each complex type (not shown below) is a map of schema-specific options, and may be omitted. `x`, `y` and all `xi`'s must be valid schemas.

Type&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;                    | Description                                                                                          | Options&nbsp;&nbsp;&nbsp;&nbsp;
----------------------- | ---------------------------------------------------------------------------------------------------- | -------------------------
`[:list x]`             | a list where each element is an `x`                                                                  |
`[:vector x]`           | a vector where each element is an `x`                                                                |
`[:set x]`              | a set where each element is an `x`                                                                   | [`sorted-by`](#sorted-by)
`[:map x y]`            | a map where each key is an `x` and each value is an `y`                                              | [`sorted-by`](#sorted-by)
`[:tuple [x1 ..]]`      | a fixed-length vector with schemas `x1` ..                                                           |
`[:record {:k1 x1 ..}]` | a map with a fixed set of keyword keys mapping to schemas `x1` ..                                    | [`type`](#type)
`[:optional x]`         | an `x` or `nil`                                                                                      |
`[:enum [:k1 ..]]`      | a keyword that is one of `:k1` ..                                                                    |
`[:multi f {v1 x1 ..}]` | a union type where `x` is serialized as `xi` if `(f x)` returns `vi`                                 |
`[:wrapped f g x]`      | a 'boxed' type where `f` is the unboxing function, `g` is the boxing function, `x` is the inner type |

# Options

## sorted-by

A function by which to sort.

## type

A vector of symbols where the first one is the name of type (defined by `deftype` or `defrecord`) and the rest are the names of its members, in the order they were defined. Example:

# Examples

```clojure
(defschema coord [:tuple [:float :float]])

(defschema polygon [:record {:coords [:vector coord])]}

(defschema circle [:record {:center coord, :radius :float}])

(defschema shape [:multi #(some? (:center %)) {true circle, false polygon}])

(defschema date [:wrapped #(.getTime ^Date %) #(Date. %) :long])

(defrecord Person [name age quote])

(defschema person [:record {:type [Person name age quote]
                           {:name :string, :age :ubyte, :quote :string}}])
```

# Notes

- `:varint`'s may be convenient, but they are slightly slower to (un)pack when the values are large
- prefer smaller schemas - they probably make life easier for the JIT compiler
- when choosing numeric types, make sure the actual values are in the range of the schema (`[-128,127]` for `:byte` for example)
- booleans really do take 1 bit of information!
- use `:wrapped` to conform 'unconventionally structured' values to your schemas
- use `:any` sparingly. If you use it a lot, **mikron** might not be a good fit for your case
