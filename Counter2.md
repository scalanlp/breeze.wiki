Counter2s are to [[Counters|Counter]] what [[Matrices|Vectors and Matrices]] are to [[Vectors|Vectors and Matrices]]. They have two keys types: one for rows, and one for columns. Counter2s are basically `HashMap[RowType,Counter[ColumnType,ValueType]]` with syntactic sugar to make them behave like matrices.

```scala
val m = Counter2((4,"b", -1), (5,"b", -2) ) // Counter2(5 -> Counter(b -> -2), 4 -> Counter(b -> -1))
m(5, ::) //  Counter(b -> -2)
m(::, "b") // Counter(5 -> -2, 4 -> -1)
```