A quick overview of the **seria** workflow:

1. define your config
   ```
   (ns foo.bar)

   {:schemas {:x ...}}
   ```

2. add a build to your `project.clj`
   ```
   :seria {"baz" {:source "/foo/bar.clj"
   ```

3. run `lein seria baz`

4. use your config  
   ```
   (require '[seria.buffer :refer [allocate]]
            '[foo.bar :refer [pack-x gen-x unpack]])

   (let [buffer (allocate 10000)])
     (-> (gen-x) (pack-x buffer) (unpack)))
   ;; allocates a 10Kb buffer, generates an :x, packs it and unpacks it
   ```

For details, please check out
[Composing custom schemas](https://github.com/moxaj/seria/wiki/Composing-custom-schemas),
[Creating and using configs](https://github.com/moxaj/seria/wiki/Creating-and-using-configs) and
[Using generated functions](https://github.com/moxaj/seria/wiki/Using-generated-functions) in particular.
