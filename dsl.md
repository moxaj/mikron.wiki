# seria DSL

Here you can read about the built-in types from which you can assemble your own schemas.

## Primitive types

#### `:s/byte`
8-bit signed integer

#### `:s/ubyte`
8-bit unsigned integer

#### `:s/short`
16-bit signed integer

#### `:s/ushort`
16-bit unsigned integer

#### `:s/int`
32-bit signed integer

#### `:s/uint`
32-bit unsigned integer

#### `:s/long`
64-bit signed integer

#### `:s/float`
32-bit floating point

#### `:s/double`
64-bit floating point

#### `:s/varint`
Variable-length integer

#### `:s/char`
16-bit unicode characer

#### `:s/boolean`
1-bit boolean

#### `:s/string`
**edn** character sequence

#### `:s/keyword`
**edn** keyword

#### `:s/symbol`
**edn** symbol

#### `:s/any`
**edn** value (any combination of **edn** lists, vectors, sets, maps, numbers,)
  characters, strings, keywords, symbols

## Composite types

The second argument to each composite type (`<options>`) is a map of composite-specific options, and may be omitted. `:x`, `:y` and all `:xi`'s must be valid schemas.

#### `[:s/list <options> :x]`
A list where each element is an `:x`.

#### `[:s/vector <options> :x]`
A vector where each element is an `:x`.

#### `[:s/set <options> :x]`
A set where each element is an `:x`.

Options:
- `:sorted-by` (see: [sorted-by](#sorted-by))

#### `[:s/map <options> :x :y]`
A map where each key is an `:x` and each value is an `:y`.

Options:
- `:sorted-by` (see: [sorted-by](#sorted-by))

#### `[:s/tuple <options> [:x1 ... :xn]]`
A tuple (fixed-length vector) where the first item is an `:x1`, the second is
an `:x2`, ..., the nth is an `:xn`.

#### `[:s/record <options> {:k1 :x1, ..., :kn :xn}]`
A record (map with fixed keys) which has keys `:k1`, `:k2`, ..., `:kn` (all keywords) mapping to values of types `:x1`, `:x2`, ... `:xn`.

Options:
- `:constructor` (see: [constructor](#constructor))
- `:extends` (see: [extends](#extends))

#### `[:s/optional <options> :x]`
An `:x` or `nil`.

#### `[:s/enum <options> [:k1 ... :kn]]`
An enum of possible values `:k1`, `:k2`, ..., or `:kn` (all keywords).

#### `[:s/multi <options> f {:k1 :x1, ..., :kn :xn}]`
A value which may be an `:x1`, `:x2`, ..., or an `:xn`. `f` must be a quoted symbol. At runtime, the function to which the symbol `f` resolves is called with
the actual value `d`. If the result is `ki`, `d` will be handled as an instance
of `xi`.

## Composite options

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
{:my-list [:s/list :s/string]}

;; A vector of coordinates
{:my-vector [:s/vector :coord]
 :coord     [:s/tuple [:s/float :s/float]]}

;; A map from ints to keywords
{:my-map [:s/map :s/int :s/keyword]}

;; A record with a long field and a list of enums
{:my-record [:s/record {:time  :s/long
                        :enums [:s/list [:s/enum [:cat :dog :snake]]]}]}

;; box2d schemas
{:coord    [:s/tuple [:s/float :s/float]]
 :fixture  [:s/record {:user-data [:s/record {:color :s/int}]
                       :coords    [:s/list :coord]}]  
 :body     [:s/record {:user-data [:s/record {:id :s/int}]
                       :position  :coord
                       :angle     :s/float
                       :body-type [:s/enum [:dynamic :static :kinetic]]
                       :fixtures  [:s/list :fixture]}]}
```
