---
id: m08-produces-try-except-v3
title: Evaluate a try/except call (v3)
kind: fill_in_blank
points: 1
tags: [module-08, code-output]
blanks:
  a:
    answers: ["stocked"]
    match: exact
  b:
    answers: ["invalid"]
    match: exact
---

Given these functions:

```
def check_quantity(quantity: int) -> str:
    if not isinstance(quantity, int):
        raise TypeError("quantity must be an integer")
    if quantity < 1:
        return "empty"
    return "stocked"


def classify(quantity: int) -> str:
    try:
        return check_quantity(quantity)
    except TypeError:
        return "invalid"
```

- `classify(5)` returns {{a}}
- `classify("5")` returns {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
