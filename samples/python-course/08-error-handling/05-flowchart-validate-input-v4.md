---
id: m08-flowchart-validate-folks-v4
title: Trace a validation flowchart (v4)
kind: multiple_select
points: 1
tags: [module-08, flowchart]
choices:
  - text: 'For `minutes = "8"`, it raises `TypeError`.'
    correct: true
  - text: "For `minutes = 0`, it raises `ValueError`."
    correct: true
  - text: "For `minutes = 10`, it returns `total // minutes`."
    correct: true
  - text: "For `minutes = -100`, it raises `TypeError`."
  - text: "It always returns a value, regardless of what `minutes` is passed in."
feedback:
  general: "The chart first checks the type of `minutes`, raising `TypeError` for anything that is not an `int` (like the string `\"8\"`). Only an `int` reaches the second check, which raises `ValueError` when `minutes` is not greater than 0 - this covers both 0 and -100, so -100 raises `ValueError`, not `TypeError`. Only a positive integer reaches the final step and returns a value."
---

The flowchart below describes a function that validates `minutes` before computing a total.

```mermaid
flowchart TD
  A([Start: minutes]) --> B{minutes is int?}
  B -->|No| C[/Raise TypeError/]
  B -->|Yes| D{minutes > 0?}
  D -->|No| E[/Raise ValueError/]
  D -->|Yes| F[/Return total // minutes/]
```

Select **every** statement that is true about it.
