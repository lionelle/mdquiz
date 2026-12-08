---
id: m09-code-to-flowchart-v4
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-09, flowchart]
choices:
  - file: parts/m09-06v4-flow-a.md
    correct: true
  - file: parts/m09-06v4-flow-b.md
  - file: parts/m09-06v4-flow-c.md
feedback:
  general: "The function returns \"blocked\" when code is already in the set blocked, and \"allowed\" otherwise. The matching flowchart tests code in blocked with \"blocked\" on the Yes branch."
---

Which flowchart correctly represents this function?

```python
def flag(code: int, blocked: set[int]) -> str:
    if code in blocked:
        return "blocked"
    return "allowed"
```
