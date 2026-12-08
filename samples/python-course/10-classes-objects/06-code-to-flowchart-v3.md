---
id: m10-code-to-flowchart-v3
title: Match a method to its flowchart
kind: multiple_choice
points: 1
tags: [module-10, flowchart]
choices:
  - file: parts/m10-06v3-flow-a.md
    correct: true
  - file: parts/m10-06v3-flow-b.md
  - file: parts/m10-06v3-flow-c.md
feedback:
  general: "The method returns \"fever\" when self.temp is at least 100.4, and \"normal\" otherwise. The matching flowchart uses the temp >= 100.4 test with \"fever\" on the Yes branch."
---

Which flowchart correctly represents this method?

```python
class Patient:
    def __init__(self, temp: float) -> None:
        self.temp = temp

    def fever_status(self) -> str:
        if self.temp >= 100.4:
            return "fever"
        return "normal"
```
