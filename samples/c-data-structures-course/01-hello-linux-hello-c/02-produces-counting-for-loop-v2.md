---
id: m01-produces-counting-for-loop-v2
title: Trace a counting for loop - variation 2
kind: fill_in_blank
points: 1
tags: [module-01, code-output]
blanks:
  a:
    answers: ["15"]
    match: exact
  b:
    answers: ["3"]
    match: exact
  c:
    answers: ["1"]
    match: exact
feedback:
  general: "The three parts of the header run in a fixed order: `int i = 1` once at the start, then `i <= n` is checked before every pass, and `i++` runs at the end of each pass before the check happens again. The condition here is `<=`, so `n` itself is included. For n = 5 the body runs with i = 1, 2, 3, 4, 5, giving 1 + 2 + 3 + 4 + 5 = 15. For n = 2 it runs with i = 1 and 2, giving 3. For n = 1 the check `1 <= 1` passes once, the body adds 1, then i becomes 2 and the check fails - so the answer is 1, not 0. That last case is the one worth pausing on: with `<` the loop would never have run at all."
---

Given this function:

```c
int mystery(int n) {
    int total = 0;
    for (int i = 1; i <= n; i++) {
        total += i;
    }
    return total;
}
```

- `mystery(5)` returns {{a}}
- `mystery(2)` returns {{b}}
- `mystery(1)` returns {{c}}

> Enter each answer exactly as shown - **no spaces** before or after.
