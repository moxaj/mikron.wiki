## Primitive types

Type | Description
---|---
`:byte` | 8-bit signed integer
`:ubyte` | 8-bit unsigned integer
`:short` | 16-bit signed integer
`:ushort` | 16-bit unsigned integer
`:int` | 32-bit signed integer
`:uint` | 32-bit unsigned integer
`:long` | 64-bit signed integer
`:varint` | variable length integer
`:float` | 32-bit floating point number
`:double` | 64-bit floating point number
`:char` | 16-bit unicode character
`:boolean` | 1-bit true/false value
`:string` | string
`:keyword` | keyword
`:symbol` | symbol
`:any` | any **edn** [built-in element](https://github.com/edn-format/edn#built-in-elements)

## Composite types

The second argument to each composite type (not shown below) is a map of
composite-specific options, and may be omitted. `:x`, `:y` and all `:xi`'s
must be valid schemas.

Type | Description | Options
---|---|---
`[:list :x]` | a list where each element is an `:x` |
`[:vector :x]` | a vector where each element is an `:x` |
`[:set :x]` | a set where each element is an `:x` | [`:sorted-by`](#sorted-by)
`[:map :x :y]` | a map where each key is an `:x` and each value is an `:y` | [`:sorted-by`](#sorted-by)
`[:tuple [:x1 ... :xn]]` | a fixed-length vector with schemas `:x1`, ..., `:xn` |
`[:record {:k1 :x1, ..., :kn :xn}]` | a map with a fixed set of keyword keys mapping to schemas `:x1`, ..., `:xn` | [`:constructor`](#constructor) [`:extends`](#extends)

## Misc. types

The second argument to each misc. type (not shown below) is a map of
composite-specific options, and may be omitted. `:x`, `:y` and all `:xi`'s
must be valid schemas.

Type | Description | Options
---|---|---
`[:optional :x]` | an `:x` or `nil` |
`[:enum [:k1 ... :kn]]` | either `:k1`, ..., or `:kn` (all keywords) |
`[:multi f {:v1 :x1, ..., :vn xn}]` | TODO |

## Options

#### sorted-by

Sorting option for maps and sets. Possible values:

- `nil`: no sorting
- `:default`: default sorting
- any quoted symbol `f`: sorting by the function to which `f` resolves
  (`'clojure.core/<` would mean default sorting)

#### constructor

A quoted symbol which resolves to a `map->X` type record constructor.

#### extends

A vector of other `:record` schemas, from which the current `:record` will inherit
fields.

## Example schemas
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

## Notes

- `:varint`'s may be convenient, but they are slightly slower to (un)pack when the
  values are large
- prefer smaller schemas - they probably make life easier for the JIT compiler
- when choosing numeric types, make sure the actual values are in the range of
  the schema (`[-128,127]` for `:byte` for example)
- booleans really do take 1 bit of information!
- use `:any` sparingly. If you use it a lot, **seria** might not be a good fit for
  your case
