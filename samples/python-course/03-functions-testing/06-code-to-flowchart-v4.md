---
id: m03-code-to-flowchart-v4
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-03, flowchart]
choices:
  - file: parts/m03-06v4-flow-a.md
    correct: true
  - file: parts/m03-06v4-flow-b.md
  - file: parts/m03-06v4-flow-c.md
feedback:
  general: "The function returns adult when age is at least 18 and minor otherwise. The matching flowchart uses the age >= 18 test with adult on the Yes branch."
---

Which flowchart correctly represents this function?

```python
def category(age: int) -> str:
    if age >= 18:
        return "adult"
    return "minor"
```
