### All Optics are now abstract classes
* easier to change implementation and maintain backward compatibility
* offer faster implementation using macros or `new` (not recommended)

### Deprecate use of `Maybe` and `IList` in interface
* 1.0.0 replaced `Option` by `scalaz.Maybe` but it turns out that `Maybe` advantages are not worth the cost of moving away from scala std.
* same between `List` and `scalaz.IList`

### Add `Category` related instances and methods
* type classes e.g. `Compose`, `Category`, `Arrow`, `Choice`
* methods e.g. `id`, `codiagonal`, `first`, `second`, `sum`, `product`

### Macros to generate `Iso` and `Prism`
* `monocle.macros.GenIso` generates `Iso` for case class with a single accessor
* `monocle.macros.GenPrism` generates `Prism` for sealed trait
```scala
case class Meter(d: Double)
GenIso[Meter, Double]: Iso[Meter, Double]

sealed trait Foo
case class Bar(i: Int, b: Boolean)
GenPrism[Foo, Bar]: Prism[Foo, Bar]
```

### Spark friendly
* Optics and type classes extends `Serializable`