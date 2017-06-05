This page describes the building blocks from which you can assemble your schemas.

Each built-in schema has syntax of `[name options & args]` (you may recognize this from [Hiccup](https://github.com/weavejester/hiccup)), where:
 - `name` is the name of the schema (like `:int` or `:list`)
 - `options` is an optional map of schema-specific options
 - `& args` is list of schema-specific positional parameters

Furthermore, if a schema has no positional parameters and you wish to omit the `options` parameter, you may represent the schema solely with its `name`. Therefore, as the `:int` schema has no positional parameters, all of the following have the same semantics:
 - `[:int {}]`
 - `[:int]`
 - `:int`

Schemas can be nested arbitrarily, where possible. Circular references are allowed, though be aware that the generator can run into a stack overflow error if no nested schemas can 'terminate'.

The functions which let you create actual schema instances (`mikron.runtime.core/schema` and `mikron.runtime.core/defschema`) are macros and expect most inputs to be compile-time literals (for performance reasons). This means that the following examples are illegal and will throw at compile time:

```clojure
(schema (identity :int))

(schema [:record (zipmap [:a :b :c] [:string :long :byte])])
```

Some of these constraints can be overcome with [*templates*](#Built-in templates) or `eval` + `mikron.runtime.core/schema*` (if any eval-like function is exposed in your environment). These are advanced topics however, so tread carefully.

> Note: each code sample below makes the assumption that `mikron.runtime.core` is required and all of its functions are referred.

# Built-in schemas

#### `:byte`

**Syntax:** `[:byte {}]`

**Semantics:** 8-bit signed integer, range *[-2<sup>7</sup> 2<sup>7</sup>-1]*

**Size:** 1 byte

---

#### `:ubyte`

**Syntax:** `[:ubyte {}]`

**Semantics:** 8-bit unsigned integer, range *[0 2<sup>8</sup>-1]*

**Size:** 1 byte

---

#### `:short`

**Syntax:** `[:short {}]`

**Semantics:** 16-bit signed integer, range *[-2<sup>15</sup> 2<sup>15</sup>-1]*

**Size:** 2 bytes

---

#### `:ushort`

**Syntax:** `[:ushort {}]`

**Semantics:** 16-bit unsigned integer, range *[0 2<sup>16</sup>-1]*

**Size:** 2 bytes

---

#### `:int`

**Syntax:** `[:int {}]`

**Semantics:** 32-bit signed integer, range *[-2<sup>31</sup> 2<sup>31</sup>-1]*

**Size:** 4 bytes

---

#### `:uint`

**Syntax:** `[:uint {}]`

**Semantics:** 32-bit unsigned integer, range *[0 2<sup>32</sup>-1]*

**Size:** 4 bytes

---

#### `:long`

**Syntax:** `[:long {}]`

**Semantics:** 64-bit signed integer, range *[-2<sup>63</sup> 2<sup>63</sup>-1]*

**Size:** 8 bytes

---

#### `:varint`

**Syntax:** `[:varint {}]`

**Semantics:** variable length encoded integer

**Size:** 1-8 bytes

---

#### `:float`

**Syntax:** `[:float {}]`

**Semantics:** 32-bit floating point number

**Size:** 4 bytes

---

#### `:double`

**Syntax:** `[:double {}]`

**Semantics:** 64-bit floating point number

**Size:** 8 bytes

---

#### `:char`

**Syntax:** `[:char {}]`

**Semantics:** unicode character

**Size:** 4 bytes

---

#### `:boolean`

**Syntax:** `[:boolean {}]`

**Semantics:** boolean

**Size:** 1 bit (every 8 are packed together into a single byte)

---

#### `:binary`

**Syntax:** `[:binary {}]`

**Semantics:** binary blob, `byte[]` (Clojure) or [`js/ArrayBuffer`](https://developer.mozilla.org/en/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer) (ClojureScript)

**Size:** length (as `:varint`) + the size of the binary

---

#### `:nil`

**Syntax:** `[:nil {}]`

**Semantics:** the literal `nil`

**Size:** 0 bytes

---

#### `:ignored`

**Syntax:** `[:ignored {}]`

**Semantics:** any value (will be ignored by the processors)

**Size:** 0 bytes

---

#### `:string`

**Syntax:** `[:string {}]`

**Semantics:** string

**Size:** the length of the string (as `:varint`) + the utf-8 encoded size

---

#### `:keyword`

**Syntax:** `[:keyword {}]`

**Semantics:** edn keyword (may be namespaced)

**Size:** the size of the keyword encoded as a `:string`

---

#### `:symbol`

**Syntax:** `[:symbol {}]`

**Semantics:** edn symbol (may be namespaced)

**Size:** the size of the symbol encoded as a `:string`

---

#### `:any`

**Syntax:** `[:any {}]`

**Semantics:** any edn value

**Size:** the size of `(pr-str value)` encoded as a `:string`

---

#### `:enum`

**Syntax:** `[:enum {} enum-values]`, where
  - `enum-values` is a literal map of keywords

**Semantics:** a keyword from a pre-defined set

**Size:** 1-8 bytes (depends on the size of `enum-values`)

**Examples:**

```clojure
[:enum #{:a :b :c :d}]
```

---

#### `:optional`

**Syntax:** `[:optional {} schema]`, where
  - `schema` is a reference to a valid schema

**Semantics:** the literal `nil` or any value which conforms to `schema`

**Size:** 0 bytes if `nil`, the size of `schema` otherwise

**Examples:**

```clojure
[:optional :string]
```

---

#### `:wrapped`

**Syntax:** `[:wrapped {} pre post schema]`, where
  - `pre` and `post` resolve to are arbitrary functions (instances of `IFn`)
  - `schema` is a reference to a valid schema

**Semantics:** any value which, with functions `pre` and `post`, can be mapped to another value which conforms to `schema`

**Size:** the size of `schema`

**Examples:**

```clojure
(defn date->long ^long [^java.util.Date date]
  (.getTime date))

(defn long->date ^java.util.Date [^long time]
  (java.util.Date. time))

[:wrapped date->long long->date :long]
```

---

#### `:multi`

**Syntax:** `[:multi {} selector schemas]`, where
  - `selector` resolves to an arbitrary function (an instance of `IFn`)
  - `schemas` is a map from arbitrary values to references to valid schemas

**Semantics:** a value whose actual schema will be selected at runtime by the `selector` function

**Size:** the size of the schema selected at runtime

**Examples:**

```clojure
(defn selector [value]
  (cond
    (string? value)  :a-string
    (integer? value) :an-integer
    :else            :something-else))

[:multi selector {:a-string       :string
                  :an-integer     :varint
                  :something-else :any}]
```

---

#### `:list`

**Syntax:** `[:list {} schema]`, where
  - `schema` is a reference to a valid schema

**Semantics:** a list of values, where each conforms to `schema`

**Size:** the length of the list (as `:varint`) + (length * the size of `schema`)

**Examples:**

```clojure
[:list :int]
```

---

#### `:vector`

**Syntax:** `[:vector {} schema]`, where
  - `schema` is a reference to a valid schema

**Semantics:** a vector of values, where each conforms to `schema`

**Size:** the length of the vector (as `:varint`) + (length * the size of `schema`)

**Examples:**

```clojure
[:vector :long]
```

---

#### `:set`

**Syntax:** `[:set {:sorted-by sorter} schema]`, where
  - `sorter` resolves to an arbitrary function (an instance of `IFn`)
  - `schema` is a reference to a valid schema

**Semantics:** a set of values, where each conforms to `schema`, optionally sorted by `sorter`

**Size:** the length of the set (as `:varint`) + (length * the size of `schema`)

**Examples:**

```clojure
[:set :keyword]
[:set {:sorted-by >} :ubyte]
```

---

#### `:map`

**Syntax:** `[:map {:sorted-by sorter} key-schema value-schema]`, where
  - `sorter` resolves to an arbitrary function (an instance of `IFn`)
  - `key-schema` and `value-schema` are references to valid schemas

**Semantics:** a map from keys, each conforming to `key-schema`, to values, each conforming to `value-schema`, optionally sorted by `sorter`

**Size:** the length of the map (as `:varint`) + (length * (the size of `key-schema` + `value-schema`))

**Examples:**

```clojure
[:map :keyword :short]
[:map {:sorted-by <} :byte :string]
```

---

#### `:record`

**Syntax:** `[:record {:type type} schemas]`, where
  - `type` is a vector of symbols
  - `schemas` is a literal map from keywords to references to valid schemas

**Semantics:** a record with fields as specified in `schemas`. If `type` is specified, it must be a vector of symbols where the first symbol is the name of the type (defined with either `defrecord` or `deftype`) and the rest are the symbols used to represent its fields (in the exact same order, none omitted)

**Size:** the sum of the sizes of each schema in `schemas`

**Examples:**

```clojure
[:record {:a :int
          :b :string}]

(defrecord Foo [a b c])

[:record {:type [Foo a b c]}
         {:a :int    
          ;; we don't care about :b!
          :c :long}]
```

---

#### `:tuple`

**Syntax:** `[:tuple {} schemas]`, where
  - `schemas` is a vector of references to valid schemas

**Semantics:** a tuple with schemas `schemas`, in order.

**Size:** the sum of sizes of each schema in `schemas`

**Examples:**

```clojure
[:tuple [:byte :keyword :keyword]]
```

# Built-in templates

#### `#mikron/merged`

**Syntax:** `#mikron/merged schemas`, where
  - `schemas` is a vector of references to valid schemas

**Semantics:** a record which is the 'union' of each schema in `schemas`. Note, however, that duplicate fields will be packed as many times as they appear.

**Size:** the sum of sizes of each schema in `schemas`

**Examples:**

```clojure
(let [schema-1 (schema [:record {:a :int}])
      schema-2 (schema [:record {:b :long}])
      schema-3 (schema [:record {:c :keyword, :d :string}])]
  #mikron/merged [schema-1 schema-2 schema-3])
```

# Custom templates

*Here be dragons*

# Further examples

```clojure

(defschema ::coord [:tuple [:float :float]])

(defschema ::polygon [:record {:coords [:vector ::coord])]}

(defschema ::circle [:record {:center ::coord, :radius :float}])

(defschema ::shape [:multi #(some? (:center %)) {true ::circle, false ::polygon}])


(defschema ::date [:wrapped #(.getTime ^Date %) #(Date. %) :long])


(defrecord Person [name age quote])

(defschema ::person [:record {:type [Person name age quote]
                             {:name :string, :age :ubyte, :quote :string}}])
```
