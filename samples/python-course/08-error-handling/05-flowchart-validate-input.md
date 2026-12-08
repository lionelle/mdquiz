---
id: m08-flowchart-validate-folks
title: Trace a validation flowchart
kind: multiple_select
points: 1
tags: [module-08, flowchart]
choices:
  - text: 'For `folks = "3"`, it raises `TypeError`.'
    correct: true
  - text: "For `folks = 0`, it raises `ValueError`."
    correct: true
  - text: "For `folks = 4`, it returns `pies // 4`."
    correct: true
  - text: "For `folks = -2`, it raises `TypeError`."
  - text: "It always returns a value, no matter what `folks` is."
feedback:
  general: "The chart first checks the type of `folks`, raising `TypeError` for anything that is not an `int` (like the string `\"3\"`). Only an `int` reaches the second check, which raises `ValueError` when `folks` is not greater than 0 - this covers both 0 and -2, so -2 raises `ValueError`, not `TypeError`. Only a positive integer reaches the final step and returns a value."
---

The flowchart below describes a function that validates `folks` before computing slices per person.

```mermaid
flowchart TD
  A([Start: folks]) --> B{folks is int?}
  B -->|No| C[/Raise TypeError/]
  B -->|Yes| D{folks > 0?}
  D -->|No| E[/Raise ValueError/]
  D -->|Yes| F[/Return pies // folks/]
```

Select **every** statement that is true about it.
