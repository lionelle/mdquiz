---
id: m03-truth-table-code-v2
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
    answers: ["False", "F"]
    match: exact
  r4:
    answers: ["False", "F"]
    match: exact
---

Trace the function below for each row of inputs and write **True** or **False** for the value it returns. Watch the comparisons carefully.

```python
def status(pressure: int, flow: int) -> bool:
    return pressure > 50 and flow >= 10
```

| pressure | flow | status(pressure, flow) |
|----------|------|--------------------------|
| 60       | 12   | {{r1}} |
| 60       | 5    | {{r2}} |
| 40       | 15   | {{r3}} |
| 30       | 3    | {{r4}} |

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
