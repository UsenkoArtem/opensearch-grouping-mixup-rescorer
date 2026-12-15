# GroupingMixupRescorer performance

## Benchmark

`src/jmh` measures one `rescore()` call on a window of hits, the way `grouping_mixup` runs on every shard:

- in-memory index of 500 000 documents in 10 segments, 5 % of them without a group value;
- group field `integer` or `keyword`, 1 000 or 100 000 distinct groups;
- window of 5 000 or 10 000 hits;
- the cheapest decline script, `1 / (_pos + 1)`; `scriptCost` adds a fixed amount of work per execution
  to model heavier scripts;
- `BASELINE` returns the hits unchanged; the rescorer's cost is `CURRENT - BASELINE`.

Run:

```
./gradlew jmh -Pjmh.args="-prof gc"
./gradlew jmh -Pjmh.include=GroupingMixupRescorerBenchmark -Pjmh.results=build/jmh.json
```

The benchmarks are not part of `check`, `assemble` or the plugin bundle.

## Results for v0.2.7

Corretto 21.0.12, JMH 1.37, `-f 1 -wi 5 -i 5 -w 1s -r 1s -prof gc`. Rescorer cost per call (one shard), µs, and
bytes allocated per hit.

| field | groups | window | µs | B/hit |
|---|---|---|---|---|
| int | 1k | 5 000 | 2 833 ± 154 | 662 |
| int | 1k | 10 000 | 6 448 ± 220 | 679 |
| int | 100k | 5 000 | 3 029 ± 436 | 692 |
| int | 100k | 10 000 | 6 696 ± 331 | 715 |
| keyword | 1k | 5 000 | 4 103 ± 172 | 1 003 |
| keyword | 1k | 10 000 | 9 120 ± 490 | 1 014 |
| keyword | 100k | 5 000 | 4 257 ± 145 | 682 |
| keyword | 100k | 10 000 | 10 760 ± 501 | 1 257 |

Where the time goes (JFR, window 5 000, 1k groups):

| frame | integer | keyword |
|---|---|---|
| group-sort comparator lambda + `Integer.compare` + `TimSort` | ~50 % | ~45 % |
| `HashMap.getNode` / `resize` / `putVal` (lookups by boxed doc id) | ~14 % | ~9 % |
| `ArraysSupport.mismatch` (comparing group `BytesRef`s) | ~9 % | — |
| terms dictionary (`LZ4.decompress`, `readByte`) | — | ~4 % |

The rescore is dominated by object sorts whose comparator looks up `HashMap<Integer, HitScriptData>` twice per
comparison, not by reading doc values.
