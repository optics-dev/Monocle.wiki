# Changes

### Rename Optics
* `Iso`, `Lens`, `Prism`, `Optional`, `Traversal` and `Setter` were prepended by a P for Polymorphic
* `SimpleIso`, `SimpleLens`, `SimplePrism`, `SimpleOptional`, `SimpleTraversal` and `SimpleSetter` lost `Simple`
* for example, `Lens` was renamed to `PLens` and `SimpleLens` to `Lens`
* benefits: in practice most optics are not polymorphic, so it is more convenient to have a shorter name for the most used optics.

### No inheritance between Optics
* All Optics use `asX` methods to transform Optics, e.g. `Prism[S, T, A, B]` has methods `asOptional: Optional[S, T, A, B]`, `asTraversal: Traversal[S, T, A, B]`, ... methods
* benefits: 
    * easier to reason about each optic as all methods related to an optic is in a single file
    * better performances by reducing indirection, benchmarks can be found [here](https://github.com/julien-truffaut/Monocle/wiki/Benchmark)

### Compose direction
* in 0.5, `composeY` meant that the result of the composition is an Optic of type `Y`
* in 1.0, `composeY` means that you compose with an Optic of type `Y`
```scala
// 0.5
class Lens[S, T, A, B] {
  def composeOptional[C, D](optional: Optional[A, B, C, D]): Optional[S, T, C, D]
  def composeOptional[C, D](prism   :    Prism[A, B, C, D]): Optional[S, T, C, D]
}

// 1.0
class Lens[S, T, A, B] {
  def composeOptional[C, D](optional: Optional[A, B, C, D]): Optional[S, T, C, D]
  def composePrism[C, D](   prism   :    Prism[A, B, C, D]): Optional[S, T, C, D]
}
```
* benefits: 
    * more intuitive definition
    * possibility to copy paste entire path from one optic to another

### Main method changes
* removed `set`, `modify`, `setOption`, `modifyOption`
* `setF` became `set`
* `setFOption` became `setMaybe`
* `modifyF` became `modify`
* `modifyFOption` became `modifyMaybe`
* `modifyF` became `lift` or `multiLift` depending on the Optic
* `getOption` became `getMaybe`

### Simplified Constructors
* Curry Optics constructor and merged Simple Optic constructors
* Shuffle methods and parameters order to be consistent between Optics
```scala
// 0.5
object Lens {
  def apply[S, T, A, B](_get: S => A, _set: (S, B) => T): Lens[S, T, A, B] = ...
}
object SimpleLens {
  def apply[S, A](_get: S => A, _set: (S, A) => S): SimpleLens[S, A] = ...

  /** Alternative syntax that allows the field type to be inferred rather and explicitly specified. */
  def apply[S]: Constructor[S] = new Constructor[S]
  final class Constructor[S] {
    def apply[A](_get: S => A)(_set: (S, A) => S): SimpleLens[S, A] = ...
  }
}

// 1.0
object PLens {
  def apply[S, T, A, B](_get: S => A)(_set: B => S => T): PLens[S, T, A, B] = ...
}
object Lens {
  def apply[S, A](_get: S => A)(_set: A => S => S): Lens[S, A] = ...
}
```

### Use Maybe and IList from scalaz instead of Option and List from std
* `Maybe` can be transformed to `Option` by calling `toOption` 
* `IList` can be transformed to `List` by calling `toList` 
* benefits: no variance, better scalaz support, safer methods

### Renamed syntax
| Method           | 0.5                      | 1.0                        |
| ---------------- |:------------------------:|:--------------------------:|
| composeTraversal | <code> &#124;->> </code> | <code> ^&#124;->> </code>  |
| composeOptional  | <code> &#124;-?  </code> | <code> ^&#124;-?  </code>  |
| composePrism     | <code> <-?       </code> | <code> ^<-? </code>        |
| composeLens      | <code> &#124;->  </code> | <code> ^&#124;->  </code>  |
| composeIso       | <code> <->       </code> | <code> ^<-> </code>        |
| applyTraversal   | <code> &#124;->> </code> | <code> &&#124;->> </code>  | 
| applyOptional    | <code> &#124;-?  </code> | <code> &&#124;-?  </code>  |
| applyPrism       | <code> <-?       </code> | <code> &<-? </code>        |
| applyLens        | <code> &#124;->  </code> | <code> &&#124;->  </code>  |
| applyIso         | <code> <->       </code> | <code> &<-> </code>        |

### Simplified type classes
* merged `HeadOption` and `TailOption` into `Cons`
* merged `Head` and `Tail` into `Cons1`
* merged `InitOption` and `LastOption` into `Snoc`
* merged `Init` and `Last` into `Snoc1`
* removed `SafeCast` as it was simply a way to summon `Prism` implicitly
* removed `AtBit` and defined `Index[S, Int, Boolean]` where `S` is a numeric type

### Macros
* all macros have been moved to `monocle.macros` package
* `mkLens` has been moved to `monocle.macros.internal`, i.e. it is not public anymore. Use `Lenser` or `@Lenses`