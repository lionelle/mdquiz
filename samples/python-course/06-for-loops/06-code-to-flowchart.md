---
id: m06-code-to-flowchart
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-06, flowchart]
choices:
  - file: parts/m06-06-flow-a.md
    correct: true
  - file: parts/m06-06-flow-b.md
  - file: parts/m06-06-flow-c.md
feedback:
  general: "The function starts `total` at 0 and adds `i` for every `i` in `range(n)` - that is, i = 0, 1, ..., n - 1. The matching flowchart starts total at 0 and i at 0, and continues while i < n. The one continuing while i <= n adds one extra term (i = n) that the function never adds. The one starting total at 1 instead of 0 always returns one more than the function does."
---

Which flowchart correctly represents this function?

```python
def sum_up_to(n: int) -> int:
    total = 0
    for i in range(n):
        total = total + i
    return total
```
