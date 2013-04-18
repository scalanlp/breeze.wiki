This section describes how you can create new operators for Breeze Tensor types. 

# Example: Adding Xor to DenseVector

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


## Implicit Resolution Rules

For those who aren't fully versed in the arcane arts of implicit resolution, Scala checks a few places for implicits. First there's lexical scope, then there's the companion object of the type you're trying to find (e.g., here, BinaryOp), then there's the type arguments to BinaryOps, whose companion objects are searched. In addition, the companions of all of supertypes of these types are examined recursively, as well as the supertypes of all the companion objects. The prioritization order is roughly intuitive: subtype objects are searched before supertype objects. More complicated stuff happens, but it mostly doesn't come up.