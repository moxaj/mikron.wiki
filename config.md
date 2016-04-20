# seria configs

The second form in your chosen namespace should be a map with the following keys:

- `:schemas`: this is where you define your schemas, see [DSL](#https://github.com/moxaj/seria/wiki/dsl).
- `:processors`: a subset of `[:pack :diff :gen]` (defaults to the full set).
  - `:pack`: (un)packing functions
  - `:diff`: (un)diffing functions
  - `:gen`: random data generating functions
- `:eq-ops`: a map from schemas / types to quoted symbols. A key-value pair `[x f]` means
  pairs of `x`'s will be compared for equality with the function to which `f` resolves.

That's it!
