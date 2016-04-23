Google's [protobuf](https://github.com/google/protobuf) currently runs circles around
seria (benchmarks to come), but compared to schema-less solutions, seria does pretty well:

![benchmarks](https://raw.githubusercontent.com/moxaj/seria/master/benchmarks.png)

Stress data were `:snapshots`:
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
This of course heavily favors seria (which for example does not serialize the
keys of the records).

Considering a list of 3 to 5 doubles, we get the following results:

![benchmarks](https://raw.githubusercontent.com/moxaj/seria/master/benchmarks2.png)

Even with such a simple schema, seria performs a roundtrip roughly twice as fast
as the next contender!

## Notes

You can find all relevant code in the `seria.benchmark` namespace (located at
`src/clj/seria/benchmark.clj`). If you feel I'm misusing any of the serialization
libraries, please tell!
