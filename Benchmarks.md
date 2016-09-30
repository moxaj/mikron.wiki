The performance of **mikron** on the JVM was compared to a multitude of other serialization libraries or methods available for Clojure. The selected few were:

- standard java serialization
- edn (`pr-str` + `read-string`)
- [cheshire](https://github.com/dakrone/cheshire) (**json** and **smile** encoding)
- [nippy](https://github.com/ptaoussanis/nippy)
- [transit](https://github.com/cognitect/transit-clj)
- [gloss](https://github.com/ztellman/gloss)
- [octet](https://github.com/funcool/octet)
- [abracad](https://github.com/damballa/abracad) (avro wrapper)
- [clj-kryo](https://github.com/runa-labs/clj-kryo) (kryo wrapper)

# Stress data

Two schemas were chosen for the benchmarks (see `:doubles` and `:snapshot` below). The former is a more or less equal playground for each serialization method - with such a simple schema, knowing it beforehand doesn't give you much of an advantage. The latter is a lot more complex and showcases where **mikron** really shines.

```
{:doubles  [:list :double]

 :body     [:record {:user-data [:record {:id :int}]
                     :position  :coord
                     :angle     :float
                     :body-type [:enum [:dynamic :static :kinetic]]
                     :fixtures  [:list :fixture]}]
 :fixture  [:record {:user-data [:record {:color :int}]
                     :coords    [:list :coord]}]
 :coord    [:tuple [:float :float]]
 :snapshot [:record {:time   :long
                     :bodies [:list :body]}]}
```

# Results

TODO diagrams go here

# Notes

- keep in mind that all serialization libraries have different pros and cons, so even though one's score above might not seem impressive, it may be that:

  - it's not fit for my case (mostly because it is schema-less)
  - I don't use it to its full potential

- you can find all relevant code in the `mikron.benchmark` namespace

- benchmarks done by [criterium](https://github.com/hugoduncan/criterium)

- diagrams courtesy of [proto-repl-charts](https://atom.io/packages/proto-repl-charts)
