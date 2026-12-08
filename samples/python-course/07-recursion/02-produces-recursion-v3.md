---
id: m07-produces-recursion-v3
title: Evaluate a recursive function call
kind: fill_in_blank
points: 1
tags: [module-07, code-output]
blanks:
  a:
    answers: ["45"]
    match: exact
  b:
    answers: ["36"]
    match: exact
---

Given this function:

```
def sum_to(n: int) -> int:
    if n <= 0:
        return 0
    return n + sum_to(n - 1)
```

- `sum_to(9)` returns {{a}}
- `sum_to(8)` returns {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
