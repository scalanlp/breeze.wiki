Breeze wouldn't be a very good linear algebra library if it didn't support the usual matrix decompositions and all that. So, Breeze has a fairly full suite of operations for dense linear algebra, largely supported by [jblas](http://mikiobraun.github.io/jblas/) and by netlib-java. Most of these operations follow matlab's naming conventions, though the API makes departures when necessary for Scala's type system.

## Supported Linear Algebra Operations

### Determinant

`det(m)` gives the determinant of a DenseMatrix.

### Inverse

For a square nonsingular DenseMatrix `m`, `inv(m)` gives the matrix inverse.

### Pseudoinverse

`pinv(m)` gives the Moore-Penrose pseudoinverse, which is like the inverse, but generalized for all matrices.

### Eigenvalues

Breeze has two eigenvalue functions, one called `eig` and the other called `eigsym`. `eigsym` only works for symmetric matrices, while `eig` works on all square dense matrices.

`eig` returns a triple: a vector of the real components of the eigenvalues, the imaginary components, and a matrix of the eigenvectors.

### Singular Value Decomposition

The singular value decomposition is given by `val (u, s, v) = svd(a)`, with the usual interpretations for the return values.