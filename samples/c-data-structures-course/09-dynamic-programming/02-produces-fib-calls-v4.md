---
id: m09-produces-fib-calls-v4
title: Count the recursive calls - variation 4
kind: fill_in_blank
points: 1
tags: [module-09, code-output]
blanks:
  a:
    answers: ["5"]
    match: exact
  b:
    answers: ["7"]
    match: exact
  c:
    answers: ["4"]
    match: exact
feedback:
  general: "`fib(5)` is 5 - the sequence runs 0, 1, 1, 2, 3, 5. Getting there by plain recursion takes **7** additions, following the formula $fib(n+1) - 1$: $fib(6) - 1 = 8 - 1 = 7$. An iterative version needs only $n - 1 = 4$. At this size the gap is almost nothing - 7 against 4 - and that is the point worth taking from a small case: on the inputs you would use while debugging, the exponential version looks perfectly fine. It is only as $n$ grows that the multiplicative growth asserts itself: 20 against 6 at $n = 7$, 1,346,268 against 29 at $n = 30$, and utterly unreachable against 49 at $n = 50$. A performance problem that is invisible on test data and fatal on real data is exactly the kind Project 03 asks you to measure rather than guess at, which is why it wants counts across a **range** of $n$ rather than a single timing."
---

```c
int fib(int n) {
    if (n < 2) return n;
    return fib(n - 1) + fib(n - 2);
}
```

- `fib(5)` returns {{a}}
- Calling `fib(5)` performs how many **additions**? (Project 03 defines one operation as one addition of two Fibonacci values.) {{b}}
- An **iterative** version computing `fib(5)` performs how many additions? {{c}}
