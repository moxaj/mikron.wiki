# Simple types

Type       | Description
---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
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
`:char`    | 16-bit unicode character
`:boolean` | boolean
`:string`  | string
`:keyword` | **edn** keyword
`:symbol`  | **edn** symbol
`:any`     | any **edn** [built-in element](https://github.com/edn-format/edn#built-in-elements)
`:nil`     | the literal `nil`
`:binary`  | binary data (an instance of `byte[]` or [`js/ArrayBuffer`](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer))
`:date`    | date (an instance of [`java.util.Date`](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html) or [`js/Date`](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/Date))

# Complex types

The second argument to each complex type (not shown below) is a map of schema-specific options, and may be omitted. `x`, `y` and all `xi`'s must be valid schemas.

Type                      | Description                                                                                          | Options
------------------------- | ---------------------------------------------------------------------------------------------------- | --------------------------
`[:list x]`               | a list where each element is an `x`                                                                  |
`[:vector x]`             | a vector where each element is an `x`                                                                |
`[:set x]`                | a set where each element is an `x`                                                                   | [`:sorted-by`](#sorted-by)
`[:map x y]`              | a map where each key is an `x` and each value is an `y`                                              | [`:sorted-by`](#sorted-by)
`[:tuple [x1 ...]]`       | a fixed-length vector with schemas `x1` ...                                                          |
`[:record {:k1 x1 ...}]`  | a map with a fixed set of keyword keys mapping to schemas `x1` ...                                   | [`:type`](#type)
`[:optional x]`           | an `x` or `nil`                                                                                      |
`[:enum [:k1 ...]]`       | a keyword that is one of `:k1` ...                                                                   |
`[:multi f {:v1 x1 ...}]` | a union type where `x` is serialized as `xi` if `(f x)` returns `vi`                                 |
`[:wrapped :f :g x]`      | a 'boxed' type where `f` is the unboxing function, `g` is the boxing function, `x` is the inner type |

# Options

## sorted-by

A function by which to sort.

## type

A vector of symbols where the first one is the name of type (defined by `deftype` or `defrecord`) and the rest are the names of its members, in the order they were defined. Example:

```
(defrecord Foo [a b c]) ;; => [Foo a b c]
```

**Note**: If you provide `:type` information for a `:record`, the generated code will **NOT** accept regular maps.

# Examples

```
;; A list of strings
{:my-list [:list :string]}

;; A vector of coordinates
{:my-vector [:vector :coord]
 :coord     [:tuple [:float :float]]}

;; A map from ints to keywords
{:my-map [:map :int :keyword]}

;; A record with a long field and a list of enums
{:my-record [:record {:time  :long
                      :enums [:list [:enum [:cat :dog :snake]]]}]}

;; box2d schemas
{:coord    [:tuple [:float :float]]
 :fixture  [:record {:user-data [:record {:color :int}]
                     :coords    [:list :coord]}]  
 :body     [:record {:user-data [:record {:id :int}]
                     :position  :coord
                     :angle     :float
                     :body-type [:enum [:dynamic :static :kinetic]]
                     :fixtures  [:list :fixture]}]}
```

# Notes

- `:varint`'s may be convenient, but they are slightly slower to (un)pack when the values are large
- prefer smaller schemas - they probably make life easier for the JIT compiler
- when choosing numeric types, make sure the actual values are in the range of the schema (`[-128,127]` for `:byte` for example)
- booleans really do take 1 bit of information!
- use `:wrapped` to conform 'unconventionally structured' values to your schemas
- use `:any` sparingly. If you use it a lot, **mikron** might not be a good fit for your case
