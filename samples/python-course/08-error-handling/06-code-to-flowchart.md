---
id: m08-code-to-flowchart
title: Match code to its flowchart
kind: multiple_choice
points: 1
tags: [module-08, flowchart]
choices:
  - file: parts/m08-06-flow-a.md
    correct: true
  - file: parts/m08-06-flow-b.md
  - file: parts/m08-06-flow-c.md
feedback:
  general: "The `except` clause catches `ZeroDivisionError`, so when it occurs the function returns \"Cannot divide by zero\"; otherwise it returns the computed result. The matching flowchart puts the divide-by-zero message on the Yes branch (error occurred) and the result on the No branch."
---

Which flowchart correctly represents this function?

```python
def safe_divide(a: int, b: int) -> str:
    try:
        result = a // b
        return f"Result: {result}"
    except ZeroDivisionError:
        return "Cannot divide by zero"
```
