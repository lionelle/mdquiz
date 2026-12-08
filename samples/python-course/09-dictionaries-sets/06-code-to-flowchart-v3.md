---
id: m09-code-to-flowchart-v3
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-09, flowchart]
choices:
  - file: parts/m09-06v3-flow-a.md
    correct: true
  - file: parts/m09-06v3-flow-b.md
  - file: parts/m09-06v3-flow-c.md
feedback:
  general: "The function returns \"used\" when n is already in the set taken, and \"free\" otherwise. The matching flowchart tests n in taken with \"used\" on the Yes branch."
---

Which flowchart correctly represents this function?

```python
def check(n: int, taken: set[int]) -> str:
    if n in taken:
        return "used"
    return "free"
```
