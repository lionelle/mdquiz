---
id: m09-produces-fib-calls-v3
title: Count the recursive calls - variation 3
kind: fill_in_blank
points: 1
tags: [module-09, code-output]
blanks:
  a:
    answers: ["21"]
    match: exact
  b:
    answers: ["33"]
    match: exact
  c:
    answers: ["7"]
    match: exact
feedback:
  general: "`fib(8)` is 21 - the sequence runs 0, 1, 1, 2, 3, 5, 8, 13, 21. Getting there by plain recursion takes **33** additions, following the formula $fib(n+1) - 1$: $fib(9) - 1 = 34 - 1 = 33$. An iterative or memoized version needs only $n - 1 = 7$. Compare this with $n = 7$, which costs 20 recursive additions against 6 iterative: adding **one** to $n$ took the recursive cost from 20 to 33, an increase of 13, while the iterative cost went from 6 to 7. That is the difference between multiplicative and additive growth seen at the smallest possible scale, and it is worth internalising because the ratio never improves - each further increment multiplies the recursive work by roughly $\\varphi \\approx 1.618$. By $n = 30$ it is 1,346,268 additions against 29, and by $n = 50$ the recursive version is not something you can wait for while the iterative one is instant. Same answer, same recurrence, utterly different amount of work."
---

```c
int fib(int n) {
    if (n < 2) return n;
    return fib(n - 1) + fib(n - 2);
}
```

- `fib(8)` returns {{a}}
- Calling `fib(8)` performs how many **additions**? (Project 03 defines one operation as one addition of two Fibonacci values.) {{b}}
- An **iterative** version computing `fib(8)` performs how many additions? {{c}}
