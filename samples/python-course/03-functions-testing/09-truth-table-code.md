---
id: m03-truth-table-code
title: Trace code to complete the true/false table
kind: fill_in_blank
points: 1
tags: [module-03, truth-table]
blanks:
  r1:
    answers: ["True", "T"]
    match: exact
  r2:
    answers: ["False", "F"]
    match: exact
  r3:
    answers: ["True", "T"]
    match: exact
  r4:
    answers: ["False", "F"]
    match: exact
---

Trace the function below for each row of inputs and write **True** or **False** for the value it returns. Watch the comparisons carefully.

```python
def alarm(temp: int, level: int) -> bool:
    return temp > 100 or level >= 5
```

| temp | level | alarm(temp, level) |
|------|-------|--------------------|
| 120  | 3     | {{r1}} |
| 100  | 3     | {{r2}} |
| 90   | 5     | {{r3}} |
| 90   | 2     | {{r4}} |

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
