---
id: m11-code-to-flowchart
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-11, flowchart]
choices:
  - file: parts/m11-06-flow-a.md
    correct: true
  - file: parts/m11-06-flow-b.md
  - file: parts/m11-06-flow-c.md
feedback:
  general: "A circular-buffer queue is full when advancing `end` by one slot (wrapping with `% capacity`) would land it on `start`. The matching flowchart tests exactly `(end + 1) % capacity == start` and returns `True` on that branch."
---

Which flowchart correctly represents this function?

```python
def is_full(start: int, end: int, capacity: int) -> bool:
    return (end + 1) % capacity == start
```
