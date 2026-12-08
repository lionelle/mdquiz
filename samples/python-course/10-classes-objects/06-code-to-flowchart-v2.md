---
id: m10-code-to-flowchart-v2
title: Match a method to its flowchart
kind: multiple_choice
points: 1
tags: [module-10, flowchart]
choices:
  - file: parts/m10-06v2-flow-a.md
    correct: true
  - file: parts/m10-06v2-flow-b.md
  - file: parts/m10-06v2-flow-c.md
feedback:
  general: "The method returns \"overtime\" when self.hours is at least 40, and \"regular\" otherwise. The matching flowchart uses the hours >= 40 test with \"overtime\" on the Yes branch."
---

Which flowchart correctly represents this method?

```python
class Employee:
    def __init__(self, hours: float) -> None:
        self.hours = hours

    def pay_status(self) -> str:
        if self.hours >= 40:
            return "overtime"
        return "regular"
```
