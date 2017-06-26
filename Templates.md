Templates are functions which expand their arguments to schema definitions at compile time. As with schemas, they are named and referenced by qualified keywords.

# Built-in templates

#### `:merged`

**Syntax:** `[:merged schemas]`, where
  - `schemas` is a vector of references to valid schemas

**Semantics:** a record which is the 'union' of each schema in `schemas`. Note, however, that duplicate fields will be processsed as many times as they appear in the different schemas.

**Size:** the sum of sizes of each schema in `schemas`

**Examples:**

```clojure
(let [schema-1 (schema [:record {:a :int}])
      schema-2 (schema [:record {:b :long}])
      schema-3 (schema [:record {:c :keyword, :d :string}])]
  (schema [:merged [schema-1 schema-2 schema-3]))]
```

# Custom templates

You can create custom templates via `mikron.runtime.core/deftemplate`. Important things to keep in mind:

1. Templates are compile time constructs, like macros. Therefore, it's best to keep them in separate *compilation stages* (= namespaces). Otherwise, in JVM ClojureScript, your template will **not** be visible for the compiler.
2. Do not forget to explicitly require those namespaces in which you define templates!

As an example, here's how you could define the built-in `:merged` template (the actual definition is slightly different, but do not worry about that):

```clojure
(deftemplate ::merged [schemas]
  (let [value  (gensym)
        values (gensym)
        n      (count schemas)]
    `[:wrapped (fn [~value]
                 [~@(repeat n value)])
               (fn [~values]
                 (merge ~@(map (fn [index]
                                 `(nth ~values ~index))
                               (range n))))
               [:tuple [~@schemas]]]))
```

> Would you find the code above scary at first, take it as an opportunity to go and learn about syntax quoting and macros :)

Here's what `[:merged ::foo ::bar]` would expand to (stripped the `clojure.core` namespace prefixes and replaced the generated symbols with frendlier ones):

```clojure
[:wrapped
 (fn [value] [value value])
 (fn [values] (merge (nth values 0) (nth values 1)))
 [:tuple [::foo ::bar]]]
```

That should be easy enough to understand.
