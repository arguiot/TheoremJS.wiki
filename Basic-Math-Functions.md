# [Factorial](https://en.wikipedia.org/wiki/Factorial)
You can use the factorial function like this:
```js
t.factorial(5) // 120 => BigNumber
```
# [Power](https://en.wikipedia.org/wiki/Exponentiation)
It will take any number `n` to the power `x` (so we have `n^x`):
```js
t.pow(4, 2) // 16 => BigNumber
```
# [Square root](https://en.wikipedia.org/wiki/Square_root) & [Root](https://en.wikipedia.org/wiki/Nth_root)
```js
t.sqrt(4) // 2 => BigNumber
t.sqrt(2) // 1.4142135623730951... => BigNumber

t.root(64, 3) // 4 => BigNumber
```
# [Logarithm](https://en.wikipedia.org/wiki/Logarithm)
```js
t.log(100, 10) // 2 => BigNumber
```
# [Natural Logarithm](https://en.wikipedia.org/wiki/Natural_logarithm)
```js
t.ln(1) // 0 => BigNumber
t.ln(2) // 0.69314718055995 => BigNumber()
```
# [Gamma](https://en.wikipedia.org/wiki/Gamma_function)
Similar to factorial (`n! = gamma(n + 1)`), but will be able to process Float.

```js
t.gamma(5) // 24 => BigNumber

t.pow(t.gamma(1.5), 2).times(4) // pi (approximation) => BigNumber
```
# [Log Gamma](http://mathworld.wolfram.com/LogGammaFunction.html)
```js
t.lngamma(5) // 3.1780538303 => BigNumber
```
# [Sigmoid](https://en.wikipedia.org/wiki/Sigmoid_function)
```js
t.sigmoid(0) // 0.5 => BigNumber
```