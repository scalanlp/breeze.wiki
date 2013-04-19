SparseVector is a sparse vector backed by binary search. Indices and values are kept in two parallel arrays (index and data, respectively), with the indices sorted. Operations are:

* access to an element: `O(log numNonZero)`, with optimizations for in-order traversal. 
* updating a value for a index already stored in the Vector: `O(log numNonZero)`
* inserting a value at a new index (via update): *O(numNonZero)*
  * Note that appending to the end is amortized O(log numNonZero).

SparseVectors support efficient operations with DenseVectors and themselves. These include sum, elementwise product, dot product, etc. Elementwise dividing by a SparseVector is slow, but elementwise divide is kind of a weird operation for a SparseVector...


# Efficiency

## VectorBuilder: Efficiently Building SparseVectors

You should not be adding lots of values to a SparseVector if you want good speed. SparseVectors have to maintain the invariant that the index array is always sorted, which makes insertions expensive. Often one wants to create a SparseVector with a bunch of values, sort them, and then turn them into a SparseVector.

The class that supports this is [[VectorBuilder]], which is kind of like an unsorted SparseVector, where indices may be redundant. VectorBuilders have a method `append(index, value)` that appends a pair to the end of its array, giving constant time updating. When you're done with the builder, you can call `toSparseVector`, which sorts the values, collapses duplicate indices via summing, and then gives the result.

## Efficiently Iterating over a SparseVector

SparseVectors support the standard suite of iterators defined on [[Tensors|Tensor]], as well as a set of "active iterators" that only iterate over the keys in the SparseVector that have storage associated with them. This does not mean all non-zero values are skipped, but only zero values will be skipped.

However, these iterators have a boxing penalty associated with them, and until we have macro-supported iteration, the following pattern can be used when you need to efficiently iterate over active indices:

```scala
var offset = 0
while(offset < vec.activeSize) {
  val index = vec.indexAt(offset)
  val value = vec.valueAt(offset)
  // use index and value
  offset += 1
}
```
