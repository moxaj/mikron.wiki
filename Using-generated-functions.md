## buffer allocation

Use `(seria.buffer/allocate n)` to allocate a buffer with the size of `n` bytes.

## (un)packing

"(un)packing" is an alias for (de)serialization.

- packing

   Given a schema `:x`, use `(pack-x ...)`. Signature:

   - `[value buffer]`: packs a value to a buffer
   - `[value buffer diff-id]`: `TODO`
   - `[value buffer diff-id diffed?]`: `TODO`

  Returns a `byte[]` or an `ArrayBuffer`.

- unpacking

  Use `(unpack raw)`. `raw` must be a `byte[]` or an `ArrayBuffer`. Returns
  `:seria/invalid` if the message is corrupted, otherwise returns a map with
  the following keys:
  - `:value`: the unpacked value
  - `:schema`: the schema of the unpacked value
  - `:diff-id`: `TODO`
  - `:diffed?`: `TODO`

## (un)diffing

"(un)diffing" is an alias for delta (un)compression - calculating the difference between
two values with a common schema, and later reconstructing the original value.
When packing, if a value is identical to another, only 1 bit is serialized.

- diffing

  Given a schema `:x`, use `(diff-x value-1 value-2)`. Here `value-1` is the "old"
  value, `value-2` is the "new" one.

- undiffing

  Given a schema `:x`, use `(undiff-x value-1 value-2)`. Here `value-1` is the "old"
  value, `value-2` is the delta compressed (diffed) one.

## random data generation

Given a schema `:x`, use `(gen-x)`.

## linear interpolation

Given a schema `:x`, use `(interp-x value-1 value-2 time-1 time-2 time)`.
- `value-1` is the state of an identity at `time-1`
- `value-2` is the state of an identity at `time-2`
- the function returns the interpolated state at `time`
