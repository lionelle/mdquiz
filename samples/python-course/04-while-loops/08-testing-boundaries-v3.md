---
id: m04-testing-boundaries-v3
title: Select the boundary test cases
kind: multiple_select
points: 1
tags: [module-04, testing]
choices:
  - text: '`n = 99`'
    correct: true
  - text: '`n = 100`'
    correct: true
  - text: '`n = 101`'
    correct: true
  - text: '`n = 5`'
  - text: '`n = 500`'
feedback:
  general: 'The result changes at `n = 100` (the boundary of `n < 100`), so the test cases that matter are the boundary itself (100) and the values just on either side (99 and 101). Values like 5 and 500 are "equivalent" to 99 and 101 - they exercise the same branch and add nothing new, while an off-by-one bug (`<` vs `<=`) would slip past them and only be caught at 100.'
---

Good test cases probe the **boundary** of a decision - the value where the result changes, plus the values just on either side - rather than many "equivalent" values from the middle of a range.

```python
def under_capacity(n: int) -> str:
    if n < 100:
        return "under"
    return "at-or-over"
```

Select the test cases that check the **boundary** of the `n < 100` decision.
