---
id: m07-theory-priority-queue
title: Priority queues
kind: multiple_select
points: 1
tags: [module-07, theory]
choices:
  - text: "A priority queue returns the highest-priority item, not the one that arrived first."
    correct: true
  - text: "Backed by a heap, insert is $O(\\log n)$ and removing the top is $O(\\log n)$."
    correct: true
  - text: "Backed by a sorted array, insert is $O(n)$ because elements must shift to make room."
    correct: true
  - text: "A priority queue is just a queue, so it is FIFO."
feedback:
  general: "The name is slightly misleading: a priority queue is not FIFO, and arrival order only breaks ties. What it guarantees is that whatever comes out next is the highest priority currently held. A heap implements this well because the maximum is always at the root, while inserting sifts a new value up and removing the root sifts a replacement down, each touching one node per level, so $O(\\log n)$. A sorted array is the instructive alternative: it makes reading the top trivial too, but every insert has to find the right position and shift everything after it, which is $O(n)$. That comparison is the point of building both in this module - same interface, different costs, and the right choice depends on whether you insert more often than you remove."
---

Select **every** true statement.
