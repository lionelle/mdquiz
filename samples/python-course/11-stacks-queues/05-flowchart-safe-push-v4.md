---
id: m11-flowchart-safe-dequeue-v4
title: Trace a queue dequeue flowchart
kind: multiple_select
points: 1
tags: [module-11, flowchart]
choices:
  - text: "If `queue` has length 3, calling it removes and returns the front item, leaving `queue` with length 2."
    correct: true
  - text: "If `queue` is empty, calling it returns `None` and does not modify `queue`."
    correct: true
  - text: "It implements the queue ADT's `dequeue()` operation with an added empty check."
    correct: true
  - text: "It removes and returns the *last* item added to `queue`."
  - text: "If `queue` has length 0, the diamond condition `len(queue) > 0` evaluates to `True`."
feedback:
  general: "The diamond tests `len(queue) > 0`. When there is at least one item, the front item is removed and returned (FIFO — the item that has waited longest); otherwise nothing is removed and `None` is returned instead of raising an error. `len(queue) > 0` is `False`, not `True`, when `queue` is empty. It removes the *front* item, not the last one added, so this is not a stack operation."
---

The flowchart below describes a function that takes a `queue`.

```mermaid
flowchart TD
  A([Start: queue]) --> B{"len(queue) > 0?"}
  B -->|Yes| C[Remove and return front item of queue]
  B -->|No| D[/Return None/]
```

Select **every** statement that is true about it.
