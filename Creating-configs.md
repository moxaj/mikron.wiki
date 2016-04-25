1. Create a new namespace with two top-level forms: and `ns` form, and a map, which
   will describe your config:

   ```
   (ns foo.bar)

   {:schemas {:baz [:vector :int]}} ;; This is your config
   ```

   Available keys:

   - `:schemas`: this is where you define your schemas, see [Composing custom schemas](https://github.com/moxaj/seria/wiki/Composing-custom-schemas)
   - `:processors`: a subset of `[:pack :diff :gen]` (defaults to the full set).
     - `:pack`: (un)packing functions
     - `:diff`: (un)diffing functions
     - `:gen`: random data generating functions
   - `:eq-ops`: a map from schemas / types to quoted symbols. A key-value pair `[x f]` means
     pairs of `x`'s will be compared for equality with the function to which `f` resolves

2. Add a seria build to your `project.clj`:

   ```
   (defproject ...
     ...
     :seria {"qux" {:source "/foo/bar.clj"}})
     ...)
   ```

3. Run `lein seria qux`

   Now you have all your generated functions ready to use.

## Notes

- `lein seria <...>` calls preserve the name of the namespace and your original
  config - but re-generate everything else, so it's best not to modify anything else
- use quoted and namespace qualified symbols in your config: like `'apple/orange`; `require`'s
  will be automatically handled
- in *extremely* rare cases, the names of the generated functions might clash -
  would it happen, please rename the affected schemas
