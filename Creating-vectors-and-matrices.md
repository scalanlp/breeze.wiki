Vectors and Matrices have a standard set of constructor-type methods.

### Vectors
| Invocation| Meaning |
|-----------|---------|
`Vector.zeros[Type](dim)` | Creates a Vector of zeros of dimension `dim`
`Vector(array: Array[Type])` | Creates a Vector with the given elements
`Vector(v1, v2, v3)` | Creates a Vector with the given elements
`Vector.fill(dim)(v)` | Creates a Vector with the given value. Like Array.fill
`Vector.tabulate(dim)(f)` | Like Array.tabulate. Each element is the result of f(i)
`Vector.rand(size)` | Creates a Vector with random numbers between 0 and 1.