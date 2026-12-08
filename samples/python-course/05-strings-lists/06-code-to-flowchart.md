---
id: m05-code-to-flowchart
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-05, flowchart]
choices:
  - file: parts/m05-06-flow-a.md
    correct: true
  - file: parts/m05-06-flow-b.md
  - file: parts/m05-06-flow-c.md
feedback:
  general: "The function returns \"empty\" when the list has no elements (`len(numbers) == 0`) and \"not empty\" otherwise. The matching flowchart uses that exact test with \"empty\" on the Yes branch."
---

Which flowchart correctly represents this function?

```python
def has_items(numbers: list) -> str:
    if len(numbers) == 0:
        return "empty"
    return "not empty"
```
