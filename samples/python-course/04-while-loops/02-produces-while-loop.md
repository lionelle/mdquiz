---
id: m04-produces-while-loop
title: Trace a while loop's output
kind: fill_in_blank
points: 1
tags: [module-04, code-output]
blanks:
  a:
    answers: ["3"]
    match: exact
  b:
    answers: ["4"]
    match: exact
---

Given this function:

```
def count_down(n: int) -> int:
    count = 0
    while n > 0:
        n = n - 2
        count += 1
    return count
```

- `count_down(6)` returns {{a}}
- `count_down(7)` returns {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
