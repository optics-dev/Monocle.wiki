# Changes

### No inheritance between Optics

### Principal method changes
* removed `set`, `modify`, `setOption`, `modifyOption`
* `setF` became `set`
* `modifyF` became `modify`
* `modifyF` became `lift` or `multiLift` depending on the Optic
* `getOption` became `getMaybe`

### Simplified Constructors

### Use Maybe and IList from scalaz instead of Option and List from std
* `Maybe` can be transformed to `Option` by calling `toOption` 
* `IList` can be transformed to `List` by calling `toList` 
* benefits: no variance, better scalaz support, safer methods

### Merged `HeadOption` and `TailOption` into `Cons` type class


