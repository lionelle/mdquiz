---
id: m09-produces-fib-calls
title: Count the recursive calls
kind: fill_in_blank
points: 1
tags: [module-09, code-output]
blanks:
  a:
    answers: ["8"]
    match: exact
  b:
    answers: ["12"]
    match: exact
  c:
    answers: ["5"]
    match: exact
feedback:
  general: "`fib(6)` is 8 - the sequence runs 0, 1, 1, 2, 3, 5, 8. Getting there by plain recursion takes **12** additions, because the tree re-derives the same values over and over: `fib(4)` is computed twice, `fib(3)` three times, `fib(2)` five times. The count is exactly $fib(n+1) - 1$, which is $fib(7) - 1 = 13 - 1 = 12$, so it grows like Fibonacci itself - `fib(30)` needs 1,346,268 additions. An iterative or memoized version needs only $n - 1 = 5$ additions, because each value is produced once and reused. That gap between 12 and 5 at $n = 6$, and between 1.3 million and 29 at $n = 30$, is the entire point of the module: same answer, same recurrence, utterly different amount of work."
---

```c
int fib(int n) {
    if (n < 2) return n;
    return fib(n - 1) + fib(n - 2);
}
```

- `fib(6)` returns {{a}}
- Calling `fib(6)` performs how many **additions**? (Project 03 defines one operation as one addition of two Fibonacci values.) {{b}}
- An **iterative** version computing `fib(6)` performs how many additions? {{c}}
