---
id: m08-testing-coverage-v2
title: Pick tests that cover every path (v2)
kind: multiple_select
points: 1
tags: [module-08, testing]
choices:
  - text: '`shipping_tier(4)`, returns `"light"`'
    correct: true
  - text: '`shipping_tier(5)`, returns `"medium"`'
    correct: true
  - text: '`shipping_tier(-10)`, raises `ValueError`'
  - text: '`shipping_tier(50)`, returns `"heavy"`'
feedback:
  general: 'The function has four execution paths: raise (weight < 0), "light", "medium", and "heavy". The tests you already have, `shipping_tier(-1)` and `shipping_tier(30)`, cover the raise and "heavy" paths, so you still need the "light" and "medium" paths. Boundary values make the best choices: 4 is the last "light" and 5 is the first "medium", right at the cutoff. Testing another negative or another heavy value only re-covers a path you have already tested.'
---

Consider this function:

```python
def shipping_tier(weight: int) -> str:
    if weight < 0:
        raise ValueError("weight cannot be negative")
    if weight < 5:
        return "light"
    if weight < 20:
        return "medium"
    return "heavy"
```

You have already written tests for `shipping_tier(-1)` (raises `ValueError`) and `shipping_tier(30)` (returns `"heavy"`). Select **every** additional test case needed so that **each** execution path runs at least once.
