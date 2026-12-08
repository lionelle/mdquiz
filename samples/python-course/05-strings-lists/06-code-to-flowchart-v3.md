---
id: m05-code-to-flowchart-v3
title: Match a function to its flowchart - v3
kind: multiple_choice
points: 1
tags: [module-05, flowchart]
choices:
  - file: parts/m05-06v3-flow-a.md
    correct: true
  - file: parts/m05-06v3-flow-b.md
  - file: parts/m05-06v3-flow-c.md
feedback:
  general: "The function returns \"long\" when the word has at least 6 characters (`len(word) >= 6`) and \"short\" otherwise. The matching flowchart uses that exact test with \"long\" on the Yes branch."
---

Which flowchart correctly represents this function?

```python
def is_long(word: str) -> str:
    if len(word) >= 6:
        return "long"
    return "short"
```
