---
id: m06-invalid-doubly-linked
title: Which of these is NOT a consistent doubly linked list?
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-11-dll-b.md
    correct: true
  - file: parts/m06-11-dll-a.md
  - file: parts/m06-11-dll-c.md
feedback:
  general: "A doubly linked list has one invariant that everything else depends on: **if `x->next` is `y`, then `y->prev` must be `x`.** The two pointers have to mirror each other at every link. In the invalid list, 20's `next` points to 30 as it should, but 30's `prev` points back to **10** rather than 20 - so walking forwards gives 10, 20, 30 and walking backwards from 30 gives 30, 10, and the node holding 20 vanishes. That asymmetry is what makes the bug nasty: a forward traversal looks perfect and the list appears to work until something walks it backwards, which is exactly what removing from the tail does. It is also why insertion into a doubly linked list touches **four** pointers rather than two, and why getting one of them wrong produces a list that is right in one direction only."
---

Two of these are consistent doubly linked lists. **One is not.** Select the inconsistent one.
