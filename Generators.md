# [Collatz conjecture](https://en.wikipedia.org/wiki/Collatz_conjecture)
```js
const gen = t.collatz(10)

gen.next().value // 5
gen.next().value // 16
gen.next().value // 8
gen.next().value // 4
gen.next().value // 2
gen.next().value // 1
```
# [Fibonacci number](https://en.wikipedia.org/wiki/Fibonacci_number)
```js
const gen = t.fibonacci()

gen.next().value // 0
gen.next().value // 1
gen.next().value // 1
gen.next().value // 2
...
```
# [Sieve of Eratosthenes](https://en.wikipedia.org/wiki/Sieve_of_Eratosthenes)
```js
const gen = t.sieve()

gen.next().value // 2
gen.next().value // 3
gen.next().value // 5
gen.next().value // 7
...
```