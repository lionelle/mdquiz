---
id: m11-produces-stack-trace-v3
title: Trace a sequence of stack operations
kind: fill_in_blank
points: 1
tags: [module-11, code-output]
blanks:
  a:
    answers: ["9"]
    match: exact
  b:
    answers: ["2"]
    match: exact
  c:
    answers: ["4"]
    match: exact
---

Python's built-in list can act as a stack: `append()` plays the role of `push()`, and `pop()` removes and returns the top (last) item.

```
s: list[int] = []
s.append(6)
s.append(1)
s.append(4)
s.append(9)
val_a = s.pop()
s.append(2)
val_b = s.pop()
```

- `val_a` is {{a}}
- `val_b` is {{b}}
- After this code runs, the value that the *next* `pop()` would return is {{c}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
