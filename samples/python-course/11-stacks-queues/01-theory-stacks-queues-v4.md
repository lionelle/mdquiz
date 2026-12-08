---
id: m11-theory-stacks-queues-v4
title: Stacks and queues (concepts)
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "A stack is sometimes compared to a stack of plates: items can only be added or removed from the top."
    correct: true
  - text: "A queue is sometimes compared to a line at a store: the first person in line is served first."
    correct: true
  - text: "An ADT is defined by its behavior (the operations it supports), not by its underlying memory layout."
    correct: true
  - text: "A single ADT, such as a stack, can be implemented with different underlying data structures, such as a Python list or a linked list."
    correct: true
  - text: "The queue ADT's only required operations are `enqueue()` and `dequeue()`."
    correct: true
  - text: "`peek()` is required by every queue implementation, in addition to `enqueue()` and `dequeue()`."
  - text: "A stack and a queue both add and remove items from the same end."
feedback:
  general: "`peek()` is a common convenience method, but only `enqueue()` and `dequeue()` are required by the queue ADT. A stack adds and removes from the same end (the top), but a queue adds at the rear and removes from the front — different ends — so this statement is false as a claim about both structures."
---

Select **all** statements that are true about stacks, queues, and ADTs.
