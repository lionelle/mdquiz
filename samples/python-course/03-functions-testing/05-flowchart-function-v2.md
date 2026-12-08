---
id: m03-flowchart-function-v2
title: Trace a function flowchart
kind: multiple_select
points: 1
tags: [module-03, flowchart]
choices:
  - text: "For x = -5, it returns 5."
    correct: true
  - text: "For x = 4, it returns 4."
    correct: true
  - text: "It computes the absolute value of x."
    correct: true
  - text: "For x = -3, it returns -3."
  - text: "For positive input, it always returns a negative number."
feedback:
  general: "The chart returns x when x is positive, 0 when x is zero, and -x otherwise, which is the absolute value of x. So x = -5 returns 5, x = 4 returns 4, and x = -3 returns 3 (not -3)."
---

The flowchart below describes a function that takes a number `x`.

```mermaid
flowchart TD
  A([Start: x]) --> B{x > 0?}
  B -->|Yes| C[/Return x/]
  B -->|No| D{x == 0?}
  D -->|Yes| E[/Return 0/]
  D -->|No| F[/Return -x/]
```

Select **every** statement that is true about it.
