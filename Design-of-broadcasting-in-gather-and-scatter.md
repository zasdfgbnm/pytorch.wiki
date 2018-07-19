The broadcasting of gather works according to steps described below
Let's say we are doing a `t.gather(dim, index)`, the following will happen:
1. Prepend 1s to the shape of either `t` or `index`, whichever have a smaller `.dim()`, to make it the same dimensions.
2. For all dimensions except the one specified by `dim`, expand according to the standard rule of broadcasting.
3. The dimension specified by `dim` of `t` and `index` are kept unchanged.