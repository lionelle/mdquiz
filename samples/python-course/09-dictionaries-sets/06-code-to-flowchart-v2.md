---
id: m09-code-to-flowchart-v2
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-09, flowchart]
choices:
  - file: parts/m09-06v2-flow-a.md
    correct: true
  - file: parts/m09-06v2-flow-b.md
  - file: parts/m09-06v2-flow-c.md
feedback:
  general: "The function returns \"repeat\" when word is already in the set seen, and \"new\" otherwise. The matching flowchart tests word in seen with \"repeat\" on the Yes branch."
---

Which flowchart correctly represents this function?

```python
def label(word: str, seen: set[str]) -> str:
    if word in seen:
        return "repeat"
    return "new"
```
