# Defining processors

The main entry point to **mikron** is `mikron.core/defprocessors`. Syntax:

```
(defprocessors <symbols>
  {:schemas <schemas>
   :diff    <diff>
   :interp  <interp>})
```

where the parameters are:

- `<symbols>`: a map from any of `#{:pack :unpack :gen :diff :undiff :validate :interp}` to arbitrary symbols to which the respective processors will be bound
- `<schemas>`: a map from schema names to schema definitions (see [Defining schemas](https://github.com/moxaj/mikron/wiki/Defining-schemas))
- `<diff>`: a map from schema names to routes to be used while diffing
- `<interp>`: a map from schema names to routes to be used while interpolating

# Packing and unpacking

Use `(pack <schema> <value>)` to serialize `<value>`.

Use `(unpack <binary>)` to deserialize `<binary>`. Returns `:mikron/invalid` if the message is malformed. Otherwise, returns a map with keys:

- `:value`: the unpacked value
- `:schema`: the schema of the unpacked value
- `:diffed?`: true if the unpacked value is diffed

# Diffing and undiffing

Use `(diff <schema> <old-value> <new-value>)` to calculate the difference between `<old-value>` and `<new-value>`.

Use `(undiff schema <old-value> <diffed-value>)` to reconstruct `<new-value>` from `<old-value>` and the difference, `<diffed-value>`.

# Random data generation

Use `(gen <schema>)` to generate a random value which conforms to `<schema>`.

# Linear interpolation

Use `(interp <schema> <value-1> <value-2> <time-1> <time-2> <time>)`, where

- `<value-1>` is the state of some identity at `<time-1>`
- `<value-2>` is the state of the identity at `<time-2>`
- the return value will be the state of the identity at `<time>`, calculated by linear interpolation

# Validation

Use `(validate <schema> <value>)`. Returns `:mikron/invalid` is `<value>` does not conform to `<schema>`. Returns `<value>` otherwise.
