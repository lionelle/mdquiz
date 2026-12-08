---
id: m08-produces-try-except-v2
title: Evaluate a try/except call (v2)
kind: fill_in_blank
points: 1
tags: [module-08, code-output]
blanks:
  a:
    answers: ["pass"]
    match: exact
  b:
    answers: ["invalid"]
    match: exact
---

Given these functions:

```
def check_score(score: int) -> str:
    if score < 0:
        raise ValueError("score must be non-negative")
    if score < 60:
        return "fail"
    return "pass"


def classify(score: int) -> str:
    try:
        return check_score(score)
    except ValueError:
        return "invalid"
```

- `classify(75)` returns {{a}}
- `classify(-10)` returns {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
