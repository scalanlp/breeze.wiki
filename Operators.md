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

## Subsections
  * [[BinaryOp]]
  * [[UnaryOp]]

Next: [[BinaryOp]]