---
id: m03-code-to-flowchart-v3
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-03, flowchart]
choices:
  - file: parts/m03-06v3-flow-a.md
    correct: true
  - file: parts/m03-06v3-flow-b.md
  - file: parts/m03-06v3-flow-c.md
feedback:
  general: "The function returns freezing when temp is less than or equal to 32 and not freezing otherwise. The matching flowchart uses the temp <= 32 test with freezing on the Yes branch."
---

Which flowchart correctly represents this function?

```python
def status(temp: int) -> str:
    if temp <= 32:
        return "freezing"
    return "not freezing"
```
