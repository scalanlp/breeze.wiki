Breeze has a fairly large hierarchy of vector and matrix types. At the base of the hierarchy is `breeze.linalg.Tensor[K, V]`, which is more or less like a `scala.collection.mutable.Map[K, V]` that is geared towards working with numeric value types. The key type `K` is the index type. For instance, Vectors have a key type of `Int`, while Matrices have a key type of `(Int, Int)`. (Matrices also have a more efficient access `apply(r: Int, c: Int)`.)

# Kinds of Tensors

The built-in `Tensor` hierarchy looks something like this:
* Int-keyed `Tensor`s:
  * `Vector`
     * [[DenseVector]]: a "normal" array-backed Vector. 
     * [[SparseVector]]: a sparse vector backed by binary search. *O(log numNonZero)* access to elements with optimizations for in-order traversal. Increasing the number of nonzero elements in the SparseVector (say, via `update`) is expensive, as *O(numNonZero)*.
     * [[HashVector]]: a sparse vector backed by a quadratic-probing open address hash array. *O(1)* access, but typically less memory efficient than `SparseVector`. No in-order traversal.
  * Matrix
     * [[DenseMatrix]]: a "normal" array-backed `Matrix`. Column-major unless isTranspose is true, in which case it is row-major. (This is consistent with standard BLAS/LAPACK assumptions.)
     * [[CSCMatrix]]: a still-under-development Compressed Sparse Columns Matrix. Each column of the matrix is analogous to a SparseVector: access to an element is *O(log numNonZeroInColumn)*. 
* Arbitrarily keyed `Tensor`s:
   * [[Counter]]: basically a wrapped `Map[K, V]` with nice defaults and operators.
   * [[Counter2]]: the "matrix" version of a `Counter`.

# Tensor Methods

Tensors have a lot of methods defined on them, mostly from their parent traits [[NumericOps]] and [[QuasiTensor]]. The former defines [[operators]] that you use for adding, multiplication, etc. The latter defines operations relevant to selecting elements from the tensor.

Tensors are a lot like a scala `Map[K, V]` that support numeric operations. One important way they differ is that there is no automatic `foreach` or `map` method. Instead, you must explicitly ask for `tensor.keys`, `tensor.values`, or `tensor.pairs` to iterate through the keys, values, and pairs respectively.

Below is an overview of the methods and what they mean. Here, `t` and `t2' are Tensors, `k` is a key type, `v` is a scalar value type, and `u` is either a Tensor or a scalar value type.

## Accessing and Iterating

|Method| Meaning |
|:----:|:--------|
| `t(k)` | returns the value associated with `k` |
| `t(k) = v` | sets the index `k`'s value to `v`.
| `t.size` | returns the logical size of the tensor.
| `t.activeSize` | returns the number of elements that have storage allocated in this tensor.
| `t.keys` | returns a [[TensorKeys]] object for this tensor.
| `t.values` | returns a [[TensorValues]] object for this tensor.
| `t.pairs` | returns a [[TensorPairs]] object for this tensor.
| `t.active.keys` | returns a [[TensorKeys]] object for this tensor, selecting only elements with storage in this tensor.
| `t.active.values` | returns a [[TensorValues]] object for this tensor, selecting only elements with storage in this tensor.
| `t.active.pairs` | returns a [[TensorPairs]] object for this tensor, selecting only elements with storage in this tensor.
| `t.iterator` | iterates through all pairs `(k, v)`. |
| `t.pairs` | returns a [[TensorPairs]] object offering methods like foreach and map
| `t.keysIterator` | iterates through all keys `k`. |
| `t.valuesIterator` | iterates through all values `v`. |
| `t.activeIterator` | iterates through all pairs `(k, v)` that are stored in this tensor. Others are presumed to be zero.
| `t.activeKeysIterator` | iterates through all keys `k` with values that are stored in this tensor. Others are presumed to be zero.
| `t.activeValuesIterator` | iterates through all values `v` that are stored in this tensor. Others are presumed to be zero.
| `t.keySet` | returns the set of keys in this tensor |

## Higher-Order Methods (like `foreach` and `map`)

|Method| Meaning |
|:----:|:--------|
`t.foreachPair(f)` | foreach applied to all pairs.
`t.pairs.foreach(f)` | same as the above.
`t.foreachKey(f)` | foreach applied to all keys.
`t.keys.foreach(f)` | same as the above.
`t.foreachValue(f)` | foreach applied to all values.
`t.values.foreach(f)` | same as the above.
`t.mapPairs(f)` | map applied to all pairs.
`t.pairs.map(f)` | same as the above.
`t.mapKeys(f)` | map applied to all keys.
`t.keys.map(f)` | same as the above.
`t.mapValues(f)` | map applied to all values.
`t.values.foreach(f)` | same as the above.
`t.findAll(f)` | returns all indices `k` whose value satisfies a predicate.

## Reductions

|Method| Meaning |
|:----:|:--------|
| `t.sum` | returns the sum of all values in this tensor 
| `t.max` | returns the highest value in this tensor |
| `t.min` | returns the lowest value in this tensor |
| `t.argmax` | returns the key with the highest value
| `t.argmin` | returns the key with the lowest value
| `t.argsort` | returns an IndexedSeq[K] sorted by value
| `t.argtopk` | returns the top k indices with maximum value
| `t.all` | returns true if no values are non-zero
| `t.any` | returns true if any value is non-zero
| `t.ureduce(...)` | Not directly used usually. Used by [[URFuncs]].

## Operators

Most of the operators have names you would expect. The biggest thing is that `:` at the start of an operator means
that the operation is elementwise. For example, `:*` is elementwise multiplication, like Matlab's `.*`. Not all operators are defined for all Tensors, or for all value types. (Some reasonable things are missing. We are adding them as necessary.) Undefined operators is a compile time, not runtime, error.

|Method| Meaning |
|:----:|:--------|
`t + u` or `t :+ u` | element-wise addition
`t - u` or `t :- u` | element-wise subtraction
`t :* u` | element-wise multiplication
`t * u` | shaped (matrix) multiplication
`t dot u` | dot (inner) product
`t / u` | element-wise division (may be repurposed)
`t :/ u` | element-wise division
`t :^ u` | element-wise power
`t \ u` | matrix solve (right division) 
`t :== u`| element-wise equals
`t :!= u` | element-wise not-equals
`t :<= u` | element-wise less than or equals
`t :>= u` | element-wise greater than or equals
`t :< u` | element-wise less than
`t :> u` | element-wise greater than 
`t % u` | element-wise modulus
`t && u` or `t :&& u`| element-wise logical and
`t ^^ u` or `t :^^ u`| element-wise logical xor
`t.t` | transpose
`-t` | negation
`!t` | element-wise not

Many operators also have a `op?` variant with a `?` on the end. These are mostly for debugging: they give the implicit operator that would be used to perform `op`.

# Terminology

XXX where should I put this?

Some terminology you might see frequently in Breeze:
* **active** means that the method only operates on key/value pairs (or just keys or just values) that have storage associated with them. For instance, for a SparseVector, active means only those elements that are actually stored in the array (typically with non-zero value). For DenseVectors, active will look at all elements.
* A **slice** is a view of an underlying tensor. Slices can reuse storage.
* A **UFunc** is a universal function, much like numpy's. The basic idea is that it's a function that can be applied to all values of any type that exposes its values via an implicit. See [[UFunc]] for more information.
* A **URFunc** is a universal reduction function. The basic idea is that it's a function that can be used to "reduce" all values into a single result value. See [[URFunc]] for more information.