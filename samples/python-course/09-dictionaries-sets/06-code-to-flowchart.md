---
id: m09-code-to-flowchart
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-09, flowchart]
choices:
  - file: parts/m09-06-flow-a.md
    correct: true
  - file: parts/m09-06-flow-b.md
  - file: parts/m09-06-flow-c.md
feedback:
  general: "The function returns \"duplicate\" when x is already in the set seen, and \"unique\" otherwise. The matching flowchart tests x in seen with \"duplicate\" on the Yes branch."
---

Which flowchart correctly represents this function?

```python
def classify(x: int, seen: set[int]) -> str:
    if x in seen:
        return "duplicate"
    return "unique"
```
