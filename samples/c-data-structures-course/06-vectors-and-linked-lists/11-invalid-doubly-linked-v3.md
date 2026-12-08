---
id: m06-invalid-doubly-linked-v3
title: Which of these is NOT a consistent doubly linked list? - variation 3
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-11-dll-v3-a.md
    correct: true
  - file: parts/m06-11-dll-v3-b.md
  - file: parts/m06-11-dll-v3-c.md
feedback:
  general: "A doubly linked list has one invariant that everything else depends on: **if `x->next` is `y`, then `y->prev` must be `x`.** In the inconsistent list, the node holding 14 has its `prev` pointing at **itself** rather than back at 10. Walking forwards still gives 7, 14, 21 perfectly well, but a backward walk from 14 never leaves 14 - it loops forever, so a reverse traversal hangs rather than crashing. A self-referencing pointer is a particularly easy bug to write: it is what you get from `node->prev = node;` when you meant `node->prev = prev;`, or from doing two assignments in the wrong order so that the variable you read has already been overwritten. The two-node list is consistent and worth checking anyway - a shorter list is not automatically correct, and the same rule applies to it. Checking a diagram is mechanical: for each forward arrow, find the matching backward arrow and confirm it returns to the node you came from. Any arrow that ends where it started fails that test immediately."
---

Two of these are consistent doubly linked lists. **One is not.** Select the inconsistent one.
