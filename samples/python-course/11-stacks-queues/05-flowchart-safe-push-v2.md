---
id: m11-flowchart-safe-pop-v2
title: Trace a stack pop flowchart
kind: multiple_select
points: 1
tags: [module-11, flowchart]
choices:
  - text: "If `stack` has length 1, calling it removes and returns that item, leaving `stack` empty."
    correct: true
  - text: "If `stack` is empty, calling it returns `None` and does not modify `stack`."
    correct: true
  - text: "It implements the stack ADT's `pop()` operation with an added empty check."
    correct: true
  - text: "If `stack` has length 0, calling it removes the last item and returns it."
  - text: "It removes and returns the *first* item added to `stack`."
feedback:
  general: "The diamond tests `len(stack) > 0`. When there is at least one item, the last item is removed and returned (LIFO — the top of the stack); otherwise nothing is removed and `None` is returned instead of raising an error. It always removes the *last* item added, not the first, so this is not a queue operation."
---

The flowchart below describes a function that takes a `stack`.

```mermaid
flowchart TD
  A([Start: stack]) --> B{"len(stack) > 0?"}
  B -->|Yes| C[Remove and return last item of stack]
  B -->|No| D[/Return None/]
```

Select **every** statement that is true about it.
