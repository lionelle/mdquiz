---
id: m12-code-to-flowchart
title: Match code to its flowchart
kind: multiple_choice
points: 1
tags: [module-12, flowchart]
choices:
  - file: parts/m12-06-flow-a.md
    correct: true
  - file: parts/m12-06-flow-b.md
  - file: parts/m12-06-flow-c.md
feedback:
  general: "`should_swap` returns `True` exactly when `a` is strictly greater than `b` - the same comparison bubble sort uses to decide whether two adjacent elements are out of order. The matching flowchart tests `a > b?` and returns `True` on the Yes branch."
---

Which flowchart correctly represents this function, the core comparison bubble sort uses to decide whether to swap two adjacent elements?

```python
def should_swap(a: int, b: int) -> bool:
    if a > b:
        return True
    return False
```
