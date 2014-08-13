Breeze has a fairly elaborate algebraic hierarchy. It is not as complete as Spire's in many ways, but it handles many purposes quite well.


## Scalar Types


### Semiring
The root of the algebraic hierarchy for scalar types is currently the Semiring, which has the following definition:

```scala
trait Semiring[V] {
  def zero : V
  def one : V

  def +(a : V, b : V) : V
  def *(a : V, b : V) : V

  def ==(a : V, b : V) : Boolean
  def !=(a : V, b : V) : Boolean
  def close(a: V, b: V, tolerance: Double=1E-4):Boolean = a == b
}
```

Semirings provide addition and multiplication along with their identities. Addition is associative and commutative, and multiplication is associative and distributes over addition. (Spire calls semirings "Rigs", which is a nonstandard name.) See the [Wikipedia entry](http://en.wikipedia.org/wiki/Semiring) for more information. 

### Ring

A [Ring](http://en.wikipedia.org/wiki/Ring_\(mathematics\)) adds negative values: every `v` has an additive inverse `-v` such that `v + -v = zero`.

### Field

A [Field](http://en.wikipedia.org/wiki/Field_\(mathematics\)) adds division: every `v` now also has a multiplicative inverse `one / v` such that `v * one / v == one`. In addition, multiplication must be commutative. The Real numbers and Complex numbers both have fields. We abuse terminology and make Ints and other integer types into Fields, even though they're not actually fields. (They have division, and we didn't feel like making another type.)

## Vector Types

### Module (Advanced)

### VectorSpace

### Module

### AdditiveTensorAbelianGroup (Advanced)

### InnerProductSpace

XXX

Like VectorSpace, the vectors in an InnerProductSpace are not required to have finite dimension, or even to have an "index set" at all. See CoordinateField instead.

### NormedVectorSpace

### LPSpace (Advanced)

### VectorRing (Advanced)

### VectorField (Advanced)

### CoordinateField

### FiniteCoordinateField

### EnumeratedCoordinateField (Advanced)

### OptimizationSpace