---
id: m03-flowchart-function
title: Trace a function flowchart
kind: multiple_select
points: 1
tags: [module-03, flowchart]
choices:
  - text: "For n = -5, it returns 5."
    correct: true
  - text: "For n = 4, it returns 4."
    correct: true
  - text: "It computes the absolute value of n."
    correct: true
  - text: "For n = -3, it returns -3."
  - text: "For negative input, it always returns a negative number."
feedback:
  general: "The chart returns -n when n is negative and n otherwise, which is the absolute value of n. So n = -5 returns 5, n = 4 returns 4, and n = -3 returns 3 (not -3)."
---

The flowchart below describes a function that takes a number `n`.

```mermaid
flowchart TD
  A([Start: n]) --> B{n < 0?}
  B -->|Yes| C[/Return -n/]
  B -->|No| D{n == 0?}
  D -->|Yes| E[/Return 0/]
  D -->|No| F[/Return n/]
```

Select **every** statement that is true about it.
