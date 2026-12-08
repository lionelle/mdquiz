---
id: m10-code-to-flowchart
title: Match a method to its flowchart
kind: multiple_choice
points: 1
tags: [module-10, flowchart]
choices:
  - file: parts/m10-06-flow-a.md
    correct: true
  - file: parts/m10-06-flow-b.md
  - file: parts/m10-06-flow-c.md
feedback:
  general: "The method returns \"good standing\" when self.gpa is at least 2.0, and \"probation\" otherwise. The matching flowchart uses the gpa >= 2.0 test with \"good standing\" on the Yes branch."
---

Which flowchart correctly represents this method?

```python
class Student:
    def __init__(self, gpa: float) -> None:
        self.gpa = gpa

    def status(self) -> str:
        if self.gpa >= 2.0:
            return "good standing"
        return "probation"
```
