A UnaryOp is an [[operator|operators]] that is used as an implicit for performing an operation on one object. Its type signature is:

```scala
trait UnaryOp[A, +Op <: OpType, +R]
```

A BinaryOp has a method `apply(A):R` that performs the operation on the input. The `OpType` is just a marker trait for the kind of operation. See [[Operators]] for more information on OpTypes.

As an example, suppose you have a [[DenseVectors|DenseVector]][Double] `a`. Then 

```scala
-a 
a.unary_-
a.unary_-(implicitly[UnaryOp[DenseVector[Double], OpNeg, DenseVector[Double]]])
val op = implicitly[UnaryOp[DenseVector[Double], OpNeg, DenseVector[Double]]]
op(a)
```

will all produce the same result, which is the negation of `a`. 

# Unary Registries

TODO: operator registries/multimethod dispatch.

# Implementation Notes

UnaryOps are mostly generated automatically using the `breeze.linalg.codegen` package.

UnaryOp's first type argument is not contravariant because that plays poorly with implicit resolution. See [this discussion](https://groups.google.com/forum/#!topic/scala-language/ZE83TvSWpT4) if you're interested.
