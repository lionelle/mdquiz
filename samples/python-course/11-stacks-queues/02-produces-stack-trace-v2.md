---
id: m11-produces-stack-trace-v2
title: Trace a sequence of stack operations
kind: fill_in_blank
points: 1
tags: [module-11, code-output]
blanks:
  a:
    answers: ["5"]
    match: exact
  b:
    answers: ["1"]
    match: exact
  c:
    answers: ["8"]
    match: exact
---

Python's built-in list can act as a stack: `append()` plays the role of `push()`, and `pop()` removes and returns the top (last) item.

```
s: list[int] = []
s.append(3)
s.append(8)
s.append(5)
val_a = s.pop()
s.append(1)
val_b = s.pop()
```

- `val_a` is {{a}}
- `val_b` is {{b}}
- After this code runs, the value that the *next* `pop()` would return is {{c}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
