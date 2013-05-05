A BinaryOp is an [[operator|operators]] that is used as an implicit for performing an operation on two objects, such as two [[Tensors|Tensor]] or a Tensor and a scalar. Its type signature is:

```scala
trait BinaryOp[A, B, +Op <: OpType, +R]
```

A BinaryOp has a method `apply(A,B):R` that performs the operation on the two inputs. The `OpType` is just a marker trait for the kind of operation. See [[Operators]] for more information on OpTypes.

As an example, suppose you have two [[DenseVectors|DenseVector]][Double] `a` and `b`. Then 

```scala
a + b 
a.+(b)
a.+(b)(implicitly[BinaryOp[DenseVector[Double], DenseVector[Double], OpAdd, DenseVector[Double]]])
val op = implicitly[BinaryOp[DenseVector[Double], DenseVector[Double], OpAdd, DenseVector[Double]]]
op(a, b)
```

will all produce the same result, which is the sum of A and B. The reason for these implicits is to allow for adaptive implementations that are tuned to the particular types. For instance, if you wanted to add a new type MyVector that could be used with DenseVectors, you would just have to define implicits like `BinaryOp[DenseVector[Double], MyVector, OpAdd, ResultType]`, and then `a + myVector` would work as expected. See [[Defining Your Own Operators]] for more information.

# BinaryUpdateOp

There is also the mutating version, called BinaryUpdateOp. It's just like a BinaryOp except that it does not have a result type:

```scala
trait BinaryUpdateOp[A, B, +Op <: OpType]
```

# Binary Registries

TODO: operator registries/multimethod dispatch.

# Implementation Notes

BinaryOps are mostly generated automatically using the `breeze.linalg.codegen` package.

BinaryOp's first two type arguments are not contravariant because that plays poorly with implicit resolution. See [this discussion](https://groups.google.com/forum/#!topic/scala-language/ZE83TvSWpT4) if you're interested.

