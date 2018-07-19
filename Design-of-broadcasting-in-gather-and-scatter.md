The broadcasting of `gather` works according to steps described below:
Let's say we are doing a `t.gather(dim, index)`, the following will happen:
1. Prepend 1s to the shape of either `t` or `index`, whichever have a smaller `.dim()`, to make it the same dimensions.
2. For all dimensions except the one specified by `dim`, expand according to the standard rule of broadcasting.
3. The dimension specified by `dim` of `t` and `index` are kept unchanged.

The broadcasting of `scatter` works a bit more complicated than `gather`, as described below:
Let's say we are doing a `t.scatter_(dim, index, src)`, the following will happen:
1. Prepend 1s to the shape of `index` and/or `src` whichever have a smaller `.dim()` than `t`, to make them same dimensions.
2. For all dimensions except the one specified by `dim`, expand `t`, `index`, and `src` according to the standard rule of broadcasting. The shape of `t` is not allowed to change, which means, if the standard broadcasting rule require `t` to be expanded, the operator will raise a runtime error.
3. For the dimension specified by `dim`, expand `index` and `src` according to the standard rule of broadcasting.