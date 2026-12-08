---
id: m11-flowchart-safe-push
title: Trace a stack push flowchart
kind: multiple_select
points: 1
tags: [module-11, flowchart]
choices:
  - text: "If `stack` has length 2 and `max_size` is 3, calling it appends `item` and returns `True`."
    correct: true
  - text: "If `stack` has length 3 and `max_size` is 3, calling it returns `False` and does not modify `stack`."
    correct: true
  - text: "It implements the stack ADT's `push()` operation with an added full check."
    correct: true
  - text: "If `stack` is empty and `max_size` is 0, calling it appends `item`."
  - text: "It removes and returns the top item of `stack`."
feedback:
  general: "The diamond tests `len(stack) < max_size`. When there is room, the item is appended and the function returns `True`; otherwise nothing is appended and it returns `False`. With `max_size = 0`, `len(stack) < max_size` is never true, so nothing is ever appended. It never removes anything, so this is not `pop()`."
---

The flowchart below describes a function that takes a `stack`, an `item`, and a `max_size`.

```mermaid
flowchart TD
  A([Start: stack, item, max_size]) --> B{"len(stack) < max_size?"}
  B -->|Yes| C[Append item to stack]
  C --> D[/Return True/]
  B -->|No| E[/Return False/]
```

Select **every** statement that is true about it.
