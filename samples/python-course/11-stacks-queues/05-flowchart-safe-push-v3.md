---
id: m11-flowchart-safe-push-v3
title: Trace a stack push flowchart
kind: multiple_select
points: 1
tags: [module-11, flowchart]
choices:
  - text: "If `queue` has length 4 and `capacity` is 5, calling it appends `item` to the rear and returns `True`."
    correct: true
  - text: "If `queue` has length 5 and `capacity` is 5, calling it returns `False` and does not modify `queue`."
    correct: true
  - text: "It implements the queue ADT's `enqueue()` operation with an added full check."
    correct: true
  - text: "If `capacity` is 0, calling it appends `item` regardless of `queue`'s length."
  - text: "It removes and returns the front item of `queue`."
feedback:
  general: "The diamond tests `len(queue) < capacity`. When there is room, `item` is appended to the rear and the function returns `True`; otherwise nothing is appended and it returns `False`. With `capacity = 0`, `len(queue) < capacity` is never true (a length is never negative), so nothing is ever appended. It never removes anything, so this is not `dequeue()`."
---

The flowchart below describes a function that takes a `queue`, an `item`, and a `capacity`.

```mermaid
flowchart TD
  A([Start: queue, item, capacity]) --> B{"len(queue) < capacity?"}
  B -->|Yes| C[Append item to rear of queue]
  C --> D[/Return True/]
  B -->|No| E[/Return False/]
```

Select **every** statement that is true about it.
