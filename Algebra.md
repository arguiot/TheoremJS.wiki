# [Functions](https://en.wikipedia.org/wiki/Function_(mathematics))
In order to create a function, you'll need to use the `f` function like that:
```js
const f = t.f("x", "2*x+1") // => TheoremJS function object
```
You can "run" these functions using `run`:
```js
t.run(f, 5) // = 11
```

# [Polynomials](https://en.wikipedia.org/wiki/Polynomial)
You can create polynomials using `polynomial` like that:
```js
const poly1 = t.polynomial(2, 1) // f(x) = 2x + 1 => TheoremJS polynomial object
const poly2 = t.polynomial(3, 2, 1) // f(x) = 3x^2 + 2x + 1 => TheoremJS polynomial object
```

## Find Roots
> This will only work for polynomials

You can find the roots of a polynomial using `findRoots`. It will return an array of Strings that you can parse using `eval()` in JavaScript to get the solution as a number.

Example:
```js
t.findRoots(t.polynomial(1, -1, -1)) // => ['(1 + Math.sqrt(5)) / 2', '(1 - Math.sqrt(5)) / 2']
```
