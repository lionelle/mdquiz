---
id: m03-code-to-flowchart
title: Match a function to its flowchart
kind: multiple_choice
points: 1
tags: [module-03, flowchart]
choices:
  - file: parts/m03-06-flow-a.md
    correct: true
  - file: parts/m03-06-flow-b.md
  - file: parts/m03-06-flow-c.md
feedback:
  general: "The function returns pass when score is at least 60 and fail otherwise. The matching flowchart uses the score >= 60 test with pass on the Yes branch."
---

Which flowchart correctly represents this function?

```python
def grade(score: int) -> str:
    if score >= 60:
        return "pass"
    return "fail"
```
