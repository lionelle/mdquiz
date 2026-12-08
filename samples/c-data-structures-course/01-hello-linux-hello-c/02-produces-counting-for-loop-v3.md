---
id: m01-produces-counting-for-loop-v3
title: Trace a counting for loop - variation 3
kind: fill_in_blank
points: 1
tags: [module-01, code-output]
blanks:
  a:
    answers: ["14"]
    match: exact
  b:
    answers: ["2"]
    match: exact
  c:
    answers: ["0"]
    match: exact
feedback:
  general: "The counter starts at 2 here, not 1, and the condition is `<`, so the loop covers 2 up to but not including n. For n = 6 the body runs with i = 2, 3, 4, 5, giving 2 + 3 + 4 + 5 = 14 - note that 6 itself is never added. For n = 3 only i = 2 passes the test, giving 2. For n = 2 the very first check of `2 < 2` is already false, so the body never runs and `total` is still 0. Two things to carry forward: the initialization runs once and can start anywhere, and a `for` loop whose condition is false on the first check runs **zero** times, which is a perfectly normal outcome rather than an error."
---

Given this function:

```c
int mystery(int n) {
    int total = 0;
    for (int i = 2; i < n; i++) {
        total += i;
    }
    return total;
}
```

- `mystery(6)` returns {{a}}
- `mystery(3)` returns {{b}}
- `mystery(2)` returns {{c}}

> Enter each answer exactly as shown - **no spaces** before or after.
