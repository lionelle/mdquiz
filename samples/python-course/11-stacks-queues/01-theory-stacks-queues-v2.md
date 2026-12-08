---
id: m11-theory-stacks-queues-v2
title: Stacks and queues (concepts)
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "A stack follows LIFO order: the most recently pushed item is the first one popped."
    correct: true
  - text: "A queue follows FIFO order: the item that has been in the queue the longest is removed first."
    correct: true
  - text: "An ADT (abstract data type) defines a set of operations without specifying how they are implemented."
    correct: true
  - text: "A data structure specifies the concrete way data is organized and stored in memory."
    correct: true
  - text: "The stack ADT's only required operations are `push()` and `pop()`."
    correct: true
  - text: "The queue ADT requires `insert()` and `delete()` as its core operations."
  - text: "`is_empty()` is required by every stack implementation, in addition to `push()` and `pop()`."
feedback:
  general: "The queue ADT's required operations are `enqueue()` and `dequeue()`, not `insert()`/`delete()`. `is_empty()` is a common convenience method, but only `push()` and `pop()` are required by the stack ADT. The ADT defines *what* operations are available; the data structure defines *how* the data is arranged in memory."
---

Select **all** statements that are true about stacks, queues, and ADTs.
