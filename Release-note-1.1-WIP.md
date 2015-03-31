### All Optics are now abstract classes
* easier to change implementation and maintain backward compatibility
* offer faster implementation using macros or `new` (not recommended)

### Deprecate use of `Maybe` and `IList` in interface
* 1.0.0 replaced `Option` by `scalaz.Maybe` but it turns out that `Maybe` advantages are not worth the cost of moving away from scala std.
* same between `List` and `scalaz.IList`

### Add `Category` related instances and methods
* type classes e.g. `Compose`, `Category`, `Arrow`, `Choice`
* methods e.g. `id`, `codiagonal`, `first`, `second`, `sum`, `product`

### Macro
* `monocle.macros.GenIso` generates `Iso` for case class with a single accessor
* `monocle.macros.GenPrism` generates `Prism` for sealed trait
```scala
case class Meter(d: Double)
GenIso[Meter, Double]: Iso[Meter, Double]

sealed trait Foo
case class Bar(i: Int, b: Boolean)
GenPrism[Foo, Bar]: Prism[Foo, Bar]
```
* `@Lenses` now supports case classes with type parameters [see](https://github.com/julien-truffaut/Monocle/blob/697bbf0ca3cbb1e8e8b3a63626fc45dfca3cd3cf/example/src/test/scala/monocle/LensExample.scala#L62)
* `Lenser` is deprecated, use `GenLens` instead (same functionality but more consistant naming)

### Spark friendly
* Optics and type classes extends `Serializable`

### Syntax
* using optics as an infix operator operator requires a single import `monocle.syntax.apply` or `monocle.syntax._` 