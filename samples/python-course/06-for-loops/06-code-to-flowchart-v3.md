---
id: m06-code-to-flowchart-v3
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-06, flowchart]
choices:
  - file: parts/m06-06v3-flow-a.md
    correct: true
  - file: parts/m06-06v3-flow-b.md
  - file: parts/m06-06v3-flow-c.md
feedback:
  general: "The function starts `sum_val` at 0 and adds `j` for every `j` in `range(count)` - that is, j = 0, 1, ..., count - 1. The matching flowchart starts sum_val at 0 and j at 0, and continues while j < count. The one continuing while j <= count adds one extra term (j = count) that the function never adds. The one starting sum_val at 1 instead of 0 always returns one more than the function does."
---

Which flowchart correctly represents this function?

```python
def accumulate(count: int) -> int:
    sum_val = 0
    for j in range(count):
        sum_val = sum_val + j
    return sum_val
```
