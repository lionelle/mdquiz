---
id: m12-code-to-flowchart-v2
title: Match code to its flowchart
kind: multiple_choice
points: 1
tags: [module-12, flowchart]
choices:
  - file: parts/m12-06v2-flow-a.md
    correct: true
  - file: parts/m12-06v2-flow-b.md
  - file: parts/m12-06v2-flow-c.md
feedback:
  general: "`should_swap` returns `True` exactly when `a` is greater than or equal to `b`. The matching flowchart tests `a >= b?` and returns `True` on the Yes branch. The one using `a > b?` misses the case where `a` equals `b`, and the one with the right comparison returns the opposite value on each branch."
---

Which flowchart correctly represents this function, a comparison a sorting algorithm could use to decide whether two adjacent elements need to be swapped?

```python
def should_swap(a: int, b: int) -> bool:
    if a >= b:
        return True
    return False
```
