---
id: m11-theory-stacks-queues-v3
title: Stacks and queues (concepts)
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "In a stack, `push()` adds an item to the top, and `pop()` removes and returns the item most recently added."
    correct: true
  - text: "In a queue, `enqueue()` adds an item to the rear, and `dequeue()` removes and returns the item at the front."
    correct: true
  - text: "Two different data structures can be used to implement the same ADT."
    correct: true
  - text: "The data structure used to implement an ADT can affect its performance (e.g., time complexity), but not which operations it supports."
    correct: true
  - text: "A stack can be implemented using a Python `list`, with `append()` acting as `push()` and `pop()` acting as `pop()`."
    correct: true
  - text: "Calling `pop()` on an empty Python list returns `None` instead of raising an error."
  - text: "The only operations required by the queue ADT are `push()` and `pop()`."
feedback:
  general: "Different structures (e.g., array-based vs. linked) can implement the same ADT with different performance trade-offs, but the ADT's supported operations stay the same. In Python, calling `.pop()` on an empty list raises an `IndexError` rather than returning `None`. The queue ADT's required operations are `enqueue()` and `dequeue()` — `push()`/`pop()` describe a stack, not a queue."
---

Select **all** statements that are true about stacks, queues, and ADTs.
