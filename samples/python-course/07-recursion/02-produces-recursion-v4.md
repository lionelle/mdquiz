---
id: m07-produces-recursion-v4
title: Evaluate a recursive function call
kind: fill_in_blank
points: 1
tags: [module-07, code-output]
blanks:
  a:
    answers: ["55"]
    match: exact
  b:
    answers: ["45"]
    match: exact
---

Given this function:

```
def accumulate(n: int) -> int:
    if n <= 0:
        return 0
    return n + accumulate(n - 1)
```

- `accumulate(10)` returns {{a}}
- `accumulate(9)` returns {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
