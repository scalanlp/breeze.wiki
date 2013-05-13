Vectors and Matrices have a standard set of constructor-type methods. These methods are defined on all subtypes of their respective types. For example, all the methods defined below for Vector also work with [[DenseVector]] and [[SparseVector]].

### Vectors
| Invocation| Meaning |
|-----------|---------|
`Vector.zeros[Type](dim)` | Creates a Vector of zeros of dimension `dim`
`Vector(array: Array[Type])` | Creates a Vector with the given elements
`Vector(v1, v2, v3)` | Creates a Vector with the given elements
`Vector.fill(dim)(v)` | Creates a Vector with the given value. Like Array.fill
`Vector.tabulate(dim)(f)` | Like Array.tabulate. Each element is the result of f(i)
`Vector.rand(size)` | Creates a Vector with random numbers between 0 and 1.

### Matrices
| Invocation| Meaning |
|-----------|---------|
`Matrix.zeros[Type](rows, cols)` | Creates a Matrix of zeros of dimension `dim`
`Matrix.create(rows, cols, array)` | Creates a Matrix with the given elements
`Matrix((v1, v2, v3), (v4,v5,v6))` | Creates a Matrix with the given elements. Different tuples are different rows. You can use arrays instead of tuples, if you want.
`Matrix.fill(rows, cols)(v)` | Creates a Matrix with the given value. Like Array.fill
`Matrix.tabulate(rows, cols)(f)` | Like Array.tabulate. Each element is the result of f(r, c)
`Matrix.rand(rows, cols)` | Creates a Vector with random numbers between 0 and 1.


### Reading and writing Matrices

Currently, Breeze supports IO for Matrices in two ways: Java serialization and csv. The latter comes from two functions: `breeze.linalg.csvread` and `breeze.linalg.csvwrite`. `csvread` takes a File, and optionally parameters for how the CSV file is delimited (e.g. if it is actually a tsv file, you can set tabs as the field delimiter.) and returns a [[DenseMatrix]]. Similarly, `csvwrite` takes a File and a DenseMatrix, and writes the contents of a matrix to a file.