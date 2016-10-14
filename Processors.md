All public functions reside in the `mikron.core` namespace.

--------------------------------------------------------------------------------

`(defprocessors [opts])`

Generates and registers processors (packer, unpacker, generator, etc. functions) for your schemas. `opts` is a map with keys:

- `:schemas`: a map from schema names (namespace qualified keywords) to schema definitions (see [Schema DSL](https://github.com/moxaj/mikron/wiki/Schema-DSL))

--------------------------------------------------------------------------------

`(allocate-buffer [size])`

Allocates and returns a new buffer with the given size in bytes.

--------------------------------------------------------------------------------

`(pack [schema value])` `(pack [schema value opts])`

Packs`value` as an instance of `schema`. `opts` is a map with keys:

- `:buffer`: the buffer to use, defaults to a 10Kb global buffer (not thread safe!)

--------------------------------------------------------------------------------

`(unpack [binary])`

Unpack a packed value. Returns `:mikron/invalid` if the message is malformed, otherwise a map with keys:

- `:schema`: the schema of the value
- `:value`: the unpacked value

--------------------------------------------------------------------------------

`(gen [schema])`

Generates a random value which conforms to `schema`.

--------------------------------------------------------------------------------

`(valid? [schema value])`

Returns true if `value` conforms to `schema`.
