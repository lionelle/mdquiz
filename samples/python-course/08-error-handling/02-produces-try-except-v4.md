---
id: m08-produces-try-except-v4
title: Evaluate a try/except call (v4)
kind: fill_in_blank
points: 1
tags: [module-08, code-output]
blanks:
  a:
    answers: ["front"]
    match: exact
  b:
    answers: ["invalid"]
    match: exact
---

Given these functions:

```
def check_row(row: int) -> str:
    if row < 1 or row > 20:
        raise IndexError("row out of range")
    if row <= 5:
        return "front"
    return "back"


def classify(row: int) -> str:
    try:
        return check_row(row)
    except IndexError:
        return "invalid"
```

- `classify(3)` returns {{a}}
- `classify(25)` returns {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
