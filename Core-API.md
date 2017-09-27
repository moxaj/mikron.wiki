All public functions reside in the [`mikron.runtime.core`](https://github.com/moxaj/mikron/blob/master/src/main/cljc/mikron/runtime/core.cljc) namespace. In the scope of this document, consider this namespace implicitly loaded and aliased to `mikron`.

# Schema definitions

#### `(mikron/schema schema-name schema-def & args)`

Reifies a schema definition.

**Arguments**

- `schema-name`:
  * **syntax**: an optional qualified keyword
  * **semantics**: the name of the schema, allows self-reference
- `schema-def`: a schema definition, see [Schema DSL](https://github.com/moxaj/mikron/wiki/Schema-DSL)
- `& args`: a key-value sequence, see [Schema options](https://github.com/moxaj/mikron/wiki/Schema-options)

**Return value**

A reified schema (consider this an opaque object).

**Examples**

```clojure

;; Anonymous schema
(mikron/schema [:tuple [:byte :byte]])

;; Anonymous schema with a name
(mikron/schema ::tree [:tuple [:byte
                               [:optional ::tree]
                               [:optional ::tree]]])
```

**Notes**

- Use this only for tests/dev stuff, as this is a macro and can potentially expand to a sizeable amount of code. In all other use cases, prefer `mikron/defschema`.

---

#### `(mikron/defschema schema-name schema-def & args)`

Reifies a schema definition and registers it globally with the given name.

**Arguments**

- `schema-name`:
  * **syntax**: an optional qualified keyword
  * **semantics**: the name of the schema
- `schema-def`: a schema definition, see [Schema DSL](https://github.com/moxaj/mikron/wiki/Schema-DSL)
- `& args`: a key-value sequence, see [Schema options](https://github.com/moxaj/mikron/wiki/Schema-options)

**Examples**

```clojure

;; Simple reference
(mikron/defschema ::byte-tuple [:tuple [:byte :byte]])

(mikron/defschema ::named-byte-tuples [:map :string ::byte-tuple])

;; Circular schemas
(mikron/defschema ::circular-a [:value :keyword
                                :b     [:optional ::circular-b]])

(mikron/defschema ::circular-b [:value :string
                                :b     [:optional ::circular-a]])
```

**Return value**

The name provided for the schema (`schema-name`). This is only for dev purposes, do not depend on this in any way.

**Notes**

Referenced schemas are resolved at runtime, therefore self/circular references are allowed.
