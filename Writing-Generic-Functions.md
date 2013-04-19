Breeze is designed so that you can write generic functions on Vectors and Matrices relatively easily. To enable this, Breeze has several [[operator bundles]] that allow you to specify which kinds of operations you want the types to have. For example, say you wanted to make a method that divides a vector by its dot product with another, then you could write this code:
```scala
def myMethod[T, Scalar](t: T, u: T)(implicit vspace: InnerProductSpace[T, Scalar]) = {
   import vspace._
   t / (t dot u)
}
```
"Inner Product" is another word for "dot product," and an [[InnerProductSpace]] is just a [[VectorSpace]] that has a dot product. See [[operator bundles]] for more available bundles.

You can also be explicit about what operations you want. For example, if you just want addition, you can say:

```scala
def myMethod[T](t: T)(implicit isNumeric: T=>NumericOps[T], canAdd: BinaryOp[T, T, OpAdd, T]) = {
  // ...
}
```

This gets fairly cumbersome with more than a few operators, and it's not recommended.