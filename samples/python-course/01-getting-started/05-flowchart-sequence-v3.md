---
id: m01-flowchart-sequence-v3
title: Trace a sequential flowchart - variation 3
kind: multiple_select
points: 1
tags: [module-01, flowchart]
choices:
  - text: "For n = 4, it prints 10."
    correct: true
  - text: "For n = 2, it prints 0."
    correct: true
  - text: "For n = 10, it prints 50."
  - text: "It computes (n - 2) * 5."
    correct: true
  - text: "It prints the value of n unchanged."
feedback:
  general: "The chart subtracts 2 from n, then multiplies by 5, then prints. So it computes (n - 2) * 5: n = 4 gives 10, n = 2 gives 0, and n = 10 gives 40 (not 50)."
---

The flowchart below reads a number `n` and follows the steps in order.

```mermaid
flowchart TD
  A([Start]) --> B[/Read n/]
  B --> C[diff = n - 2]
  C --> D[result = diff * 5]
  D --> E[/Print result/]
  E --> F([End])
```

Select **every** statement that is true about what it does.
