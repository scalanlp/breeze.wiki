A CSCMatrix is a [Compressed Sparse Column](http://en.wikipedia.org/wiki/Sparse_matrix#Compressed_sparse_column_.28CSC_or_CCS.29) matrix. It is currently the only sparse matrix in Breeze, though others will be added eventually. CSCMatrices are in some sense the natural generalization of a SparseVector, being essentially a Matrix with SparseVectors as columns. It is best when every column is sparse, but most columns have some non-zero value.

**CSCMatrices are not fully supported yet. They are missing several basic operations. Help is appreciated in fleshing it out.**

A CSCMatrix has 3 arrays: a column pointers array called `colPtr`, a `rowIndices` array, and a `data` array. `colPtr` is of length `cols + 1` (the number of columns + 1). `colPtr(c)` is the index into `rowIndices` and `data` where the elements for the c'th column are stored, and `colPtr(c+1)` is the index beyond the last element. `colPtr.last` is always equal to `rowIndices.length`. `rowIndices` and `data` are parallel arrays, containing the row index and value for that entry in the matrix (surprising, I know). Row indices between `colPtr(c)` and `colPtr(c+1)` are always sorted.

The complexity profile for CSCMatrix is a lot like a SparseVector. It needs *O(cols + numNonZero)* storage, so it is not the ideal choice if the number of columns with no nonzero elements is large. (Consider using/implementing a CSRMatrix or some kind of unstructured sparse matrix like a HashMatrix if so.)

Access to an individual element is *O(log numNonZero)*, as is updating a value that is already stored in the matrix. Adding a new non-zero value to a CSCMatrix is O(numNonZero), and it should generally be avoided.

## Creating CSCMatrices

CSCMatrices support all the standard matrix construction methods, but in general creating a CSCMatrix should be done with a CSCMatrix.Builder, like the following:

```scala
val builder = new CSCMatrix.Builder[Double](rows=10, cols=10)
builder.add(3,4, 1.0)
// etc.
val myMatrix = builder.result()
```

CSCMatrix.Builder keeps its entries in an unsorted list, meaning that adding new values is amortized constant time.