A UFunc is a Universal Function that can operate on scalars, Vectors, Matrices, Counters, you name it. They're much like [Numpy's Universal Functions](http://docs.scipy.org/doc/numpy/reference/ufuncs.html), though currently we only support unary functions. (Though see [[URFunc]] for some binary-type operations.) 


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
  * lgamma: (the log gamma function)[http://en.wikipedia.org/wiki/Gamma_function]
  * digamma: the first derivative of lgamma. Basically x-.5 for x > 10.
  * trigamma: the second derivative of lgamma
  * erf: (the error function)[http://en.wikipedia.org/wiki/Error_function]
  * erc: 1-erf
  * sigmoid: the sigmoid function from logistic regression/neural nets.
  * I, the indicator function (1.0 if true, 0.0 if false)
  * logI, the log of the indicator function