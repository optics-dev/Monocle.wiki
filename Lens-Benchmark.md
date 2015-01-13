## Protocol

10 forks of the jvm, each with 20 warm-up and 20 samples iterations, resulting in 200 samples iterations per method. Each iteration corresponds to potentially millions of run.

Update: Each method (`get`, `set`, `modify`, `modifyF`) is applied on every element of a randomly generated array of 100 `Nested0`.

To reproduce, clone Monocle and run following commands:
```
sbt
project monocle-bench
monocle-bench/run -rf=csv .*Lens.* 
```

Benchmarks were generated using [jmh](http://openjdk.java.net/projects/code-tools/jmh/) with the following [code](https://github.com/julien-truffaut/Monocle/tree/26c3036c986fd7c51c13ce316840f80a5f8bb1c2/bench/src/main/scala/monocle/bench)


`lensGetX` means the method `get` of `Lens` was benchmarked using `x` composition, e.g.

```scala
def get3() = (lens1 composeLens lens2 composeLens lens3 composeLens lens4).get(x)
```

## Formatted Results

|Method|Monocle / Std (%)|Scalaz / Std (%)|Shapeless / Std (%)|Std (ops/s)|Monocle (ops/s)|Scalaz (ops/s)|Shapeless (ops/s)|
|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|
|lensGet0|20.87|3.81|3.09|119074088|24855798|4536406|3674949|
|lensGet3|8.33|1.09|1.17|72852270|6070615|797613|850857|
|lensGet6|7.37|1.01|1.13|43390355|3199287|437463|491183|
|lensModify0|36.97|19.25|6.30|18089569|6687664|3481638|1140332|
|lensModify3|29.73|15.59|5.40|4113462|1222864|641339|222032|
|lensModify6|30.47|14.84|5.52|2371617|722557|352055|130976|
|lensModifyF0|70.79|55.37|N/A|3372282|2387191|1867221|N/A|
|lensModifyF3|32.60|25.82|N/A|2069934|674827|534489|N/A|
|lensModifyF6|33.73|25.77|N/A|1229799|414810|316887|N/A|
|lensSet0|87.40|14.83|10.01|20936710|18299229|3103883|2096807|
|lensSet3|35.56|14.53|6.97|4255807|1513217|618364|296458|
|lensSet6|34.09|14.28|7.29|2404861|819935|343509|175266|

## Take away

* `get` is the method with the biggest performance hit. It is most likely due to the transformation of scala field access into a `Function1` and it is also unlikely that we can improve the current performance.
* For all methods except `get`, Monocle is at worst 3 times less fast than standard scala. This means that for any significant work, `Lens` overheard will be negligible.

## Raw Results

```
"Benchmark","Mode","Threads","Samples","Score","Score Error (99.9%)","Unit"
"monocle.bench.MonocleLensBench.lensGet0","thrpt",1,200,2.4855798231247243E7,66872.78499372434,"ops/s"
"monocle.bench.MonocleLensBench.lensGet3","thrpt",1,200,6070615.175114831,36260.58237236766,"ops/s"
"monocle.bench.MonocleLensBench.lensGet6","thrpt",1,200,3199287.7864044933,16499.88394531258,"ops/s"
"monocle.bench.MonocleLensBench.lensModify0","thrpt",1,200,6687664.282254794,39714.4329485002,"ops/s"
"monocle.bench.MonocleLensBench.lensModify3","thrpt",1,200,1222864.1718526718,4962.232893043387,"ops/s"
"monocle.bench.MonocleLensBench.lensModify6","thrpt",1,200,722557.1532256997,2400.312834852751,"ops/s"
"monocle.bench.MonocleLensBench.lensModifyF0","thrpt",1,200,2387191.174456379,8439.121881242205,"ops/s"
"monocle.bench.MonocleLensBench.lensModifyF3","thrpt",1,200,674827.5374765923,2501.5502938372997,"ops/s"
"monocle.bench.MonocleLensBench.lensModifyF6","thrpt",1,200,414810.5323040902,1813.7966733934309,"ops/s"
"monocle.bench.MonocleLensBench.lensSet0","thrpt",1,200,1.829922966779939E7,57072.50357203397,"ops/s"
"monocle.bench.MonocleLensBench.lensSet3","thrpt",1,200,1513217.5826794573,4952.553776581269,"ops/s"
"monocle.bench.MonocleLensBench.lensSet6","thrpt",1,200,819935.2004576478,2841.3068175924154,"ops/s"
"monocle.bench.ScalazLensBench.lensGet0","thrpt",1,200,4536406.036748745,129188.34195074743,"ops/s"
"monocle.bench.ScalazLensBench.lensGet3","thrpt",1,200,797613.3986780876,2069.8037349364818,"ops/s"
"monocle.bench.ScalazLensBench.lensGet6","thrpt",1,200,437463.79512826866,4090.030481552326,"ops/s"
"monocle.bench.ScalazLensBench.lensModify0","thrpt",1,200,3481638.0280484203,12368.352296485338,"ops/s"
"monocle.bench.ScalazLensBench.lensModify3","thrpt",1,200,641339.1643553303,2392.306032551143,"ops/s"
"monocle.bench.ScalazLensBench.lensModify6","thrpt",1,200,352055.2645223356,2157.6552136155233,"ops/s"
"monocle.bench.ScalazLensBench.lensModifyF0","thrpt",1,200,1867221.4060423865,5657.9409592242155,"ops/s"
"monocle.bench.ScalazLensBench.lensModifyF3","thrpt",1,200,534489.9838300386,1348.5988160894221,"ops/s"
"monocle.bench.ScalazLensBench.lensModifyF6","thrpt",1,200,316887.5841823439,1302.9211892390676,"ops/s"
"monocle.bench.ScalazLensBench.lensSet0","thrpt",1,200,3103883.0259073908,15565.20124254052,"ops/s"
"monocle.bench.ScalazLensBench.lensSet3","thrpt",1,200,618364.2892861727,4536.534106875955,"ops/s"
"monocle.bench.ScalazLensBench.lensSet6","thrpt",1,200,343509.2788578689,1448.2736876657548,"ops/s"
"monocle.bench.ShapelessLensBench.lensGet0","thrpt",1,200,3674949.9062970225,17874.977602112067,"ops/s"
"monocle.bench.ShapelessLensBench.lensGet3","thrpt",1,200,850857.0416193922,3091.0362657176097,"ops/s"
"monocle.bench.ShapelessLensBench.lensGet6","thrpt",1,200,491183.5084431175,1473.6426725215097,"ops/s"
"monocle.bench.ShapelessLensBench.lensModify0","thrpt",1,200,1140332.1539987314,5080.917116262965,"ops/s"
"monocle.bench.ShapelessLensBench.lensModify3","thrpt",1,200,222032.2808872496,2582.591087786324,"ops/s"
"monocle.bench.ShapelessLensBench.lensModify6","thrpt",1,200,130976.57136638522,416.50680802369425,"ops/s"
"monocle.bench.ShapelessLensBench.lensSet0","thrpt",1,200,2096807.161392009,12060.417115736129,"ops/s"
"monocle.bench.ShapelessLensBench.lensSet3","thrpt",1,200,296458.0931006476,3925.2731904469756,"ops/s"
"monocle.bench.ShapelessLensBench.lensSet6","thrpt",1,200,175266.40748255915,544.7750357569518,"ops/s"
"monocle.bench.StdLensBench.lensGet0","thrpt",1,200,1.1907408881652237E8,2402043.2967818277,"ops/s"
"monocle.bench.StdLensBench.lensGet3","thrpt",1,200,7.285227029599395E7,534977.7410286046,"ops/s"
"monocle.bench.StdLensBench.lensGet6","thrpt",1,200,4.33903551357634E7,151022.74602398195,"ops/s"
"monocle.bench.StdLensBench.lensModify0","thrpt",1,200,1.8089569845012277E7,139808.75681620976,"ops/s"
"monocle.bench.StdLensBench.lensModify3","thrpt",1,200,4113462.238939792,18076.97552336182,"ops/s"
"monocle.bench.StdLensBench.lensModify6","thrpt",1,200,2371617.8405005923,6342.693303648368,"ops/s"
"monocle.bench.StdLensBench.lensModifyF0","thrpt",1,200,3372282.851378219,12964.441742576544,"ops/s"
"monocle.bench.StdLensBench.lensModifyF3","thrpt",1,200,2069934.943983309,5617.167135520344,"ops/s"
"monocle.bench.StdLensBench.lensModifyF6","thrpt",1,200,1229799.7559508125,3340.6696673790193,"ops/s"
"monocle.bench.StdLensBench.lensSet0","thrpt",1,200,2.0936710994510632E7,102635.21684945516,"ops/s"
"monocle.bench.StdLensBench.lensSet3","thrpt",1,200,4255807.19554759,9871.191127049977,"ops/s"
"monocle.bench.StdLensBench.lensSet6","thrpt",1,200,2404861.799550747,6790.158241363608,"ops/s"
```