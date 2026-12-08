---
id: m01-flowchart-sequence
title: Trace a sequential flowchart
kind: multiple_select
points: 1
tags: [module-01, flowchart]
choices:
  - text: "For n = 5, it prints 13."
    correct: true
  - text: "For n = 0, it prints 3."
    correct: true
  - text: "For n = 10, it prints 20."
  - text: "It computes n * 2 + 3."
    correct: true
  - text: "It prints the value of n unchanged."
feedback:
  general: "The chart doubles n, adds 3, then prints. So it computes n * 2 + 3: n = 5 gives 13, n = 0 gives 3, and n = 10 gives 23 (not 20)."
---

The flowchart below reads a number `n` and follows the steps in order.

```mermaid
flowchart TD
  A([Start]) --> B[/Read n/]
  B --> C[double = n * 2]
  C --> D[plus = double + 3]
  D --> E[/Print plus/]
  E --> F([End])
```

Select **every** statement that is true about what it does.
