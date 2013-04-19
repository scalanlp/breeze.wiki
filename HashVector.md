A HashVector is a sparse [[Vector]] that uses an [open address hash table](http://en.wikipedia.org/wiki/Open_addressing) to store non-zero values. Like a [[SparseVector]], indices and values are kept in two parallel arrays. Unlike a SparseVector, these arrays are unsorted. Moreover, there can be unused slots in the arrays.

Accessing and updating a single value to a HashVector take amortized constant time. 

# Efficiency

## Efficiently Iterating over a HashVector

HashVectors support the standard suite of iterators defined on [[Tensors|Tensor]], as well as a set of "active iterators" that only iterate over the keys in the SparseVector that have storage associated with them. This does not mean all non-zero values are skipped, but only zero values will be skipped.

However, these iterators have a boxing penalty associated with them, and until we have macro-supported iteration, the following pattern can be used when you need to efficiently iterate over active indices:

```scala
var offset = 0
while(offset < vec.activeSize) {
  if(vec.isUsed(offset)) {
    val index = vec.indexAt(offset)
    val value = vec.valueAt(offset)
    // use index and value
    offset += 1
  }
}
```

The only difference from the pattern in SparseVector is the isUsed method, which checks that the slot is active. SparseVectors also have an isUsed method, which can be used for convenience.