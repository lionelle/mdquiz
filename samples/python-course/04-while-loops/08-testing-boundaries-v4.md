---
id: m04-testing-boundaries-v4
title: Select the boundary test cases
kind: multiple_select
points: 1
tags: [module-04, testing]
choices:
  - text: '`n = -6`'
    correct: true
  - text: '`n = -5`'
    correct: true
  - text: '`n = -4`'
    correct: true
  - text: '`n = 0`'
  - text: '`n = -100`'
feedback:
  general: 'The result changes at `n = -5` (the boundary of `n >= -5`), so the test cases that matter are the boundary itself (-5) and the values just on either side (-6 and -4). Values like 0 and -100 are "equivalent" to -4 and -6 - they exercise the same branch and add nothing new, while an off-by-one bug (`>=` vs `>`) would slip past them and only be caught at -5.'
---

Good test cases probe the **boundary** of a decision - the value where the result changes, plus the values just on either side - rather than many "equivalent" values from the middle of a range.

```python
def is_safe_temp(n: int) -> str:
    if n >= -5:
        return "safe"
    return "freezing"
```

Select the test cases that check the **boundary** of the `n >= -5` decision.
