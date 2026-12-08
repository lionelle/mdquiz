---
id: m08-testing-coverage
title: Pick tests that cover every path
kind: multiple_select
points: 1
tags: [module-08, testing]
choices:
  - text: '`classify_age(12)`, returns `"child"`'
    correct: true
  - text: '`classify_age(13)`, returns `"teen"`'
    correct: true
  - text: '`classify_age(-5)`, raises `ValueError`'
  - text: '`classify_age(40)`, returns `"adult"`'
feedback:
  general: 'The function has four execution paths: raise (age < 0), "child", "teen", and "adult". The tests you already have, `classify_age(-1)` and `classify_age(25)`, cover the raise and "adult" paths, so you still need the "child" and "teen" paths. Boundary values make the best choices: 12 is the last "child" and 13 is the first "teen", right at the cutoff. Testing another negative or another adult value only re-covers a path you have already tested.'
---

Consider this function:

```python
def classify_age(age: int) -> str:
    if age < 0:
        raise ValueError("age cannot be negative")
    if age < 13:
        return "child"
    if age < 20:
        return "teen"
    return "adult"
```

You have already written tests for `classify_age(-1)` (raises `ValueError`) and `classify_age(25)` (returns `"adult"`). Select **every** additional test case needed so that **each** execution path runs at least once.
