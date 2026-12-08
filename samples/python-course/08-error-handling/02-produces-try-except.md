---
id: m08-produces-try-except
title: Evaluate a try/except call
kind: fill_in_blank
points: 1
tags: [module-08, code-output]
blanks:
  a:
    answers: ["adult"]
    match: exact
  b:
    answers: ["invalid"]
    match: exact
---

Given these functions:

```
def check_age(age: int) -> str:
    if age < 0:
        raise ValueError("age must be non-negative")
    if age < 18:
        return "minor"
    return "adult"


def classify(age: int) -> str:
    try:
        return check_age(age)
    except ValueError:
        return "invalid"
```

- `classify(25)` returns {{a}}
- `classify(-5)` returns {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
