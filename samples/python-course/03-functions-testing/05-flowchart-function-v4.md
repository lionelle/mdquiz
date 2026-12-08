---
id: m03-flowchart-function-v4
title: Trace a function flowchart
kind: multiple_select
points: 1
tags: [module-03, flowchart]
choices:
  - text: "For m = -8, it returns 8."
    correct: true
  - text: "For m = 5, it returns 5."
    correct: true
  - text: "It computes the absolute value of m."
    correct: true
  - text: "For m = -1, it returns -1."
  - text: "For negative input, it always returns a negative number."
feedback:
  general: "The chart returns 0 when m is zero, -m when m is negative, and m otherwise, which is the absolute value of m. So m = -8 returns 8, m = 5 returns 5, and m = -1 returns 1 (not -1)."
---

The flowchart below describes a function that takes a number `m`.

```mermaid
flowchart TD
  A([Start: m]) --> B{m == 0?}
  B -->|Yes| C[/Return 0/]
  B -->|No| D{m < 0?}
  D -->|Yes| E[/Return -m/]
  D -->|No| F[/Return m/]
```

Select **every** statement that is true about it.
