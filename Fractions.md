# To fraction
Convert any number `n` to a fraction like that:
```js
t.toFraction(1/9) // [ '1', '9' ]
// Set the precision
t.toFraction(3.14159265358, 10) // [ '22', '7' ]
```
# To decimal
```js
t.toDec(...t.toFraction(1/9)) // ~0.1111111... => BigNumber
```