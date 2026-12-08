---
id: m11-code-to-flowchart-v2
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-11, flowchart]
choices:
  - file: parts/m11-06v2-flow-a.md
    correct: true
  - file: parts/m11-06v2-flow-b.md
  - file: parts/m11-06v2-flow-c.md
feedback:
  general: "A circular-buffer queue is full when the slot one step behind `start` (wrapping with `% capacity`) already holds `end`. The matching flowchart tests exactly `(start - 1) % capacity == end` and returns `True` on that branch."
---

Which flowchart correctly represents this function?

```python
def is_full(start: int, end: int, capacity: int) -> bool:
    return (start - 1) % capacity == end
```
