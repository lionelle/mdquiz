---
id: m01-produces-counting-for-loop
title: Trace a counting for loop
kind: fill_in_blank
points: 1
tags: [module-01, code-output]
blanks:
  a:
    answers: ["10"]
    match: exact
  b:
    answers: ["1"]
    match: exact
  c:
    answers: ["0"]
    match: exact
feedback:
  general: "The three parts of the header run in a fixed order: `int i = 1` once at the start, then `i < n` is checked before every pass, and `i++` runs at the end of each pass before the check happens again. For n = 5 the body runs with i = 1, 2, 3, 4 and stops when i reaches 5, giving 1 + 2 + 3 + 4 = 10. For n = 2 it runs once with i = 1, giving 1. For n = 1 the very first check of `1 < 1` is already false, so the body never runs and `total` is still 0. Note the condition is `<`, not `<=` - `mystery(5)` never adds 5."
---

Given this function:

```c
int mystery(int n) {
    int total = 0;
    for (int i = 1; i < n; i++) {
        total += i;
    }
    return total;
}
```

- `mystery(5)` returns {{a}}
- `mystery(2)` returns {{b}}
- `mystery(1)` returns {{c}}

> Enter each answer exactly as shown - **no spaces** before or after.
