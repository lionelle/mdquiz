---
id: m04-testing-boundaries
title: Select the boundary test cases
kind: multiple_select
points: 1
tags: [module-04, testing]
choices:
  - text: '`n = -1`'
    correct: true
  - text: '`n = 0`'
    correct: true
  - text: '`n = 1`'
    correct: true
  - text: '`n = 50`'
  - text: '`n = -50`'
feedback:
  general: 'The result changes at `n = 0` (the boundary of `n > 0`), so the test cases that matter are the boundary itself (0) and the values just on either side (-1 and 1). Values like 50 and -50 are "equivalent" to 1 and -1 - they exercise the same branch and add nothing new, while an off-by-one bug (`>` vs `>=`) would slip past them and only be caught at 0.'
---

Good test cases probe the **boundary** of a decision - the value where the result changes, plus the values just on either side - rather than many "equivalent" values from the middle of a range.

```python
def sign_label(n: int) -> str:
    if n > 0:
        return "positive"
    return "non-positive"
```

Select the test cases that check the **boundary** of the `n > 0` decision.
