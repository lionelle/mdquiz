---
id: m06-code-to-flowchart-v4
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-06, flowchart]
choices:
  - file: parts/m06-06v4-flow-a.md
    correct: true
  - file: parts/m06-06v4-flow-b.md
  - file: parts/m06-06v4-flow-c.md
feedback:
  general: "The function starts `acc` at 0 and adds `k` for every `k` in `range(bound)` - that is, k = 0, 1, ..., bound - 1. The matching flowchart starts acc at 0 and k at 0, and continues while k < bound. The one continuing while k <= bound adds one extra term (k = bound) that the function never adds. The one starting acc at 1 instead of 0 always returns one more than the function does."
---

Which flowchart correctly represents this function?

```python
def running_total(bound: int) -> int:
    acc = 0
    for k in range(bound):
        acc = acc + k
    return acc
```
