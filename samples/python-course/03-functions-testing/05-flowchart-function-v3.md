---
id: m03-flowchart-function-v3
title: Trace a function flowchart
kind: multiple_select
points: 1
tags: [module-03, flowchart]
choices:
  - text: "For val = -9, it returns 9."
    correct: true
  - text: "For val = 12, it returns 12."
    correct: true
  - text: "It computes the absolute value of val."
    correct: true
  - text: "For val = -6, it returns -6."
  - text: "For negative input, it always returns a negative number."
feedback:
  general: "The chart returns -val when val is negative and val otherwise, which is the absolute value of val. So val = -9 returns 9, val = 12 returns 12, and val = -6 returns 6 (not -6)."
---

The flowchart below describes a function that takes a number `val`.

```mermaid
flowchart TD
  A([Start: val]) --> B{val < 0?}
  B -->|Yes| C[/Return -val/]
  B -->|No| D{val == 0?}
  D -->|Yes| E[/Return 0/]
  D -->|No| F[/Return val/]
```

Select **every** statement that is true about it.
