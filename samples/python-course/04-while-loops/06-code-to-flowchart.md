---
id: m04-code-to-flowchart
title: Match code to its flowchart
kind: multiple_choice
points: 1
tags: [module-04, flowchart]
choices:
  - file: parts/m04-06-flow-a.md
    correct: true
  - file: parts/m04-06-flow-b.md
  - file: parts/m04-06-flow-c.md
feedback:
  general: "The loop keeps going while n > 0, and each pass subtracts 1 from n and adds 1 to steps. The matching flowchart uses that exact condition and those exact updates. The one testing n >= 0 instead would run one extra pass. The one updating steps by 2 each pass instead of 1 does not match the code."
---

Which flowchart correctly represents this function?

```python
def count_down(n: int) -> int:
    steps = 0
    while n > 0:
        n = n - 1
        steps = steps + 1
    return steps
```
