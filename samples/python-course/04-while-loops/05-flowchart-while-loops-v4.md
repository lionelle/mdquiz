---
id: m04-flowchart-while-loop-v4
title: Trace a while-loop flowchart
kind: multiple_select
points: 1
tags: [module-04, flowchart]
choices:
  - text: "The loop body runs 4 times before the condition becomes false."
    correct: true
  - text: "Once the flowchart reaches the print step, `total` is 34."
    correct: true
  - text: "The diamond shape represents the loop's decision to continue or stop."
    correct: true
  - text: "If `n` started at 6 instead of 10, the loop body would run once before stopping."
  - text: "This flowchart never reaches the print step - it is an infinite loop."
feedback:
  general: "Starting at n = 10, the diamond re-checks `n >= 7` before every pass: it is true for n = 10, 9, 8, 7 (four passes, adding 10 + 9 + 8 + 7 = 34 to total), then false once n becomes 6, so the loop ends and 34 is printed. If n started at 6, the very first check of `n >= 7` would already be false, so the loop body would run 0 times, not once. The diamond is exactly the decision shape introduced for loops."
---

The flowchart below describes this code:

```
n = 10
total = 0
while n >= 7:
    total = total + n
    n = n - 1
print(total)
```

```mermaid
flowchart TD
  A([Start]) --> B[n = 10, total = 0]
  B --> C{n >= 7?}
  C -->|Yes| D[total = total + n]
  D --> E[n = n - 1]
  E --> C
  C -->|No| F[/Print total/]
```

Select **every** statement that is true about it.
