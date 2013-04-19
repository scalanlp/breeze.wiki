The basic Matrix type in Breeze is the DenseMatrix, which is the Matrix equivalent of a [[DenseVector]]. It is a wrapper around an array of values. This array is column-major, like Matlab and most Fortran libraries, meaning that elements in the same column are laid out next too each other.

DenseMatrices have the following fields: the number of rows; the number of columns; the data array; an offset into the data array (useful for slices); an optional major stride, which dictates how far apart columns are; and a flag isTranspose, for if the matrix should be treated as being transposed or not.

DenseMatrices support the usual elementwise operations like addition and subtraction, as well as matrix multiply. This last operation is sent to native code via [jblas](http://mikiobraun.github.io/jblas/) when it is available. (See [[Breeze and Native Libraries]] for more information.) In addition, matrix solves are supported as well, and they are also sent to native code when possible.

There are a large number of [[Linear Algebra]] operations supported for DenseMatrices. These are also preferably solved using native code.


## Slices

XXX TODO
