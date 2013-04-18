DenseVectors are your standard run-of-the-mill vector. They're backed by an Array field called ``data``, an ``offset`` into the data array, a logical ``length`` field, and a ``stride`` field that is the width between components of the vector. If it helps ``vec(i) == vec(i * stride + offset)``. 

DenseVectors are meant to be fast: their operators are either code-generated or defer to BLAS, they are @specialized for basic types.

DenseVectors pair naturally with the [[DenseMatrix]] class.