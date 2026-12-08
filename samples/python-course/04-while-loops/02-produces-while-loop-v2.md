---
id: m04-produces-while-loop-v2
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
def count_down_by3(n: int) -> int:
    count = 0
    while n > 0:
        n = n - 3
        count += 1
    return count
```

- `count_down_by3(9)` returns {{a}}
- `count_down_by3(10)` returns {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
