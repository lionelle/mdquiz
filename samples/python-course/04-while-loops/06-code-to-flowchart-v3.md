---
id: m04-code-to-flowchart-v3
title: Match code to its flowchart
kind: multiple_choice
points: 1
tags: [module-04, flowchart]
choices:
  - file: parts/m04-06v3-flow-a.md
    correct: true
  - file: parts/m04-06v3-flow-b.md
  - file: parts/m04-06v3-flow-c.md
feedback:
  general: "The loop keeps going while n < 100, and each pass doubles n and adds 1 to steps. The matching flowchart uses that exact condition and those exact updates. The one testing n <= 100 instead would run one extra pass. The one updating steps by 2 each pass instead of 1 does not match the code."
---

Which flowchart correctly represents this function?

```python
def double_until(n: int) -> int:
    steps = 0
    while n < 100:
        n = n * 2
        steps = steps + 1
    return steps
```
