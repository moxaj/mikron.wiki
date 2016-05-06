Stress data schema were `:snapshots`:

```
{:body     [:record {:user-data [:record {:id :int}]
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

Benchmark results (percentage based, slowest/largest is 100%):

![benchmarks](https://raw.githubusercontent.com/moxaj/mikron/master/benchmarks.png)

**mikron** is roughly **4** times faster and produces slightly more compact binary frames
than the next contender.

## Notes

- keep in mind that all serialization libraries have different pros and cons, so even
  though one's score above might not seem impressive, it may be that:
  - it's not fit for my case (mostly because it is schema-less)
  - I don't use it to its full potential
- Google's [protobuf](https://github.com/google/protobuf) currently runs circles around
  mikron (benchmarks to come)
- you can find all relevant code in the `mikron.benchmark` namespace (located at
  `src/clj/mikron/benchmark.clj`). If you feel I'm misusing any of the libraries,
  please reach out to me, file an issue, or submit a PR!
- benchmarks done by [criterium](https://github.com/hugoduncan/criterium)
- diagram courtesy of [proto-repl-charts](https://atom.io/packages/proto-repl-charts)
