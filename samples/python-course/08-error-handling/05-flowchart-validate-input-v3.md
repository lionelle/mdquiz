---
id: m08-flowchart-validate-folks-v3
title: Trace a validation flowchart (v3)
kind: multiple_select
points: 1
tags: [module-08, flowchart]
choices:
  - text: 'For `tickets = "4"`, it raises `TypeError`.'
    correct: true
  - text: "For `tickets = 0`, it raises `ValueError`."
    correct: true
  - text: "For `tickets = 6`, it returns `total // tickets`."
    correct: true
  - text: "For `tickets = -7`, it raises `TypeError`."
  - text: "As long as `tickets` is an integer, the function returns a value."
feedback:
  general: "The chart first checks the type of `tickets`, raising `TypeError` for anything that is not an `int` (like the string `\"4\"`). Only an `int` reaches the second check, which raises `ValueError` when `tickets` is less than 1 - this covers both 0 and -7, so -7 raises `ValueError`, not `TypeError`. Only an integer of 1 or more reaches the final step and returns a value, so being an integer alone is not enough - `tickets = 0` is an integer but still raises `ValueError`."
---

The flowchart below describes a function that validates `tickets` before computing a total.

```mermaid
flowchart TD
  A([Start: tickets]) --> B{tickets is int?}
  B -->|No| C[/Raise TypeError/]
  B -->|Yes| D{tickets < 1?}
  D -->|Yes| E[/Raise ValueError/]
  D -->|No| F[/Return total // tickets/]
```

Select **every** statement that is true about it.
