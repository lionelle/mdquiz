---
id: m07-produces-recursion
title: Evaluate a recursive function call
kind: fill_in_blank
points: 1
tags: [module-07, code-output]
blanks:
  a:
    answers: ["10"]
    match: exact
  b:
    answers: ["6"]
    match: exact
---

Given this function:

```
def total(n: int) -> int:
    if n <= 0:
        return 0
    return n + total(n - 1)
```

- `total(4)` returns {{a}}
- `total(3)` returns {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
