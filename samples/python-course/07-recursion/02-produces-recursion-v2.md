---
id: m07-produces-recursion-v2
title: Evaluate a recursive function call
kind: fill_in_blank
points: 1
tags: [module-07, code-output]
blanks:
  a:
    answers: ["21"]
    match: exact
  b:
    answers: ["15"]
    match: exact
---

Given this function:

```
def add_up(n: int) -> int:
    if n <= 0:
        return 0
    return n + add_up(n - 1)
```

- `add_up(6)` returns {{a}}
- `add_up(5)` returns {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
