Starting v1.2.0, TheoremJS now supports complex numbers. All the following methods are chainable (except `toString` and `arg`).

# `abs`
This will return the absolute value of a complex number.
```js
t.complex(3, 4).abs() //= t.complex(5, 0)
```

# `arg`
This will return the argument of a complex number
```js
t.complex(1, 1).arg() //= pi / 4 => BigNumber
```

# `clone`
It will clone the complex number.
```js
t.complex(2, 3).clone() //= t.complex(2, 3)
```

# `conjugate`
This will multiply the imaginary part by `-1`
```js
t.complex(1, 1).conjugate() //= t.complex(1, -1)
```

# `div` or `dividedBy`
This will divide a complex `a` by another complex `b`
```js
const a = t.complex(2, 3)
const b = t.complex(3, -5)

a.div(b).toString() //= "-0.26470588235294117647 + 0.55882352941176470588i"
```