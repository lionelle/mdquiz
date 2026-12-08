---
id: m01-produces-counting-for-loop-v4
title: Trace a counting for loop - variation 4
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
  general: "This loop counts **down**: it starts at n and decrements until the condition fails. Nothing else about the header changes - the initialization still runs once, the condition is still checked before every pass, and `i--` still runs at the end of each pass. For n = 4 the body runs with i = 4, 3, 2, 1, giving 4 + 3 + 2 + 1 = 10, and stops when i reaches 0 because `0 > 0` is false. For n = 1 it runs once with i = 1. For n = 0 the first check of `0 > 0` fails immediately, so the body never runs and the answer is 0. Counting down is worth being comfortable with - you will need it the moment you walk an array backwards - and the trap to watch for is the condition: `i > 0` stops at 1, while `i >= 0` would carry on to 0 and, on an array, straight past the front."
---

Given this function:

```c
int mystery(int n) {
    int total = 0;
    for (int i = n; i > 0; i--) {
        total += i;
    }
    return total;
}
```

- `mystery(4)` returns {{a}}
- `mystery(1)` returns {{b}}
- `mystery(0)` returns {{c}}

> Enter each answer exactly as shown - **no spaces** before or after.
