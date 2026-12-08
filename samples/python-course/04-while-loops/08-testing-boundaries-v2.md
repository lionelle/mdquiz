---
id: m04-testing-boundaries-v2
title: Select the boundary test cases
kind: multiple_select
points: 1
tags: [module-04, testing]
choices:
  - text: '`n = 9`'
    correct: true
  - text: '`n = 10`'
    correct: true
  - text: '`n = 11`'
    correct: true
  - text: '`n = 100`'
  - text: '`n = -100`'
feedback:
  general: 'The result changes at `n = 10` (the boundary of `n >= 10`), so the test cases that matter are the boundary itself (10) and the values just on either side (9 and 11). Values like 100 and -100 are "equivalent" to 11 and 9 - they exercise the same branch and add nothing new, while an off-by-one bug (`>=` vs `>`) would slip past them and only be caught at 10.'
---

Good test cases probe the **boundary** of a decision - the value where the result changes, plus the values just on either side - rather than many "equivalent" values from the middle of a range.

```python
def meets_threshold(n: int) -> str:
    if n >= 10:
        return "meets"
    return "below"
```

Select the test cases that check the **boundary** of the `n >= 10` decision.
