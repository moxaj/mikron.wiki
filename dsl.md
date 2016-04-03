# seria DSL

## Primitive types

#### `:byte`
8-bit signed integer

#### `:ubyte`
8-bit unsigned integer

#### `:short`
16-bit signed integer

#### `:ushort`
16-bit unsigned integer

#### `:int`
32-bit signed integer

#### `:uint`
32-bit unsigned integer

#### `:long`
64-bit signed integer

#### `:float`
32-bit floating point

#### `:double`
64-bit floating point

#### `:varint`
Variable-length integer

#### `:char`
16-bit unicode characer

#### `:boolean`
1-bit boolean

#### `:string`
**edn** character sequence

#### `:keyword`
**edn** keyword

#### `:symbol`
**edn** symbol

#### `:any`
**edn** value (any combination of **edn** lists, vectors, sets, maps, numbers,)
  characters, strings, keywords, symbols

## Composite types

The second argument to each composite type (`<options>`) is a map of composite-specific
options, and may be omitted. `:x`, `:y` and all `:xi`'s must be valid schemas.
---
#### `[:list <options> :x]`
A list where each element is an `:x`.

Options:
- `:interp` (see: [interp](#interp))

#### `[:vector <options> :x]`
A vector where each element is an `:x`.

Options:
- `:interp` (see: [interp](#interp))

#### `[:set <options> :x]`
A set where each element is an `:x`.

Options:
- `:sorted-by` (see: [sorted-by](#sorted-by))

#### `[:map <options> :x :y]`
A map where each key is an `:x` and each value is an `:y`.

Options:
- `:interp` (see: [interp](#interp))
- `:sorted-by` (see: [sorted-by](#sorted-by))

#### `[:tuple <options> [:x1 ... :xn]]`
A tuple (fixed-length vector) where the first item is an `:x1`, the second is
an `:x2`, ..., the nth is an `:xn`.

Options:
- `:interp` (see: [interp](#interp))

#### `[:record <options> {:k1 :x1, ..., :kn :xn}]`
A record (map with fixed keys) which has keys `:k1`, `:k2`, ..., `:kn` (all keywords)
mapping to values of types `:x1`, `:x2`, ... `:xn`.

Options:
- `:interp` (see: [interp](#interp))
- `:constructor` (see: [constructor](#constructor))
- `:extends` (see: [extends](#extends))

#### `[:optional <options> :x]`
An `:x` or `nil`.

Options:
- `:interp` (see: [interp](#interp))

#### `[:enum <options> [:k1 ... :kn]]`
An enum with possible values `:k1`, `:k2`, ..., or `:kn` (all keywords).

#### `[:multi <options> :f {:k1 :x1, ..., :kn :xn}]`
A value which may be an `:x1`, `:x2`, ..., or an `:xn`. The function mapped to `:f`
is called at runtime with the value as the sole argument, and the actual schema will
be the `:xi` mapped to the result of the function call (`:ki`).

Options:
- `:interp` (see: [interp](#interp))

## Composite options

#### interp

#### sorted-by

Sorting option for maps and sets. Possible values:

- `nil` or `:none`: no sorting
- `:default`: default sorting
- `:k`: a keyword other than `:none` or `:default`, as a reference to a function
  provided at runtime

#### constructor

A keyword reference to a `map->Record` function provided at runtime, if your
record is an actual clojure record.

#### extends

A vector of other `:record` types, from which the current `:record` will inherit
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
