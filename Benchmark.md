These benchmarks are generated using Java Micro benchmark with the following [code](https://github.com/julien-truffaut/Monocle/tree/2fce8bec651f1dc2296f75344eda2de128c703df/bench/src/main/scala/monocle/bench). You can run then on your machine using ```sbt monocle-bench/run```.

`get x` means the method `get` was benchmarked using x composition, e.g.

```scala
def get3() = (lens1 composeLens lens2 composeLens lens3 composeLens lens4).get(x)
```

The second and third columns compare the number of operations per seconds between standard Scala (std) and Monocle 1.0.1. Most importantly, the last column calculates the efficiency of Monocle comparing to standard scala e.g. 50% means that standard scala is twice faster than Monocle.

### Lens Benchmark

| Method     | std (ops/s) | 1.0.1 (ops/s) | 1.0.1 / std |
|-----------:|------------:|--------------:|------------:|
|      get 0 |  1215912421 |     490626792 |     40.35 % |
|      get 3 |   646051503 |      65545757 |     10.15 % |
|      get 6 |   404363639 |      33933016 |      8.39 % |
|      set 0 |   226999426 |     207859252 |     91.57 % |
|      set 3 |    43527376 |      16230866 |     37.29 % |
|      set 6 |    26670495 |       8604529 |     32.26 % |
|   modify 0 |   212377748 |      96097213 |     45.25 % |
|   modify 3 |    42660450 |      13356948 |     31.31 % |
|   modify 6 |    26378050 |       7679790 |     29.11 % |
|  modifyF 0 |    67250991 |      38578475 |     57.36 % |
|  modifyF 3 |    42281884 |       7808191 |     18.47 % |
|  modifyF 6 |    15430929 |       4669301 |     30.26 % |

### Prism Benchmark

| Method     | std (ops/s) | 1.0.1 (ops/s) | 1.0.1 / std |
|-----------:|------------:|--------------:|------------:|
| getMaybe 0 |   297893472 |     260314590 |     87.39 % |
| getMaybe 3 |    68579766 |      40103771 |     58.48 % |
| getMaybe 6 |    36694008 |      26699134 |     72.76 % |
|   modify 0 |    78565817 |     113882414 |    144.95 % |
|   modify 3 |    28113727 |      14394229 |     51.20 % |
|   modify 6 |    17754691 |       8713517 |     49.08 % |

### Interesting Results

* `Lens` get is a least efficient method comparing to vanilla scala. I suppose the JVM is giving a special treatment to field access.
* I don't know why `Prism` modify 0 gives better results than the std counter part, here is the benchmark code for [Prism](https://github.com/julien-truffaut/Monocle/blob/2fce8bec651f1dc2296f75344eda2de128c703df/bench/src/main/scala/monocle/bench/MonoclePrismBench.scala#L23) and [std](https://github.com/julien-truffaut/Monocle/blob/2fce8bec651f1dc2296f75344eda2de128c703df/bench/src/main/scala/monocle/bench/StdPrismBench.scala#L9-L10)

### Raw Benchmark

    [info] Benchmark                                      Mode  Samples           Score  Score error  Units
    [info] m.b.MonocleLensBench.get0                     thrpt      200   490626792.769   398890.369  ops/s
    [info] m.b.MonocleLensBench.get3                     thrpt      200    65545757.618   726950.428  ops/s
    [info] m.b.MonocleLensBench.get6                     thrpt      200    33933016.971   637402.980  ops/s
    [info] m.b.MonocleLensBench.modify0                  thrpt      200    96097213.211   445855.240  ops/s
    [info] m.b.MonocleLensBench.modify3                  thrpt      200    13356948.991    40364.170  ops/s
    [info] m.b.MonocleLensBench.modify6                  thrpt      200     7679790.568    18382.180  ops/s
    [info] m.b.MonocleLensBench.modifyF0                 thrpt      200    38578475.954   132111.057  ops/s
    [info] m.b.MonocleLensBench.modifyF3                 thrpt      200     7808191.171    20213.106  ops/s
    [info] m.b.MonocleLensBench.modifyF6                 thrpt      200     4669301.727    11180.472  ops/s
    [info] m.b.MonocleLensBench.set0                     thrpt      200   207859252.700   782807.027  ops/s
    [info] m.b.MonocleLensBench.set3                     thrpt      200    16230866.315    44234.576  ops/s
    [info] m.b.MonocleLensBench.set6                     thrpt      200     8604529.189    27374.701  ops/s
    [info] m.b.MonoclePrismBench.getMaybe0               thrpt      200   260314590.480   838296.319  ops/s
    [info] m.b.MonoclePrismBench.getMaybe3               thrpt      200    40103771.639    39090.023  ops/s
    [info] m.b.MonoclePrismBench.getMaybe6               thrpt      200    26699134.944    42430.337  ops/s
    [info] m.b.MonoclePrismBench.modify0                 thrpt      200   113882414.359   330133.539  ops/s
    [info] m.b.MonoclePrismBench.modify3                 thrpt      200    14394229.860    56494.841  ops/s
    [info] m.b.MonoclePrismBench.modify6                 thrpt      200     8713517.035    49687.009  ops/s
    [info] m.b.MonocleTraversalBench.caseClassGetAll     thrpt      200     4124147.848    22445.105  ops/s
    [info] m.b.MonocleTraversalBench.caseClassModify     thrpt      200    10360533.504    89538.254  ops/s
    [info] m.b.MonocleTraversalBench.caseClassSet        thrpt      200    10593179.214   132993.773  ops/s
    [info] m.b.MonocleTraversalBench.collectionGetAll    thrpt      200       23343.756       53.767  ops/s
    [info] m.b.MonocleTraversalBench.collectionModify    thrpt      200       55175.692      668.859  ops/s
    [info] m.b.MonocleTraversalBench.collectionSet       thrpt      200       56621.539      886.957  ops/s
    [info] m.b.StdLensBench.get0                         thrpt      200  1215912421.453   975971.072  ops/s
    [info] m.b.StdLensBench.get3                         thrpt      200   646051503.469  1696073.771  ops/s
    [info] m.b.StdLensBench.get6                         thrpt      200   404363639.760   306671.670  ops/s
    [info] m.b.StdLensBench.modify0                      thrpt      200   212377748.441  1135315.630  ops/s
    [info] m.b.StdLensBench.modify3                      thrpt      200    42660450.991    96599.795  ops/s
    [info] m.b.StdLensBench.modify6                      thrpt      200    26378050.260    74351.145  ops/s
    [info] m.b.StdLensBench.modifyF0                     thrpt      200    67250991.310   207351.325  ops/s
    [info] m.b.StdLensBench.modifyF3                     thrpt      200    42281884.337   202173.605  ops/s
    [info] m.b.StdLensBench.modifyF6                     thrpt      200    15430929.156    38899.686  ops/s
    [info] m.b.StdLensBench.set0                         thrpt      200   226999426.603  1252220.695  ops/s
    [info] m.b.StdLensBench.set3                         thrpt      200    43527376.644   116913.372  ops/s
    [info] m.b.StdLensBench.set6                         thrpt      200    26670495.593    69261.467  ops/s
    [info] m.b.StdPrismBench.getMaybe0                   thrpt      200   297893472.520   738035.272  ops/s
    [info] m.b.StdPrismBench.getMaybe3                   thrpt      200    68579766.273   146378.565  ops/s
    [info] m.b.StdPrismBench.getMaybe6                   thrpt      200    36694008.256   103071.054  ops/s
    [info] m.b.StdPrismBench.modify0                     thrpt      200    78565817.786   202485.275  ops/s
    [info] m.b.StdPrismBench.modify3                     thrpt      200    28113727.221    74744.272  ops/s
    [info] m.b.StdPrismBench.modify6                     thrpt      200    17754691.871   234715.595  ops/s
    [info] m.b.StdTraversalBench.caseClassGetAll         thrpt      200    57882660.283   195338.863  ops/s
    [info] m.b.StdTraversalBench.caseClassModify         thrpt      200   266332286.023  3158340.986  ops/s
    [info] m.b.StdTraversalBench.caseClassSet            thrpt      200   294902701.676  1671638.950  ops/s
    [info] m.b.StdTraversalBench.collectionGetAll        thrpt      200      190248.969      503.692  ops/s
    [info] m.b.StdTraversalBench.collectionModify        thrpt      200      503448.900      599.037  ops/s
    [info] m.b.StdTraversalBench.collectionSet           thrpt      200      554949.856      740.539  ops/s
