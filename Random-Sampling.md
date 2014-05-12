# Random Constructors
(also see [Constructing DenseVector, DenseMatrix and DenseTensors](https://github.com/scalanlp/breeze/wiki/Constructing-DenseVector,-DenseMatrix-and-DenseTensors) )

`````Scala
scala> import breeze.linalg._
import breeze.linalg._

scala> val rand1 = randomDouble()  //Create a random double
rand1: Double = 0.742238245217147
`````

_tbd_


# Random Sampling
`````Scala
scala> import breeze.linalg._
import breeze.linalg._

scala> val dv = randomDouble(10)  //Create a random double
dv: DenseVector[Double] = ...
`````
## Shuffle `DenseVector`s and `DenseMatrix`s
`````Scala
...

scala> shuffle(dv)

`````
