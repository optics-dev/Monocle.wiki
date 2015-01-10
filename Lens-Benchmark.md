## Protocol

10 fork of the jvm, each with 20 warmup and 20 samples iterations, resulting in 200 samples iterations per method. Each iteration corresponds to 1 second, so potentially millions of run.

To reproduce, clone Monocle and run following commands:
```
sbt
project monocle-bench
monocle-bench/run -rf=csv .*Lens.* 
```

Benchmarks were generated using [jmh](http://openjdk.java.net/projects/code-tools/jmh/) with the following [code](https://github.com/julien-truffaut/Monocle/tree/78b64f20ace4f9f0dd88b4f56740c2c37231beca/bench/src/main/scala/monocle/bench)


`lensGetX` means the method `get` of `Lens` was benchmarked using `x` composition, e.g.

```scala
def get3() = (lens1 composeLens lens2 composeLens lens3 composeLens lens4).get(x)
```

## Formatted Results
|Method|Monocle / Std|Scalaz / Std|Shapeless / Std|Std (ops/s)|Monocle (ops/s)|Scalaz (ops/s)|Shapeless (ops/s)|
|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|
|lensGet0|50 %|10 %|8 %|520415164|260607533|56506198|42355028|
|lensGet3|15 %|2 %|2 %|397312254|62296871|8422745|9165284|
|lensGet6|12 %|1 %|2 %|266392925|34227115|4506491|5374385|
|lensModify0|64 %|29 %|8 %|141960519|91403311|42213923|12763869|
|lensModify3|29 %|15 %|5 %|44753487|13328896|6820083|2441834|
|lensModify6|29 %|14 %|5 %|25640666|7657788|3686806|1438989|
|lensModifyF0|60 %|41 %|N/A|61647605|37464030|25461557|N/A|
|lensModifyF3|25 %|20 %|N/A|29834027|7756648|6210862|N/A|
|lensModifyF6|31 %|23 %|N/A|15000977|4659864|3482782|N/A|
|lensSet0|85 %|20 %|13 %|169365371|144650617|35412803|22952213|
|lensSet3|35 %|14 %|7 %|45394211|16053413|6448510|3374377|
|lensSet6|32 %|13 %|7 %|25923937|8505365|3593329|1904065|

## Raw Results
```
"Benchmark","Mode","Threads","Samples","Score","Score Error (99.9%)","Unit"
"monocle.bench.MonocleLensBench.lensGet0","thrpt",1,200,2.6060753328371403E8,318870.43610627315,"ops/s"
"monocle.bench.MonocleLensBench.lensGet3","thrpt",1,200,6.229687122815579E7,302635.4493316702,"ops/s"
"monocle.bench.MonocleLensBench.lensGet6","thrpt",1,200,3.422711545153697E7,25662.84430042183,"ops/s"
"monocle.bench.MonocleLensBench.lensModify0","thrpt",1,200,9.14033113159288E7,554344.7634120208,"ops/s"
"monocle.bench.MonocleLensBench.lensModify3","thrpt",1,200,1.3328896040607663E7,42943.17995657568,"ops/s"
"monocle.bench.MonocleLensBench.lensModify6","thrpt",1,200,7657788.7063667895,19496.03927382697,"ops/s"
"monocle.bench.MonocleLensBench.lensModifyF0","thrpt",1,200,3.746403013361304E7,170194.39102297626,"ops/s"
"monocle.bench.MonocleLensBench.lensModifyF3","thrpt",1,200,7756648.149122311,27177.753135270927,"ops/s"
"monocle.bench.MonocleLensBench.lensModifyF6","thrpt",1,200,4659864.791836398,11310.161647928493,"ops/s"
"monocle.bench.MonocleLensBench.lensSet0","thrpt",1,200,1.4465061763082075E8,419042.97684707685,"ops/s"
"monocle.bench.MonocleLensBench.lensSet3","thrpt",1,200,1.605341307351859E7,66542.00747195951,"ops/s"
"monocle.bench.MonocleLensBench.lensSet6","thrpt",1,200,8505365.581766356,26802.143240363504,"ops/s"
"monocle.bench.ScalazLensBench.lensGet0","thrpt",1,200,5.6506198683025934E7,135537.59929053672,"ops/s"
"monocle.bench.ScalazLensBench.lensGet3","thrpt",1,200,8422745.7087351,21149.911424044138,"ops/s"
"monocle.bench.ScalazLensBench.lensGet6","thrpt",1,200,4506491.228054575,12345.477448303973,"ops/s"
"monocle.bench.ScalazLensBench.lensModify0","thrpt",1,200,4.2213923159707166E7,130498.75603218393,"ops/s"
"monocle.bench.ScalazLensBench.lensModify3","thrpt",1,200,6820083.528100717,25881.91395170322,"ops/s"
"monocle.bench.ScalazLensBench.lensModify6","thrpt",1,200,3686806.8279085634,15081.111026158786,"ops/s"
"monocle.bench.ScalazLensBench.lensModifyF0","thrpt",1,200,2.5461557508569222E7,245844.31526849902,"ops/s"
"monocle.bench.ScalazLensBench.lensModifyF3","thrpt",1,200,6210862.0451625725,66798.25937532465,"ops/s"
"monocle.bench.ScalazLensBench.lensModifyF6","thrpt",1,200,3482782.3924023034,10759.501090807267,"ops/s"
"monocle.bench.ScalazLensBench.lensSet0","thrpt",1,200,3.54128035550067E7,122815.72260091873,"ops/s"
"monocle.bench.ScalazLensBench.lensSet3","thrpt",1,200,6448510.483847729,27127.51206079112,"ops/s"
"monocle.bench.ScalazLensBench.lensSet6","thrpt",1,200,3593329.9752893453,11846.472555372684,"ops/s"
"monocle.bench.ShapelessLensBench.lensGet0","thrpt",1,200,4.235502811996594E7,98846.61663159846,"ops/s"
"monocle.bench.ShapelessLensBench.lensGet3","thrpt",1,200,9165284.676253378,31563.537820339596,"ops/s"
"monocle.bench.ShapelessLensBench.lensGet6","thrpt",1,200,5374385.956982373,11099.279307412065,"ops/s"
"monocle.bench.ShapelessLensBench.lensModify0","thrpt",1,200,1.276386978485321E7,32774.84542828894,"ops/s"
"monocle.bench.ShapelessLensBench.lensModify3","thrpt",1,200,2441834.1457659914,24135.547941957568,"ops/s"
"monocle.bench.ShapelessLensBench.lensModify6","thrpt",1,200,1438989.186739209,3341.5033855988268,"ops/s"
"monocle.bench.ShapelessLensBench.lensSet0","thrpt",1,200,2.2952213240931697E7,61850.29314120147,"ops/s"
"monocle.bench.ShapelessLensBench.lensSet3","thrpt",1,200,3374377.234835273,9939.280198797744,"ops/s"
"monocle.bench.ShapelessLensBench.lensSet6","thrpt",1,200,1904065.1510529965,4412.54800230779,"ops/s"
"monocle.bench.StdLensBench.lensGet0","thrpt",1,200,5.204151644506951E8,1572661.8785393294,"ops/s"
"monocle.bench.StdLensBench.lensGet3","thrpt",1,200,3.973122542652727E8,354195.1166187497,"ops/s"
"monocle.bench.StdLensBench.lensGet6","thrpt",1,200,2.6639292583015138E8,7268315.894324415,"ops/s"
"monocle.bench.StdLensBench.lensModify0","thrpt",1,200,1.4196051973039666E8,4182700.3925757217,"ops/s"
"monocle.bench.StdLensBench.lensModify3","thrpt",1,200,4.475348774449392E7,91361.55678595189,"ops/s"
"monocle.bench.StdLensBench.lensModify6","thrpt",1,200,2.564066697817511E7,57966.709464072854,"ops/s"
"monocle.bench.StdLensBench.lensModifyF0","thrpt",1,200,6.164760517910367E7,311872.20138484467,"ops/s"
"monocle.bench.StdLensBench.lensModifyF3","thrpt",1,200,2.9834027952773657E7,70401.52615905768,"ops/s"
"monocle.bench.StdLensBench.lensModifyF6","thrpt",1,200,1.50009778867396E7,118430.8196141148,"ops/s"
"monocle.bench.StdLensBench.lensSet0","thrpt",1,200,1.6936537199600482E8,440182.5020907923,"ops/s"
"monocle.bench.StdLensBench.lensSet3","thrpt",1,200,4.539421131528446E7,330539.8305539658,"ops/s"
"monocle.bench.StdLensBench.lensSet6","thrpt",1,200,2.592393779726093E7,56936.30901634461,"ops/s"
```