# [Average](https://en.wikipedia.org/wiki/Average)
Get the average of a list of numbers like that:
```js
t.average(10, 20, 15) // 15 => BigNumber
```
> If you have an array, use the `...` operator
>
> `t.average(...[10, 20, 15]) // 15 => BigNumber`

# [Median](https://en.wikipedia.org/wiki/Median)
Get the median of a list of numbers like that:
```js
t.median(53, 64, 22, 32) // 42.5 => BigNumber
```
> If you have an array, use the `...` operator
>
> `t.median(...[53, 64, 22, 32]) // 42.5 => BigNumber`

# [Correlation](https://en.wikipedia.org/wiki/Correlation_coefficient)
> Uses the same algorithm as [Excel](https://support.office.com/fr-fr/article/coefficient-correlation-coefficient-correlation-fonction-995dcef7-0c0a-4bed-a3fb-239d7b68ca92)

Get the correlation of two Arrays like that:
```js
t.correlation([3, 2, 4, 5, 6], [9, 7, 12, 15, 17]) // ≈ 0.997054486 => BigNumber
```

# [Regression](https://en.wikipedia.org/wiki/Regression_analysis)
TheoremJS supports regression up to infinity degree (in theory), but you can be certain that regressions up to the 50th degree should be fine.

You need to input a set point that follows [TheoremJS notation](https://github.com/arguiot/TheoremJS/wiki/Notation), and the highest degree you want.

```js
t.regression({
    0: 2,
    1: 5,
    3: 11
}, 1) // f(x) = 3x + 2 => Polynomial

t.regression({
    0: 1,
    1: 3,
    2: 9
}, 2) // f(x) = 2x^2 + 1 => Polynomial
```

This is how it looks:

![Regression with TheoremJS and DescartesJS](https://i.imgur.com/B8tvQ7d.png)