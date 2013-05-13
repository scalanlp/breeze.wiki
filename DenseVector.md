[`breeze.linalg.DenseVector`](http://scalanlp.org/api/#breeze.linalg.DenseVector) is the simplest Tensor type in Breeze; it's basically a glorified wrapper around an Array that supports numeric operations via the [[NumericOps]] interface. (See the [[Operators]] section for more information.)

DenseVectors are your standard run-of-the-mill vector. They're backed by an Array field called ``data``, an ``offset`` into the data array, a logical ``length`` field, and a ``stride`` field that is the width between components of the vector. Indexing into a DenseVector is defined as follows: ``vec(i) == vec.data(i * stride + offset)``. 

DenseVectors are meant to be fast: their operators are either code-generated or defer to BLAS, and they are @specialized for basic types.

DenseVectors pair naturally with the [[DenseMatrix]] class.