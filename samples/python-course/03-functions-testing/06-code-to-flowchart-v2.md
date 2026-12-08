---
id: m03-code-to-flowchart-v2
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-03, flowchart]
choices:
  - file: parts/m03-06v2-flow-a.md
    correct: true
  - file: parts/m03-06v2-flow-b.md
  - file: parts/m03-06v2-flow-c.md
feedback:
  general: "The function returns high when points is greater than 80 and low otherwise. The matching flowchart uses the points > 80 test with high on the Yes branch."
---

Which flowchart correctly represents this function?

```python
def rank(points: int) -> str:
    if points > 80:
        return "high"
    return "low"
```
