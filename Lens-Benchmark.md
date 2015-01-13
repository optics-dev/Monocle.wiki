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

## Round 2

from branch bench-experiment

|Method|Monocle / Std|Scalaz / Std|Shapeless / Std|Std|Monocle|Scalaz|Shapeless|
|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|
|lensGet0|96 %|16 %|10 %|28757099|27645084|4603201|3078848|
|lensGet3|26 %|3 %|3 %|24658241|6516590|788676|836539|
|lensGet6|17 %|2 %|2 %|20150962|3563068|427769|495240|
|lensModify0|42 %|16 %|5 %|17856460|7538695|3014202|1039272|
|lensModify3|36 %|15 %|5 %|4131072|1523649|651428|218966|
|lensModify6|49 %|18 %|7 %|1807038|896428|339331|128019|
|lensModifyF0|82 %|60 %|N/A|2714718|2240451|1641230|N/A|
|lensModifyF3|29 %|20 %|N/A|2538793|736783|521569|N/A|
|lensModifyF6|40 %|27 %|N/A|1087811|442825|303287|N/A|
|lensSet0|93 %|11 %|5 %|20892594|19507788|2438937|1211416|
|lensSet3|44 %|14 %|7 %|4263003|1908692|610974|304402|
|lensSet6|56 %|18 %|9 %|1847081|1040732|341548|175228|

```scala
"Benchmark","Mode","Threads","Samples","Score","Score Error (99.9%)","Unit"
"monocle.bench.MonocleLensBench.lensGet0","thrpt",1,200,2.7645084042668432E7,93981.40887714471,"ops/s"
"monocle.bench.MonocleLensBench.lensGet3","thrpt",1,200,6516590.557649953,43511.12946965658,"ops/s"
"monocle.bench.MonocleLensBench.lensGet6","thrpt",1,200,3563068.236971983,14336.388532685638,"ops/s"
"monocle.bench.MonocleLensBench.lensModify0","thrpt",1,200,7538695.00519048,22515.662253301012,"ops/s"
"monocle.bench.MonocleLensBench.lensModify3","thrpt",1,200,1523649.253865357,6940.703006628327,"ops/s"
"monocle.bench.MonocleLensBench.lensModify6","thrpt",1,200,896428.3779909968,4124.306301233459,"ops/s"
"monocle.bench.MonocleLensBench.lensModifyF0","thrpt",1,200,2240451.6169886338,10716.604309752665,"ops/s"
"monocle.bench.MonocleLensBench.lensModifyF3","thrpt",1,200,736783.6212184407,3754.5366481675383,"ops/s"
"monocle.bench.MonocleLensBench.lensModifyF6","thrpt",1,200,442825.8762140064,2435.1248851177547,"ops/s"
"monocle.bench.MonocleLensBench.lensSet0","thrpt",1,200,1.9507788136164244E7,72552.21100216967,"ops/s"
"monocle.bench.MonocleLensBench.lensSet3","thrpt",1,200,1908692.6564083663,7737.424242854184,"ops/s"
"monocle.bench.MonocleLensBench.lensSet6","thrpt",1,200,1040732.7827385946,4690.748362443173,"ops/s"
"monocle.bench.ScalazLensBench.lensGet0","thrpt",1,200,4603201.827420829,24024.969122125185,"ops/s"
"monocle.bench.ScalazLensBench.lensGet3","thrpt",1,200,788676.1192074035,9378.916933695953,"ops/s"
"monocle.bench.ScalazLensBench.lensGet6","thrpt",1,200,427769.3834482042,3091.6110343109053,"ops/s"
"monocle.bench.ScalazLensBench.lensModify0","thrpt",1,200,3014202.241138154,52872.60560219884,"ops/s"
"monocle.bench.ScalazLensBench.lensModify3","thrpt",1,200,651428.6834830185,7225.0773631585425,"ops/s"
"monocle.bench.ScalazLensBench.lensModify6","thrpt",1,200,339331.8437375037,4695.1896109822255,"ops/s"
"monocle.bench.ScalazLensBench.lensModifyF0","thrpt",1,200,1641230.360071092,49511.89279061862,"ops/s"
"monocle.bench.ScalazLensBench.lensModifyF3","thrpt",1,200,521569.6032327667,2849.891518241099,"ops/s"
"monocle.bench.ScalazLensBench.lensModifyF6","thrpt",1,200,303287.6353370673,3887.3649772892236,"ops/s"
"monocle.bench.ScalazLensBench.lensSet0","thrpt",1,200,2438937.0838566925,22939.511003623495,"ops/s"
"monocle.bench.ScalazLensBench.lensSet3","thrpt",1,200,610974.9938476302,4891.227225545335,"ops/s"
"monocle.bench.ScalazLensBench.lensSet6","thrpt",1,200,341548.2457663297,1444.3857659152209,"ops/s"
"monocle.bench.ShapelessLensBench.lensGet0","thrpt",1,200,3078848.6965563027,15307.622657739874,"ops/s"
"monocle.bench.ShapelessLensBench.lensGet3","thrpt",1,200,836539.4040325938,2878.4146764635493,"ops/s"
"monocle.bench.ShapelessLensBench.lensGet6","thrpt",1,200,495240.85325469123,1736.9074698664392,"ops/s"
"monocle.bench.ShapelessLensBench.lensModify0","thrpt",1,200,1039272.0567589194,14614.746356687276,"ops/s"
"monocle.bench.ShapelessLensBench.lensModify3","thrpt",1,200,218966.52252322377,2315.4214343792396,"ops/s"
"monocle.bench.ShapelessLensBench.lensModify6","thrpt",1,200,128019.56325705594,1233.1194588874919,"ops/s"
"monocle.bench.ShapelessLensBench.lensSet0","thrpt",1,200,1211416.1479314663,2674.0691844258326,"ops/s"
"monocle.bench.ShapelessLensBench.lensSet3","thrpt",1,200,304402.394028222,1919.8218445240138,"ops/s"
"monocle.bench.ShapelessLensBench.lensSet6","thrpt",1,200,175228.44898851536,423.51667909848646,"ops/s"
"monocle.bench.StdLensBench.lensGet0","thrpt",1,200,2.8757099027866602E7,160117.85766751028,"ops/s"
"monocle.bench.StdLensBench.lensGet3","thrpt",1,200,2.4658241779564094E7,85252.99472096068,"ops/s"
"monocle.bench.StdLensBench.lensGet6","thrpt",1,200,2.0150962584014967E7,54597.51375306051,"ops/s"
"monocle.bench.StdLensBench.lensModify0","thrpt",1,200,1.7856460037468523E7,87978.02209161638,"ops/s"
"monocle.bench.StdLensBench.lensModify3","thrpt",1,200,4131072.725642694,9040.460705544085,"ops/s"
"monocle.bench.StdLensBench.lensModify6","thrpt",1,200,1807038.02784527,4304.806190554818,"ops/s"
"monocle.bench.StdLensBench.lensModifyF0","thrpt",1,200,2714718.3134529926,15016.426101563355,"ops/s"
"monocle.bench.StdLensBench.lensModifyF3","thrpt",1,200,2538793.1402474996,5926.4047526703125,"ops/s"
"monocle.bench.StdLensBench.lensModifyF6","thrpt",1,200,1087811.7564983293,4269.54621371568,"ops/s"
"monocle.bench.StdLensBench.lensSet0","thrpt",1,200,2.089259475871303E7,108559.61305091715,"ops/s"
"monocle.bench.StdLensBench.lensSet3","thrpt",1,200,4263003.588357445,11896.62341549641,"ops/s"
"monocle.bench.StdLensBench.lensSet6","thrpt",1,200,1847081.694487232,4373.461841852735,"ops/s"
```

## round 3

|Method|Monocle / Std|Scalaz / Std|Shapeless / Std|Std|Monocle|Scalaz|Shapeless|
|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|-----------:|
|lensGet0|20.87 %|3.81 %|3.09 %|119074088|24855798|4536406|3674949|
|lensGet3|8.33 %|1.09 %|1.17 %|72852270|6070615|797613|850857|
|lensGet6|7.37 %|1.01 %|1.13 %|43390355|3199287|437463|491183|
|lensModify0|36.97 %|19.25 %|6.30 %|18089569|6687664|3481638|1140332|
|lensModify3|29.73 %|15.59 %|5.40 %|4113462|1222864|641339|222032|
|lensModify6|30.47 %|14.84 %|5.52 %|2371617|722557|352055|130976|
|lensModifyF0|70.79 %|55.37 %|N/A|3372282|2387191|1867221|N/A|
|lensModifyF3|32.60 %|25.82 %|N/A|2069934|674827|534489|N/A|
|lensModifyF6|33.73 %|25.77 %|N/A|1229799|414810|316887|N/A|
|lensSet0|87.40 %|14.83 %|10.01 %|20936710|18299229|3103883|2096807|
|lensSet3|35.56 %|14.53 %|6.97 %|4255807|1513217|618364|296458|
|lensSet6|34.09 %|14.28 %|7.29 %|2404861|819935|343509|175266|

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