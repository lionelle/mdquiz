---
id: m11-code-to-flowchart-v3
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-11, flowchart]
choices:
  - file: parts/m11-06v3-flow-a.md
    correct: true
  - file: parts/m11-06v3-flow-b.md
  - file: parts/m11-06v3-flow-c.md
feedback:
  general: "An array-based stack with a fixed `capacity` is full once its `top` index has reached the last valid slot. The matching flowchart tests exactly `top == capacity - 1` and returns `True` on that branch."
---

Which flowchart correctly represents this function?

```python
def is_full(top: int, capacity: int) -> bool:
    return top == capacity - 1
```
