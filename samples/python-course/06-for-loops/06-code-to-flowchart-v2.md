---
id: m06-code-to-flowchart-v2
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-06, flowchart]
choices:
  - file: parts/m06-06v2-flow-a.md
    correct: true
  - file: parts/m06-06v2-flow-b.md
  - file: parts/m06-06v2-flow-c.md
feedback:
  general: "The function starts `result` at 0 and adds `i` for every `i` in `range(limit)` - that is, i = 0, 1, ..., limit - 1. The matching flowchart starts result at 0 and i at 0, and continues while i < limit. The one continuing while i <= limit adds one extra term (i = limit) that the function never adds. The one starting result at 1 instead of 0 always returns one more than the function does."
---

Which flowchart correctly represents this function?

```python
def total_up_to(limit: int) -> int:
    result = 0
    for i in range(limit):
        result = result + i
    return result
```
