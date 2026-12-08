---
id: m11-match-operations-v2
title: Match operations to their meaning
kind: matching
points: 1
tags: [module-11, vocabulary]
pairs:
  - left: "is_empty()"
    right: "Returns True if a stack or queue currently has no items in it"
  - left: "is_full()"
    right: "Returns True if a stack or queue has reached its maximum capacity"
  - left: "size()"
    right: "Returns the number of items currently stored"
  - left: "clear()"
    right: "Removes every item, leaving the structure empty"
  - left: "front()"
    right: "Returns the item at the front of a queue without removing it"
distractors: ["Adds an item to a fixed-size array at a random index", "Removes and returns a randomly chosen item"]
feedback:
  general: "`is_empty()` and `is_full()` are common convenience checks used before popping/dequeuing or pushing/enqueuing. `size()` reports the current count without modifying the structure, and `clear()` empties it entirely. `front()` is the queue equivalent of a stack's `peek()` — it looks at, but does not remove, the item that would be returned next."
---

Match each operation to what it does.
