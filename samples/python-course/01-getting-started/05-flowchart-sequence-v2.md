---
id: m01-flowchart-sequence-v2
title: Trace a sequential flowchart - variation 2
kind: multiple_select
points: 1
tags: [module-01, flowchart]
choices:
  - text: "For n = 4, it prints 8."
    correct: true
  - text: "For n = 0, it prints -4."
    correct: true
  - text: "For n = 6, it prints 10."
  - text: "It computes n * 3 - 4."
    correct: true
  - text: "It prints the value of n unchanged."
feedback:
  general: "The chart triples n, then subtracts 4, then prints. So it computes n * 3 - 4: n = 4 gives 8, n = 0 gives -4, and n = 6 gives 14 (not 10)."
---

The flowchart below reads a number `n` and follows the steps in order.

```mermaid
flowchart TD
  A([Start]) --> B[/Read n/]
  B --> C[tripled = n * 3]
  C --> D[result = tripled - 4]
  D --> E[/Print result/]
  E --> F([End])
```

Select **every** statement that is true about what it does.
