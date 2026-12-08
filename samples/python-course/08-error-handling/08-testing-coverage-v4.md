---
id: m08-testing-coverage-v4
title: Pick tests that cover every path (v4)
kind: multiple_select
points: 1
tags: [module-08, testing]
choices:
  - text: '`battery_status(19)`, returns `"low"`'
    correct: true
  - text: '`battery_status(20)`, returns `"medium"`'
    correct: true
  - text: '`battery_status(-100)`, raises `ValueError`'
  - text: '`battery_status(100)`, returns `"high"`'
feedback:
  general: 'The function has four execution paths: raise (percent < 0), "low", "medium", and "high". The tests you already have, `battery_status(-1)` and `battery_status(90)`, cover the raise and "high" paths, so you still need the "low" and "medium" paths. Boundary values make the best choices: 19 is the last "low" and 20 is the first "medium", right at the cutoff. Testing another negative or another high value only re-covers a path you have already tested.'
---

Consider this function:

```python
def battery_status(percent: int) -> str:
    if percent < 0:
        raise ValueError("percent cannot be negative")
    if percent < 20:
        return "low"
    if percent < 80:
        return "medium"
    return "high"
```

You have already written tests for `battery_status(-1)` (raises `ValueError`) and `battery_status(90)` (returns `"high"`). Select **every** additional test case needed so that **each** execution path runs at least once.
