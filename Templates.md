# Templates

Templates are functions designed to expand their arguments to schema definitions at compile time.

## Built-in templates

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
