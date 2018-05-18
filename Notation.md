# [BigNumber](http://mikemcl.github.io/bignumber.js/)
We use the [BigNumber](http://mikemcl.github.io/bignumber.js/) library to do **most** of our computation. In this docs, if you see a comment with `=> BigNumber`, the output of the function will be a BigNumber instance.

You can create any BigNumber using `t.n(x)` (where `x` is your number)

It has the convenience of being able to do float operations without any errors:
```js
0.2 + 0.4 // 0.6000000000000001

t.n(0.2).add(0.4) // 0.6 => BigNumber
```

> We **strongly** recommend you checking the [BigNumber.js website](http://mikemcl.github.io/bignumber.js/) to understand how to use it.

# Functions and Polynomials
TheoremJS has its own way of managing functions and polynomials, you can create them using `t.f()` or `t.polynomial()`

# Points
In TheoremJS, points are written using the following template:
```js
{
    x1: y1,
    x2: y2,
    x3: y3,
    ...
}