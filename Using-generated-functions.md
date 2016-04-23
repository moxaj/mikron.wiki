## buffer allocation

Use `(seria.buffer/allocate n)` to allocate a buffer with the size of `n` bytes.

## (un)packing

- packing

   Given a schema `:x`, use `(pack-x ...)`. Signature:

   - `[value buffer]`: packs a value to a buffer
   - `[value buffer diff-id]`: `TODO`
   - `[value buffer diff-id diffed?]`: `TODO`

  Returns a `byte[]` or an `ArrayBuffer`.

- unpack

  Use `(unpack raw)`. `raw` must be a `byte[]` or an `ArrayBuffer`. Returns
  `:seria/invalid` if the message is corrupted, otherwise returns a map with
  the following keys:
  - `:value`: the unpacked value
  - `:schema`: the schema of the unpacked value
  - `:diff-id`: `TODO`
  - `:diffed?`: `TODO`

## (un)diffing

- diffing

  Given a schema `:x`, use `(diff-x value-1 value-2)`.

- undiffing

  Given a schema `:x`, use `(undiff-x value-1 value-2)`.

## random data generation

Given a schema `:x`, use `(gen-x)`.

## linear interpolation

Given a schema `:x`, use `(interp-x value-1 value-2 time-1 time-2 time)`.
