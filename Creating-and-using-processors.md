## Creating the processors

```
(defprocessors [pack unpack] ;; possible processors: pack, unpack, diff, undiff, gen, interp
  {:schemas {}               ;; define all your schemas
   :eq-ops  {}               ;; define your custom equality operators
   :diff    {}               ;; specify which fields to diff
   :interp  {}})             ;; specify which fields to interpolate
```

The generated functions will be bound to the symbols you provide (first
argument of `defprocessors`).

## Packing

Use `(pack <schema> <value> [<meta-schema> <meta-value>])`.
Converts the given value with the optional meta-value to the platform-specific
native format (`byte[]` for Clojure, `ArrayBuffer` for ClojureScript).

## Unpacking

Use `(unpack <raw>)`, where `<raw>` is in the platform-specific native format. Returns
either `:seria/invalid` if the message is malformed, or a map with keys:
- `:value`: the unpacked value
- `:schema`: the schema of the unpacked value
- `:diffed?`: true if the unpacked value is diffed
- `:meta-schema`: the schema of the unpacked meta-value (if it was provided)
- `:meta-value`: the unpacked meta-value (if it was provided)

## Diffing

Use `(diff <schema> <old-value> <new-value>)`. The result will be the difference from
`<new-value>` to `<old-value>.`

## Undiffing

Use `(undiff schema <old-value> <diffed-value>)`. Reconstructs the `<new-value>` from the
`<old-value>` and the difference, `<diffed-value>`.

## Random data generation

Use `(gen <schema>)`. Generates a random value.

## Linear interpolation

Use `(interp <schema> <value-1> <value-2> <time-1> <time-2> <time>)`, where
- `<value-1>` is the state of some identity at `<time-1>`
- `<value-2>` is the state of the identity at `<time-2>`
- the return value will be the state of the identity at `<time>`, calculated
  by linear interpolation
