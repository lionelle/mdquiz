---
id: m08-flowchart-validate-folks-v2
title: Trace a validation flowchart (v2)
kind: multiple_select
points: 1
tags: [module-08, flowchart]
choices:
  - text: 'For `guests = "2"`, it raises `TypeError`.'
    correct: true
  - text: "For `guests = 0`, it raises `ValueError`."
    correct: true
  - text: "For `guests = 5`, it returns `cakes // 5`."
    correct: true
  - text: "For `guests = -3`, it raises `TypeError`."
  - text: "For every integer value of `guests`, the function returns a result."
feedback:
  general: "The chart first checks the type of `guests`, raising `TypeError` for anything that is not an `int` (like the string `\"2\"`). Only an `int` reaches the second check, which raises `ValueError` when `guests` is not greater than 0 - this covers both 0 and -3, so -3 raises `ValueError`, not `TypeError`. Only a positive integer reaches the final step and returns a value, so not every integer `guests` produces a result."
---

The flowchart below describes a function that validates `guests` before computing cakes per person.

```mermaid
flowchart TD
  A([Start: guests]) --> B{guests is int?}
  B -->|No| C[/Raise TypeError/]
  B -->|Yes| D{guests > 0?}
  D -->|No| E[/Raise ValueError/]
  D -->|Yes| F[/Return cakes // guests/]
```

Select **every** statement that is true about it.
