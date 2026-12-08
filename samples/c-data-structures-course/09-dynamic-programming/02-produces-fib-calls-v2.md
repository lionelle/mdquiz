---
id: m09-produces-fib-calls-v2
title: Count the recursive calls - variation 2
kind: fill_in_blank
points: 1
tags: [module-09, code-output]
blanks:
  a:
    answers: ["13"]
    match: exact
  b:
    answers: ["20"]
    match: exact
  c:
    answers: ["6"]
    match: exact
feedback:
  general: "`fib(7)` is 13 - the sequence runs 0, 1, 1, 2, 3, 5, 8, 13. Getting there by plain recursion takes **20** additions, because the tree re-derives the same values over and over: `fib(5)` is computed twice, `fib(4)` three times, `fib(3)` five times, `fib(2)` eight times. Those counts are themselves Fibonacci numbers, which is the clue to the formula: the total is exactly $fib(n+1) - 1$, so $fib(8) - 1 = 21 - 1 = 20$. The work therefore grows like Fibonacci itself, multiplying by roughly 1.618 for each increment of $n$ - `fib(30)` needs 1,346,268 additions. An iterative or memoized version needs only $n - 1 = 6$ additions, because each value is produced once and reused. That gap between 20 and 6 at $n = 7$, and between 1.3 million and 29 at $n = 30$, is the entire point of the module: same answer, same recurrence, utterly different amount of work."
---

```c
int fib(int n) {
    if (n < 2) return n;
    return fib(n - 1) + fib(n - 2);
}
```

- `fib(7)` returns {{a}}
- Calling `fib(7)` performs how many **additions**? (Project 03 defines one operation as one addition of two Fibonacci values.) {{b}}
- An **iterative** version computing `fib(7)` performs how many additions? {{c}}
