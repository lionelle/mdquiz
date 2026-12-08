---
id: m03-truth-table-code-v3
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
def warning(speed: int, fuel: int) -> bool:
    return speed >= 120 or fuel < 10
```

| speed | fuel | warning(speed, fuel) |
|-------|------|------------------------|
| 130   | 20   | {{r1}} |
| 100   | 5    | {{r2}} |
| 90    | 50   | {{r3}} |
| 110   | 15   | {{r4}} |

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
