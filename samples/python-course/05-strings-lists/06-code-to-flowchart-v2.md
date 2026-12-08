---
id: m05-code-to-flowchart-v2
title: Match a function to its flowchart - v2
kind: multiple_choice
points: 1
tags: [module-05, flowchart]
choices:
  - file: parts/m05-06v2-flow-a.md
    correct: true
  - file: parts/m05-06v2-flow-b.md
  - file: parts/m05-06v2-flow-c.md
feedback:
  general: "The function returns \"blank\" when the string has no characters (`len(text) == 0`) and \"not blank\" otherwise. The matching flowchart uses that exact test with \"blank\" on the Yes branch."
---

Which flowchart correctly represents this function?

```python
def is_blank(text: str) -> str:
    if len(text) == 0:
        return "blank"
    return "not blank"
```
