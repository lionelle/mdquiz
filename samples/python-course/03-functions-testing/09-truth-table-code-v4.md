---
id: m03-truth-table-code-v4
title: Trace code to complete the true/false table
kind: fill_in_blank
points: 1
tags: [module-03, truth-table]
blanks:
  r1:
    answers: ["True", "T"]
    match: exact
  r2:
    answers: ["True", "T"]
    match: exact
  r3:
    answers: ["False", "F"]
    match: exact
  r4:
    answers: ["False", "F"]
    match: exact
---

Trace the function below for each row of inputs and write **True** or **False** for the value it returns. Watch the comparisons carefully.

```python
def flag(x: int, y: int) -> bool:
    return x < 0 or y == 0
```

| x  | y | flag(x, y) |
|----|---|------------|
| -3 | 7 | {{r1}} |
| 4  | 0 | {{r2}} |
| 2  | 9 | {{r3}} |
| 5  | 1 | {{r4}} |

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
