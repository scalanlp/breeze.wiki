# This is out of date! UFuncs have changed substantially.

A UFunc is a Universal Function that can operate on scalars, Vectors, Matrices, Counters, you name it. They're much like [Numpy's Universal Functions](http://docs.scipy.org/doc/numpy/reference/ufuncs.html), though currently we only support unary functions. (Though see [[URFunc]] for some binary-type operations.) 
Any function acting on a basic numeric type can be "vectorized", to a UFunc function, which can act elementwise on vectors and matrices:
```scala
// Converting an existing function to a UFunc
val sin_ufunc = breeze.generic.UFunc(math.sin _)
// It is easy to create UFuncs inline
val addone = breeze.generic.UFunc{(x : Double) => x + 1.0}
// Example usage
val slightlylarger = addone(DenseVector(1.0,2.0,3.0))
```

UFuncs can also be used in-place on Vectors and Matrices:
```scala
val v = DenseVector(1.0,2.0,3.0)
exp.inPlace(v)
println(v) // == DenseVector(2.7182818284590455, 7.38905609893065, 20.085536923187668)
```


## Provided UFuncs

Currently supported UFuncs are listed below. All of these live in the breeze.numerics package object.
* Functions from scala.math:
  * exp
  * log
  * log1p
  * sqrt
  * sin
  * cos
  * tan
  * asin
  * acos
  * atan
  * toDegrees
  * toRadians
  * floor
  * ceil
  * round
  * rint
  * signum
  * abs
* Special functions:
  * lgamma: [the log gamma function](http://en.wikipedia.org/wiki/Gamma_function)
  * digamma: the first derivative of lgamma. Basically x-.5 for x > 10.
  * trigamma: the second derivative of lgamma
  * erf: [the error function](http://en.wikipedia.org/wiki/Error_function)
  * erc: 1-erf
  * sigmoid: the sigmoid function from logistic regression/neural nets.
  * I, the indicator function (1.0 if true, 0.0 if false)
  * logI, the log of the indicator function