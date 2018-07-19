The broadcasting of `gather` works according to steps described below:
Let's say we are doing a `t.gather(dim, index)`, the following will happen:
1. Prepend 1s to the shape of either `t` or `index`, whichever have a smaller `.dim()`, to make it the same dimensions.
2. For all dimensions except the one specified by `dim`, expand according to the standard rule of broadcasting.
3. The dimension specified by `dim` of `t` and `index` are kept unchanged.

The broadcasting of `scatter` works a bit more complicated than `gather`, as described below:
Let's say we are doing a `t.scatter_(dim, index, src)`, the following will happen:
1. `t` and `index` will be expanded according to the broadcasting rule of `gather`.
2. If the shape of `t` needs changes, fail with a runtime error. One exception to this is when `t` is a scalar, `dim==0` and `index` has shape `[1]`; in this case, `t` will have its shape unchanged, but behave like a tensor of shape `[1]` when computing scatter.
3. `t` and `src` will be then expanded according to the broadcasting rule of `gather`
4. Similar to step 2, if the shape of `t` needs changes, fail with a runtime error. The same exception holds here.