---
id: m12-code-to-flowchart-v3
title: Match code to its flowchart
kind: multiple_choice
points: 1
tags: [module-12, flowchart]
choices:
  - file: parts/m12-06v3-flow-a.md
    correct: true
  - file: parts/m12-06v3-flow-b.md
  - file: parts/m12-06v3-flow-c.md
feedback:
  general: "`should_swap` returns `True` exactly when `a` is strictly less than `b`. The matching flowchart tests `a < b?` and returns `True` on the Yes branch. The one using `a <= b?` also treats equal elements as needing a swap, and the one with the right comparison returns the opposite value on each branch."
---

Which flowchart correctly represents this function, a comparison a sorting algorithm could use to decide whether two adjacent elements need to be swapped?

```python
def should_swap(a: int, b: int) -> bool:
    if a < b:
        return True
    return False
```
