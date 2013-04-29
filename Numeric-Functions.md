The `breeze.numerics` package object contains a number of routines for calculating functions that are commonly needed in scientific computing. Many of these functions are [[UFuncs|UFunc]] and [[URFuncs|URFunc]], which means they work with scalars, arrays, or nearly any kind of [[Tensor]].

# Constants

The `breeze.numerics` package object defines a few constants for convenience:
* `Inf` and `inf`: Infinity as a `Double`.
* `NaN` and `nan`: NaN as a Double.

# Function Reference

This section provides an overview of the functions in the numerics package.

## Standard Functions

Breeze redefines several functions from `scala.math` as [[UFuncs|UFunc]]. These all are functionally equivalent to the functions in [`scala.math`](http://www.scala-lang.org/api/current/index.html#scala.math.package) and [`java.lang.Math`](http://docs.oracle.com/javase/6/docs/api/java/lang/Math.html#exp(double))

  * `exp`: Returns e^x
  * `log`: Returns the natural logarithm of x.
  * `log1p`: Returns the natural logarithm of 1 + x. This is more accurate than log(1 + x) for x < 1.
  * `sqrt`: Square root.
  * `sin`: Trigonometric sine in radians.
  * `cos`: Trigonometric cosine in radians.
  * `tan`: Trigonometric tangent in radians.
  * `asin`: Trigonometric inverse sine from radians.
  * `acos`:  Trigonometric inverse cosine from radians.
  * `atan`:   Trigonometric inverse tangent from radians.
  * `toDegrees`: Converts radians to degrees.
  * `toRadians`: Converts degrees to radians.
  * `floor`: Rounds numbers to the next lowest integer.
  * `ceil`: Rounds numbers to the next highest integer.
  * `round`: Rounds numbers.
  * `rint`: Rounds numbers and returns a Double.
  * `signum`: Returns the sign of the value(s) as ±1, ±0, or NaN.
  * `abs`: Returns the absolute value of the argument(s).

## Gamma Functions

Gamma functions are functions related to the [Gamma function](http://en.wikipedia.org/wiki/Gamma_function), which is the natural generalization of factorial to all real numbers.

* `lgamma`: The natural logarithm of the Gamma function.
* `lgamma(a: Double, x: Double)`: returns the log of the [Incomplete Gamma Function](http://en.wikipedia.org/wiki/Incomplete_gamma_function).
* `gammp(a: Double, x: Double)`: returns the [lower regularized incomplete gamma function](http://en.wikipedia.org/wiki/Incomplete_gamma_function#Regularized_Gamma_functions_and_Poisson_random_variables]
* `digamma`: the first derivative of `lgamma`. `exp(digamma(x)) ≈ x - .5` for `x > 10`.
* `trigamma`: the second derivative of `lgamma`.
* `lbeta`: The log of the [Beta function](https://en.wikipedia.org/wiki/Beta_function)

## Utility Functions

TODO

## Bessel Functions

TODO

## Error Functions

TODO



## More Information 
* [API Documentation](http://www.scalanlp.org/api/#breeze.numerics.package)