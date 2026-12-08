---
id: m07-code-to-flowchart
title: Match a recursive function to its flowchart
kind: multiple_choice
points: 1
tags: [module-07, flowchart]
choices:
  - file: parts/m07-06-flow-a.md
    correct: true
  - file: parts/m07-06-flow-b.md
  - file: parts/m07-06-flow-c.md
feedback:
  general: "`halving_steps` repeatedly floor-divides n by 2 and counts the steps, stopping once n drops below 1. The matching flowchart uses the `n < 1` base-case test, with the Yes branch returning 0 and the No branch returning 1 + halving_steps(n // 2)."
---

Which flowchart correctly represents this function?

```python
def halving_steps(n: int) -> int:
    if n < 1:
        return 0
    return 1 + halving_steps(n // 2)
```
