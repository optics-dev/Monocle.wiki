These benchmarks were generated using Java Micro benchmark with the following [code](https://github.com/julien-truffaut/Monocle/tree/2fce8bec651f1dc2296f75344eda2de128c703df/bench/src/main/scala/monocle/bench). You can run then on your machine using ```sbt monocle-bench/run```.

`get x` means the method `get` was benchmarked using x composition, e.g.

```scala
def get3() = (lens1 composeLens lens2 composeLens lens3 composeLens lens4).get(x)
```

### Lens Benchmark

| Method     | std        | 1.0       | 1.0 / std |
|-----------:|-----------:|----------:|----------:|
|      get 0 | 1215912421 | 490626792 |   40.35 % |
|      get 3 |  646051503 |  65545757 |   10.15 % |
|      get 6 |  404363639 |  33933016 |    8.39 % |
|      set 0 |  226999426 | 207859252 |   91.57 % |
|      set 3 |   43527376 |  16230866 |   37.29 % |
|      set 6 |   26670495 |   8604529 |   32.26 % |
|   modify 0 |  212377748 |  96097213 |   45.25 % |
|   modify 3 |   42660450 |  13356948 |   31.31 % |
|   modify 6 |   26378050 |   7679790 |   29.11 % |
|  modifyF 0 |   67250991 |  38578475 |   57.36 % |
|  modifyF 3 |   42281884 |   7808191 |   18.47 % |
|  modifyF 6 |   15430929 |   4669301 |   30.26 % |

### Prism Benchmark

| Method     | std        | 1.0       | 1.0 / std |
|-----------:|-----------:|----------:|----------:|
| getMaybe 0 |  297893472 | 260314590 |   87.39 % |
| getMaybe 3 |   68579766 |  40103771 |   58.48 % |
| getMaybe 6 |   36694008 |  26699134 |   72.76 % |
|   modify 0 |   78565817 | 113882414 |  144.95 % |
|   modify 3 |   28113727 |  14394229 |   51.20 % |
|   modify 6 |   17754691 |   8713517 |   49.08 % |