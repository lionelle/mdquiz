---
id: m01-flowchart-sequence-v4
title: Trace a sequential flowchart - variation 4
kind: multiple_select
points: 1
tags: [module-01, flowchart]
choices:
  - text: "For n = 3, it prints 7."
    correct: true
  - text: "For n = 0, it prints -5."
    correct: true
  - text: "For n = 5, it prints 10."
  - text: "It computes n * 4 - 5."
    correct: true
  - text: "It prints the value of n unchanged."
feedback:
  general: "The chart quadruples n, then subtracts 5, then prints. So it computes n * 4 - 5: n = 3 gives 7, n = 0 gives -5, and n = 5 gives 15 (not 10)."
---

The flowchart below reads a number `n` and follows the steps in order.

```mermaid
flowchart TD
  A([Start]) --> B[/Read n/]
  B --> C[quad = n * 4]
  C --> D[result = quad - 5]
  D --> E[/Print result/]
  E --> F([End])
```

Select **every** statement that is true about what it does.
