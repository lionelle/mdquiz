---
id: m04-flowchart-while-loop-v3
title: Trace a while-loop flowchart
kind: multiple_select
points: 1
tags: [module-04, flowchart]
choices:
  - text: "The loop body runs 2 times before the condition becomes false."
    correct: true
  - text: "Once the flowchart reaches the print step, `total` is 7."
    correct: true
  - text: "The diamond shape represents the loop's decision to continue or stop."
    correct: true
  - text: "If `n` started at 6 instead of 2, the loop body would run once before stopping."
  - text: "This flowchart never reaches the print step - it is an infinite loop."
feedback:
  general: "Starting at n = 2 with total already at 1, the diamond re-checks `n <= 5` before every pass: it is true for n = 2 and n = 4 (two passes, adding 2 + 4 = 6 to the starting total of 1, for 7), then false once n becomes 6, so the loop ends and 7 is printed. If n started at 6, the very first check of `n <= 5` would already be false, so the loop body would run 0 times, not once, leaving total at 1. The diamond is exactly the decision shape introduced for loops."
---

The flowchart below describes this code:

```
n = 2
total = 1
while n <= 5:
    total = total + n
    n = n + 2
print(total)
```

```mermaid
flowchart TD
  A([Start]) --> B[n = 2, total = 1]
  B --> C{n <= 5?}
  C -->|Yes| D[total = total + n]
  D --> E[n = n + 2]
  E --> C
  C -->|No| F[/Print total/]
```

Select **every** statement that is true about it.
