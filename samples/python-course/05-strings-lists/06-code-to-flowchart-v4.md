---
id: m05-code-to-flowchart-v4
title: Match a function to its flowchart - v4
kind: multiple_choice
points: 1
tags: [module-05, flowchart]
choices:
  - file: parts/m05-06v4-flow-a.md
    correct: true
  - file: parts/m05-06v4-flow-b.md
  - file: parts/m05-06v4-flow-c.md
feedback:
  general: "The function returns \"pair\" when the list has exactly two elements (`len(items) == 2`) and \"not pair\" otherwise. The matching flowchart uses that exact test with \"pair\" on the Yes branch."
---

Which flowchart correctly represents this function?

```python
def is_pair(items: list) -> str:
    if len(items) == 2:
        return "pair"
    return "not pair"
```
