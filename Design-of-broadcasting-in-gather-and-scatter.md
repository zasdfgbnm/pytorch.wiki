The broadcasting of `gather` works according to steps described below:
Let's say we are doing a `t.gather(dim, index)`, the following will happen:
1. Prepend 1s to the shape of either `t` or `index`, whichever have a smaller `.dim()`, to make it the same dimensions.
2. For all dimensions except the one specified by `dim`, expand according to the standard rule of broadcasting.
3. The dimension specified by `dim` of `t` and `index` are kept unchanged.

The broadcasting of `scatter` works a bit more complicated than `gather`, as described below:
Let's say we are doing a `t.scatter_(dim, index, src)`, the following will happen:
1. Prepend 1s to the shape of `index` and/or `src` whichever have a smaller `.dim()` than `t`, to make them same dimensions. There is one exception here: if `t` is a Scalar, it's shape will be kept unchanged, but behave as if it was a tensor of shape `[1]`. 
2. For all dimensions except the one specified by `dim`, expand according to the standard rule of broadcasting. The shape of `t` is not allowed to expand, which means, if the standard broadcasting rule require `t` to be expanded, the operator will raise a runtime error.
3. The dimension specified by `dim` .