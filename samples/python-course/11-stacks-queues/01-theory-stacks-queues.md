---
id: m11-theory-stacks-queues
title: Stacks and queues (concepts)
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "A stack is often described as LIFO: the last item pushed is the first item popped."
    correct: true
  - text: "A queue is often described as FIFO: the item that has been waiting the longest is the first one removed."
    correct: true
  - text: "An abstract data type (ADT) defines the operations used to store, manipulate, and extract data."
    correct: true
  - text: "A data structure specifies how information is arranged in memory."
    correct: true
  - text: "The only operations required by the stack ADT are `push()` and `pop()`."
    correct: true
  - text: "The only operations required by the queue ADT are `add()` and `remove()`."
  - text: "`peek()` is required by every stack implementation, in addition to `push()` and `pop()`."
feedback:
  general: "The queue ADT's required operations are `enqueue()` and `dequeue()`, not `add()`/`remove()`. `peek()` is a common convenience method, but only `push()` and `pop()` are required by the stack ADT. The ADT defines *what* operations are available; the data structure defines *how* the data is arranged in memory."
---

Select **all** statements that are true about stacks, queues, and ADTs.
