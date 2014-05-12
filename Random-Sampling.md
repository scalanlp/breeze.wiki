# Random Constructors
(also see [Constructing DenseVector, DenseMatrix and DenseTensors](https://github.com/scalanlp/breeze/wiki/Constructing-DenseVector,-DenseMatrix-and-DenseTensors) )

`````Scala
scala> import breeze.linalg._
import breeze.linalg._
`````

### Equal sampling with `Double`

`````Scala
scala> val randD1 = randomDouble()  //Create a random double in [0, 1]                                  
randD1: Double = 0.7169439754296907                                                                     
                                                                                                        
scala> val randD2 = randomDouble(2) //Create a 2-element DenseVector[Double]                                                                    
randD2: breeze.linalg.DenseVector[Double] = DenseVector(0.578770116552066, 0.18826298601694647)         
                                                                                                        
scala> val randD3 = randomDouble((2, 3))  //Create a 2-row, 3-column DenseMatrix[Double]                
randD3: breeze.linalg.DenseMatrix[Double] =                                                             
0.9604383953338234  0.10896024063484644  0.8377755306398451                                             
0.3400019985637104  0.4793719981962892   0.984459976902706                                              
                                                                                                        
scala> val randD4 = randomDouble(2, (1.5, 2d)) //Sample between [1.5, 2]                                                          
randD4: breeze.linalg.DenseVector[Double] = DenseVector(1.680867724040238, 1.5034845663626584)          
                                                                                                        
scala> val randD5 = randomDouble((2, 3), (1.5, 2d))  //Sample between [1.5, 2]                          
randD5: breeze.linalg.DenseMatrix[Double] =                                                             
1.5891261204880047  1.5641573972925709  1.51834049675914                                                
1.6308883518224908  1.5243329687523066  1.5841177207103936                                              
`````

### Equal sampling with `Int`

`````Scala
scala> val randI1 = randomInt()  //Sample between [0, 1]
randI1: Int = 0

scala> val randI2 = randomInt(4)  //Create a 4-element DenseVector[Int]
randI2c: breeze.linalg.DenseVector[Int] = DenseVector(0, 1, 0, 1)

scala> val randI4 = randomInt(3, (10, 11))  //Sample between [10, 11]
randI4: breeze.linalg.DenseVector[Int] = DenseVector(11, 11, 10)
`````

### Gaussian sampling (mean 0, variance 1)
`````Scala
scala> val randn2 = randn((1,3))  //Gaussian sampling
randn2: breeze.linalg.DenseMatrix[Double] = 1.461304256520146  -0.04587845812129859  0.5474904109984939
`````


# Random Sampling

## Shuffle `DenseVector`s and `DenseMatrix`s
`````Scala
scala> import breeze.linalg._
import breeze.linalg._

scala> val dv = randomInt(5, (1,9))
dv: breeze.linalg.DenseVector[Int] = DenseVector(7, 8, 1, 3, 4)

scala> shuffle(dv)
res0: breeze.linalg.DenseVector[Int] = DenseVector(1, 3, 8, 4, 7)

scala> shuffle(dv)
res1: breeze.linalg.DenseVector[Int] = DenseVector(8, 1, 7, 4, 3)

scala> val dm = randomInt( (3, 3), (1, 9) )
dm: breeze.linalg.DenseMatrix[Int] =
2  7  5
8  2  3
6  1  9

scala> shuffle(dm)
res2: breeze.linalg.DenseMatrix[Int] =
2  2  3
5  7  6
8  1  9

scala> shuffle(dm)
res3: breeze.linalg.DenseMatrix[Int] =
5  9  2
3  6  8
1  7  2
`````