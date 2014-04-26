A UFunc is conceptually a Universal Function that can operate on scalars, Vectors, Matrices, Counters, you name it. They're much like [Numpy's Universal Functions](http://docs.scipy.org/doc/numpy/reference/ufuncs.html). Any function acting on a basic numeric type can be "vectorized" to a UFunc function, which can act elementwise on vectors and matrices.

The motivation for UFuncs is to support Breeze's extensibility. If you want to add a new vector type to Breeze, you can define a few methods and get access to nearly all of the UFuncs defined in Breeze. If, on the other hand, you are adding a new numeric type that supports operations like `log`, you can define UFunc implementations for those operations and then use UFuncs on collections of your data type.

## Using UFuncs

UFuncs conceptually can be used like an ordinary function, but they're designed to function on arbitrary data types, and to be extended to new datatypes.

For example:
```scala
import breeze.numerics._

scala> import breeze.numerics._
import breeze.numerics._

scala> log(1.0)
res0: Double = 0.0

scala> exp(1.0)
res1: Double = 2.7182818284590455

scala> import breeze.linalg._
import breeze.linalg._

scala> log(DenseVector(1.0))
res3: breeze.linalg.DenseVector[Double] = DenseVector(0.0)

scala> log(SparseVector(1.0))
res4: breeze.linalg.SparseVector[Double] = SparseVector((0,0.0))

scala> import breeze.math._

scala> log(Complex.one)
res5: breeze.math.Complex = 0.0 + 0.0i

scala> log(Complex(1.0, 1.0))
res6: breeze.math.Complex = 0.3465735902799727 + 0.7853981633974483i

scala> log(DenseVector(Complex(1.0, 1.0)))
res7: breeze.linalg.DenseVector[breeze.math.Complex] = DenseVector(0.3465735902799727 + 0.7853981633974483i)

scala> sum(DenseVector.tabulate(100)(i => i))
res8: Int = 4950

scala> val mat = DenseMatrix.ones[Double](5, 5)
mat: breeze.linalg.DenseMatrix[Double] =
1.0  1.0  1.0  1.0  1.0
1.0  1.0  1.0  1.0  1.0
1.0  1.0  1.0  1.0  1.0
1.0  1.0  1.0  1.0  1.0
1.0  1.0  1.0  1.0  1.0

scala> sum(mat)
res9: Double = 25.0

scala> sum(mat(::, * )) // sum of each column
res10: breeze.linalg.DenseMatrix[Double] = 5.0  5.0  5.0  5.0  5.0

scala> sum(mat(*, ::)) // sum of each row
res11: breeze.linalg.DenseVector[Double] = DenseVector(5.0, 5.0, 5.0, 5.0, 5.0)
```

Most of UFuncs are defined in `breeze.linalg` module as well as `breeze.numerics`.

## Kinds of UFuncs

There are (basically) three kinds of UFunc: Elementwise, Operator, and Reduction. They all are called "UFunc" but they do conceptually different things. We describe each in turn.

### Elementwise UFunc

The first kind of UFunc--elementwise UFuncs--is the most common. These are usually UFuncs that take one argument, and produce a result that is the result of applying the underlying function elementwise to all elements in the collection. For example:

```scala
import breeze.numerics._

log(1.0)

log(DenseVector(1.0, 2.0))

log(Array(1.0, 2.0))

log(DenseMatrix((1.0, 2.0))
```

Elementwise UFuncs usually inherit from `MappingUFunc`.

### Operator UFuncs

These are UFuncs that are usually not used directly. For example, `OpAdd` is an operator UFunc, but it's usually used as `a + b`, rather than `OpAdd(a, b)`. You're free to use it that way, if you really want to. In the next section, we list a bunch of them.

### Reduction UFuncs

These are UFuncs that conceptually "accumulate" collections into a smaller result. For instance, the `sum` UFunc predictably sums all elements together. Reduction UFuncs also work with [[broadcasting]]. Here are some example usages:

```scala
val dm = DenseMatrix((1.0,2.0,3.0),
                      (4.0,5.0,6.0))

val res = dm(::, *) + DenseVector(3.0, 4.0)
assert(res === DenseMatrix((4.0, 5.0, 6.0), (8.0, 9.0, 10.0)))

res(::, *) := DenseVector(3.0, 4.0)
assert(res === DenseMatrix((3.0, 3.0, 3.0), (4.0, 4.0, 4.0)))

val m = DenseMatrix((1.0, 3.0), (4.0, 4.0))
assert(mean(m(*, ::)) === DenseVector(2.0, 4.0))
assert(mean(m(::, *)) === DenseMatrix((2.5, 3.5)))
```

## Provided UFuncs
Currently supported UFuncs are listed below.

### Elementwise UFuncs
 All of these live in the breeze.numerics package object.
* Functions from scala.math:
  * `exp`: Returns e^x
  * `log`: Returns the natural logarithm of x.
  * `log1p`: Returns the natural logarithm of 1 + x. This is more accurate than log(1 + x) for x < 1.
  * `sqrt`: Square root.
  * `sin`: Trigonometric sine in radians.
  * `cos`: Trigonometric cosine in radians.
  * `tan`: Trigonometric tangent in radians.
  * `asin`: Trigonometric inverse sine from radians.
  * `acos`: Trigonometric inverse cosine from radians.
  * `atan`: Trigonometric inverse tangent from radians.
  * `sinh`
  * `cosh`
  * `tanh`
  * `asinh`
  * `acosh`
  * `atanh`
  * `toDegrees`: Converts radians to degrees.
  * `toRadians`: Converts degrees to radians.
  * `floor`: Rounds numbers to the next lowest integer.
  * `ceil`: Rounds numbers to the next highest integer.
  * `round`: Rounds numbers.
  * `rint`: Rounds numbers and returns a Double.
  * `signum`: Returns the sign of the value(s) as ±1, ±0, or NaN.
  * `abs`: Returns the absolute value of the argument(s).
  * `isOdd`
  * `isEven`
* Gamma function:
  * `lgamma`: The natural logarithm of [the Gamma function](http://en.wikipedia.org/wiki/Gamma_function), which is the natural generalization of factorial to all real numbers.
  * `lgamma(a: Double, x: Double)`: returns the log of the [Incomplete Gamma Function](http://en.wikipedia.org/wiki/Incomplete_gamma_function).
  * `digamma`: the first derivative of `lgamma`. `exp(digamma(x)) ≈ x - .5` for `x > 10`.
  * `trigamma`: the second derivative of `lgamma`
  * `gammp(a: Double, x: Double)`: returns the [lower regularized incomplete gamma function](http://en.wikipedia.org/wiki/Incomplete_gamma_function#Regularized_Gamma_functions_and_Poisson_random_variables]
* [Error function](http://en.wikipedia.org/wiki/Error_function) and variants, commonly used as the CDF of the [[Gaussian distribution|Gaussian]].
  * `erf`: [the error function](http://en.wikipedia.org/wiki/Error_function)
  * `erfi`: the imaginary error function with real arguments.`erfi(x) = -i erf(i * x)`
  * `erc`: 1-erf
  * `erfc`: 1-erf
* Bessel function:
  * `i0`: [the modified Bessel function of the first kind](http://en.wikipedia.org/wiki/Bessel_function#Modified_Bessel_functions_:_I.CE.B1.2C_K.CE.B1) with parameter α = 0. 
  * `i1`: [the modified Bessel function of the first kind](http://en.wikipedia.org/wiki/Bessel_function#Modified_Bessel_functions_:_I.CE.B1.2C_K.CE.B1) with parameter α = 1. 
* Special and utility functions:
  * `sigmoid`: the sigmoid function from logistic regression/neural nets. `1/(1+exp(-x))`
  * `I`: the indicator function (1.0 if true, 0.0 if false)
  * `logI`: the log of the indicator function `logI(true) == 0.0`, `logI(false) == -inf`
  * `lbeta`: The log of the [Beta function](https://en.wikipedia.org/wiki/Beta_function)

### Operator UFuncs

These are UFuncs that are usually called using infix or prefix syntax, which is listed with them.

#### Basic arithmetic

* `OpAdd`: `a + b`
* `OpSub`: `a - b`
* `OpMulScalar`: `a :* b`
* `OpMulMatrix`: `a * b`
* `OpDiv`: `a :/ b`
* `OpSolveMatrixBy`: `a \ b`
* `OpMod`: `a :% b`
* `OpPow`: `a :^ b`
* `OpMulInner`: `a dot b`
* `OpNeg`: `-a`

#### Equality and Comparison

* `OpEq`: `a :== b`
* `OpNe`: `a :!= b`
* `OpLT`: `a :< b`
* `OpLTE`: `a :<= b`
* `OpGT`: `a :> b`
* `OpGTE`: `a :>= b`

#### Boolean Operations

* `OpAnd`: `a :& b`
* `OpOr`: `a :| b`
* `OpXor`: `a :^^ b`
* `OpNot`: `!a`

## Reduction UFuncs

* `sum`
* `product`
* `mean`
* `variance`
* `stddev`
* `meanAndVariance`
* `softmax`
* `any`: returns true if any element is non-zero
* `all`: returns true if all elements are non-zero
* `min`
* `max`: fast implementation max. For performance critical loops where `arr.max` is too slow.
* `argmin`
* `argmax`
* `normalize`

### Linear Algebra UFuncs

Most linear algebra methods are also UFuncs, mostly so that we can provide different implementations for sparse vs. dense matrices.

* `eig`
* `svd`
* `det`
* `trace`
* `LU`
* `logdet`
* `inv`

## Implementing UFuncs

Let's start with the canonical way to make a UFunc. I'm going to use `log` as an example, for now.

```scala
object log extends UFunc
```

The basic idea behind a UFunc is that it's a marker for others to provide implementation via implicit parameters. Almost no functionality needs to be defined inside the object itself. UFuncs define several methods, most of which are named `apply` and those differ just in how many arguments they take. There's also `inPlace`, which I'll describe later. The simplest apply method takes 1 argument and an implicit implementation argument, and forwards the argument to the implicit.

```scala
trait UFunc {
  // ...
  def apply[Arg1, Result](arg1: Arg1)(implicit impl: Impl[Arg1, Result]):Result = impl(arg1)
  def apply[Arg1, Arg2, Result](arg1: Arg1, arg2: Arg2)(implicit impl: Impl2[Arg1, Arg2, Result]):Result = {
    impl(arg1, arg2)
  }
}
```

The Impl type looks a little scary, but it's actually not too bad. It's an alias for another trait, named `UFunc.UImpl`, defined inside the companion object to UFunc.

```scala
trait UFunc {
  type Impl[Arg1, Result] = UFunc.UImpl[this.type, Arg1, Result]
  // ...
}

object UFunc {
  trait UImpl[Tag, Arg1, Result] {
    def apply(arg1: Arg1):Result
  }
}
```

There are several different implementation traits, one for each arity (currently up to 3).  To define an implementation, you just need to put an implicit in scope. Anywhere that Scala will look for an implicit is fine (companion objects, etc.). One particularly convenient place to define it is inside the UFunc itself:

```scala
object log extends UFunc {
   implicit object implDouble extends Impl[Double, Double] {
     def apply(a: Double) = scala.math.log(a)
   }
}
```

Now, we can use it:

```scala
log(1.0) // == 0.0
```

One thing that's nice about this approach is that if we get a new type, we can just define a new Impl for it. For instance, in Complex's companion object, we define an implementation for the log of a Complex number.

```scala
object Complex {
   
    // ...
   
    implicit object implComplex extends log.Impl[Complex, Complex] {
     def apply(a: Complex) = // ...
   }
}
```

Now, `log(Complex(1.0, 1.0))` works as well.

Another thing that's nice is that we can implicit functions to automatically add operations for collections of things. There is a special class of UFuncs called "MappingUFuncs" that work elementwise over their input (e.g. sin, cos), rather than doing some kind of reduction or aggregation (e.g. sum, mean). `log` is a member of this class. MappingUFuncs automatically allow implementations for all Vector types, Arrays, Matrices, and Counters if the underlying value type has an implementation. Furthermore, all that's needed is a `CanMapValues` implicit to extend the UFunc to any new collection.

```scala
object log extends UFunc with MappingUFunc
```

### InPlace implementations

That's the basics. There's also `InPlaceImpl[Arg]` and `InPlaceImpl2[Arg1AndSink, Arg2]` for mutating operations. They work analogously.

TODO expand a little

### Operators and 2-Place Impls.

The next step is thinking more about Impl2's, which are especially important since they're the basis of the operator framework. All `BinaryOp`'s are now `UFunc.UImpl2`'s. So, for instance, to enable addition between two types `A` and `B`, you define an `OpAdd.Impl2`:
```scala
implicit object addAandB extends OpAdd.Impl2[A, B, Result] {
   def apply(a: A, b: B) = ???
}
```

Now, if `A` extends `NumericOps[A]`---or if `A` has a conversion to `NumericOps[A]`---then if we say `A + B`, this implicit will be used to do the addition. To do mutating operators, you create a `OpAdd.InPlaceImpl2[A, B]` implicit instead.

### Using UFuncs in generic functions

Finally, there's how to use UFunc Impls to create generic operations. This is the whole reason for why UFuncs work the way they do. Basically, we want to be able to generically define methods in terms of their pieces. So, for instance, it would be nice to be able to be able to define a method like `normalize` in terms of `norm` (and also division). UFuncs let us do this:

```scala
object normalize extends UFunc {
  implicit def fromNormAndDivide[Arg](implicit normImpl: norm.Impl[Arg, Double], divImpl: OpDiv.Impl[Arg, Double, Arg]):Impl[Arg, Arg] = new Impl[Arg, Arg] {
    def apply(a: Arg) = {
       val normalizer = norm(a)
       divImpl(a, normalizer) // we could instead require that Arg extend NumericOps and use /, but eh.
    }
}
```

With those few lines of code, we can now provide implementations of `normalize` for everything that can provide us with `norm` and division by Doubles. Pretty slick, eh?

### Creating Reduction-type UFuncs

Creating "reducing" UFuncs like "sum" or "mean" is a little trickier than creating `MappingUFunc`s. In particular, you should write an implementation that uses `CanTraverseValues`, which is a trait for collections that can be traversed or iterated over. It's basically like a marker that supports foreach, but it has extra methods that allow some implementations to be faster than they would be otherwise.

```scala
trait CanTraverseValues[From, A] {
  /**Traverses all values from the given collection. */
  def traverse(from: From, fn: ValuesVisitor[A]): Unit
  def isTraversableAgain(from: From):Boolean
}
```

The `traverse` method takes a `CanTraverseValues.ValuesVisitor[A]`, which is like a `Function1[A, Unit]`, but has a few extra (optional) methods:

```scala
  trait ValuesVisitor[@specialized A] {
    def visit(a: A)
    def visitArray(arr: Array[A]):Unit = visitArray(arr, 0, arr.length, 1)

    def visitArray(arr: Array[A], offset: Int, length: Int, stride: Int):Unit = {
      var i = 0
      while(i < length) {
        visit(arr(i * stride + offset))
        i += 1
      }
    }
    
    // visit numZero values that all have value zeroValue
    def zeros(numZero: Int, zeroValue: A)
  }
```

All you have to define is `visit` and `zero`. However, if you want your UFunc to be as fast as possible, you can override `visitArray`. 

OK, let's say we're implementing `sum`. That might look like this:

```scala
object sum extends UFunc {
  implicit def sumFromTraverseDoubles[T](implicit traverse: CanTraverseValues[T, Double]): Impl[T, Double] = {
    new Impl[T, Double] {
      def apply(t: T): Double = {
        var sum = 0.0
        traverse.traverse(t, new ValuesVisitor[Double] {
          def visit(a: Double) = {sum += a}
          def zeros(count: Int, zeroValue: A) {}
        })

        sum
      }
    }
  }
}
```

(The actual `sum` uses the [[expand]] macro to define sum for all primitives, and it overrides visitArray for efficiency.)

### Enabling UFuncs for your collection type

If you want a new collection type to work with UFuncs, you need to provide a few implicits:

* `CanMapValues[From, FromElement, ToElement, To]` (for mapping UFuncs)
* `CanZipMapValues[From, FromType, ToType, ToType]` (for supporting binary UFuncs)
* `CanTransformValues[From, FromElement, FromElement]` (for inPlace, if your collection is mutable)
* `CanTraverseValues[From, FromElement]` (for `sum` and its kin.)

Matrix-y collections will also want to implement:
* `CanCollapseAxis[From, Axis._0.type, ColumnType]`
* `CanCollapseAxis[From, Axis._1.type, RowType]`

These provide broadcasting and all their related goodness. 

### Super-Advanced: Abstracting over UFuncs

TODO