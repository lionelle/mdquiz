---
id: m11-code-to-flowchart-v4
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-11, flowchart]
choices:
  - file: parts/m11-06v4-flow-a.md
    correct: true
  - file: parts/m11-06v4-flow-b.md
  - file: parts/m11-06v4-flow-c.md
feedback:
  general: "When a queue tracks its `count` of stored items directly, it is full once `count` reaches (or would exceed) `capacity`. The matching flowchart tests exactly `count >= capacity` and returns `True` on that branch."
---

Which flowchart correctly represents this function?

```python
def is_full(count: int, capacity: int) -> bool:
    return count >= capacity
```
