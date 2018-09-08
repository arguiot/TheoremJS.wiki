# Trigonometry Functions
I won't go and describe each function because there are too much of them, but here is the [Wikipedia article](https://en.wikipedia.org/wiki/Trigonometric_functions).

Here is how they work:
```js
t.[func](x) // y (replace [func] and x)
```

List of all functions:
- acos
- acosh
- asin
- asinh
- atan
- atan2
- atanh
- acos
- acosh
- cos
- cosh
- sin
- sinh
- tan
- tanh

# Complex support
The following functions will accept and return complex numbers:
- cos
- sin
- tan
- cosh
- sinh
- tanh

# Angle to Vector
You can transform any angle to a vector using `t.angle2Vec`:
```js
t.angle2Vec(1) // [ 0.5403023058681398, 0.8414709848078965 ]
```

# Degree to Radian
TheoremJS uses radian, so to convert degrees to them, you'll need to do this:
```js
t.deg2rad(90) // pi / 2 => BigNumber
```
You can also to the opposite:
```js
t.rad2deg(t.pi().div(2)) // 90 => BigNumber
```

# Draw points around a circle
If you want to draw points around a circle (it might be helpful with [Descartes](https://arguiot.github.io/Descartes/)), you can use that:
```js
t.drawCircularPoints(n, r=1, start=[-r, 0]) // where n is the number of points, r the radius, and start the interval
```