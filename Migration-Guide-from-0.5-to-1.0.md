# Changes

### Rewrote major Optics using `ProFunctor`
* `Iso`, `Lens`, `Prism`, `Optional` are all defined in term of `Optic`
```scala
type Optic[P[_, _], S, T, A, B] = P[A, B] => P[S, T]
def _iso[P[_, _]: Profunctor]: Optic[P, S, T, A, B]
def _lens[P[_, _]: Strong]: Optic[P, S, T, A, B]
def _prism[P[_, _]: ProChoice]: Optic[P, S, T, A, B]
def _optional[P[_, _]: Step]: Optic[P, S, T, A, B]
```

### No inheritance between Optics
* Optics are now final class or should be considered as if
* All Optics use `asX` methods to transform Optics, e.g. `Prism[S, T, A, B]` has methods `asOptional: Optional[S, T, A, B]`, `asTraversal: Traversal[S, T, A, B]`, ... methods

### Compose direction
* in 0.5, `composeY` meant that the result of the composition is a Optic of type `Y`
* in 1.0, `composeY` means that you compose with an Optic of type `Y`
```scala
// 0.5
class X {
  def composeY[Z <: Y](z: Z): Y
}

// 1.0
class X {
  def composeY(y: Y): Z 
}
```

### Principal method changes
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
  def apply[S, A](_get: S => A, _set: (S, A) => S): SimpleLens[S, A] =
    Lens[S, S, A, A](_get, _set)

  /** Alternative syntax that allows the field type to be inferred rather and explicitly specified. */
  def apply[S]: Constructor[S] = new Constructor[S]
  final class Constructor[S] {
    @inline def apply[A](_get: S => A)(_set: (S, A) => S): SimpleLens[S, A] = Lens[S, S, A, A](_get, _set)
  }
}

// 1.0
object Lens {
  def apply[S, T, A, B](_get: S => A)(_set: (B, S) => T): Lens[S, T, A, B] = ...
}
object SimpleLens {
  @inline def apply[S, A](_get: S => A)(_set: (A, S) => S): SimpleLens[S, A] = 
    Lens(_get)(_set)
}
```

### Use Maybe and IList from scalaz instead of Option and List from std
* `Maybe` can be transformed to `Option` by calling `toOption` 
* `IList` can be transformed to `List` by calling `toList` 
* benefits: no variance, better scalaz support, safer methods

### Merged `HeadOption` and `TailOption` into `Cons` type class

### Macros
* all macros have been moved to `monocle.macros` package
* `mkLens` has been moved to `monocle.macros.internal`, i.e. it is not public anymore. Use `Lenser` or `@Lenses`
