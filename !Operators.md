(A reference for many basic operations in Breeze is available here: [[Breeze Linear Algebra]].)

All math-y types (mostly [[Tensors|Tensor]] at this point) in Breeze derive from [[NumericOps]], which provide handy operator methods for basic operations. Operators in Breeze are supported by the *type class* pattern, which basically means that implicit parameters do all the heavy lifting. For example, here is the definition of the + operation in NumericOps:

```scala
trait NumericOps[+This] {
  final def + [TT>:This,B,That](b : B)(implicit op : BinaryOp[TT,B,OpAdd,That]) = {
    op(repr, b)
  }
}
```

BinaryOp is like a Function2 that also has a type parameter for the kind of operation it is supporting. The implementations of BinaryOps are usually found in a (super-trait of) the companion object for either the lefthand side or righthand side operand for an operator. For instance, the operator that adds two `DenseVector[Int]`s together is `BinaryOp[DenseVector[Int], DenseVector[Int], OpAdd, DenseVector[Int]]`, which is defined in the trait `DenseVectorOps_Int`. 

In general, you should just try operations, and see if it works. Breeze is still pretty early in development, so some things that seem like they should work don't yet. If that happens, file a bug! See the section [[Defining Your Own Operators]] for information about how to define operators yourself.

## UnaryOp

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

### Unary Registries

TODO: operator registries/multimethod dispatch.

### Implementation Notes

UnaryOps are mostly generated automatically using the `breeze.linalg.codegen` package.

UnaryOp's first type argument is not contravariant because that plays poorly with implicit resolution. See [this discussion](https://groups.google.com/forum/#!topic/scala-language/ZE83TvSWpT4) if you're interested.

## BinaryOp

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

### BinaryUpdateOp

There is also the mutating version, called BinaryUpdateOp. It's just like a BinaryOp except that it does not have a result type:

```scala
trait BinaryUpdateOp[A, B, +Op <: OpType]
```

### Binary Registries

TODO: operator registries/multimethod dispatch.

### Implementation Notes

BinaryOps are mostly generated automatically using the `breeze.linalg.codegen` package.

BinaryOp's first two type arguments are not contravariant because that plays poorly with implicit resolution. See [this discussion](https://groups.google.com/forum/#!topic/scala-language/ZE83TvSWpT4) if you're interested.

## Defining your own operator

This section describes how you can create new operators for Breeze Tensor types. 

### Example: Adding Xor to DenseVector

Suppose you wanted to add support for exclusive-or (xor) to `DenseVector[Int]`. Recall that operators are implemented with the type class pattern, meaning that there needs to be an implicit value of type `BinaryOp[DenseVector[Int], DenseVector[Int], OpXor, DenseVector[Int]]` that Scalac can find, where the DenseVectors are the lefthand side, righthand side, and result type of the operation, in that order. To define the implicit, you would make an `implicit val` like this:

```scala
implicit val opDVIntXorDvInt: BinaryOp[DenseVector[Int], DenseVector[Int], OpXor, DenseVector[Int]] = new BinaryOp[DenseVector[Int], DenseVector[Int], OpXor, DenseVector[Int]] {
   def apply(a: DenseVector[Int], b: DenseVector[Int]):DenseVector[Int] = {
      val result = DenseVector.zeros[Int](a)
      // you would want to use a while loop for speed until macros are better
      for(i <- 0 until a.length) {
        result(i) = a(i) ^ b(i)
      }
      result
   }
}
```

And you just have to put that somewhere Scala will find it. In your own code, that means you have to put it somewhere in lexical scope (i.e. you can say `opDVIntXorDvInt.toString` without getting a compile error). If  you want to contribute operator to Breeze (please do!), then you can put it in DenseVector's companion object, or--better from an organizational point of view--into a (possibly new) supertrait that `object DenseVector` inherits from. 

### Implicit Resolution Rules

For those who aren't fully versed in the arcane arts of implicit resolution, Scala checks a few places for implicits. First there's lexical scope, then there's the companion object of the type you're trying to find (e.g., here, BinaryOp), then there's the type arguments to BinaryOps, whose companion objects are searched. In addition, the companions of all of supertypes of these types are examined recursively, as well as the supertypes of all the companion objects. The prioritization order is roughly intuitive: subtype objects are searched before supertype objects. More complicated stuff happens, but it mostly doesn't come up.

## Writing Generic Functions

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