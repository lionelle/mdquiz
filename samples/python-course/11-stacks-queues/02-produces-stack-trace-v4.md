---
id: m11-produces-stack-trace-v4
title: Trace a sequence of stack operations
kind: fill_in_blank
points: 1
tags: [module-11, code-output]
blanks:
  a:
    answers: ["5"]
    match: exact
  b:
    answers: ["7"]
    match: exact
  c:
    answers: ["3"]
    match: exact
---

Python's built-in list can act as a stack: `append()` plays the role of `push()`, and `pop()` removes and returns the top (last) item.

```
s: list[int] = []
s.append(2)
s.append(7)
s.append(5)
val_a = s.pop()
val_b = s.pop()
s.append(3)
```

- `val_a` is {{a}}
- `val_b` is {{b}}
- After this code runs, the value that the *next* `pop()` would return is {{c}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
