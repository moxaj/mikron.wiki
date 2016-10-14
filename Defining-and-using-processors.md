# Defining processors

The main entry point to **mikron** is `mikron.core/defprocessors`. Syntax:

```
(defprocessors
  {:schemas <schemas>
   :diff    <diff>
   :interp  <interp>})
```

where the parameters are:

- `<schemas>`: a map from schema names to schema definitions (see [Defining schemas](https://github.com/moxaj/mikron/wiki/Defining-schemas))
- `<diff>`: a map from schema names to routes to be used while diffing
- `<interp>`: a map from schema names to routes to be used while interpolating

All schema names must be namespace qualified keywords.

# Packing and unpacking

Use `(mikron.core/pack <schema> <value>)` to serialize `<value>`.

Use `(mikron.core/unpack <binary>)` to deserialize `<binary>`. Returns `:mikron/invalid` if the message is malformed. Otherwise, returns a map with keys:

- `:value`: the unpacked value
- `:schema`: the schema of the unpacked value
- `:diffed?`: true if the unpacked value is diffed

# Diffing and undiffing

Use `(mikron.core/diff <schema> <old-value> <new-value>)` to calculate the difference between `<old-value>` and `<new-value>`.

Use `(mikron.core/undiff schema <old-value> <diffed-value>)` to reconstruct `<new-value>` from `<old-value>` and the difference, `<diffed-value>`.

# Random data generation

Use `(mikron.core/gen <schema>)` to generate a random value which conforms to `<schema>`.

# Linear interpolation

Use `(mikron.core/interp <schema> <value-1> <value-2> <time-1> <time-2> <time>)`, where

- `<value-1>` is the state of some identity at `<time-1>`
- `<value-2>` is the state of the identity at `<time-2>`
- the return value will be the state of the identity at `<time>`, calculated by linear interpolation

# Validation

Use `(mikron.core/valid? <schema> <value>)`. Returns true if `<value>` conforms to `<schema>`, false otherwise.
