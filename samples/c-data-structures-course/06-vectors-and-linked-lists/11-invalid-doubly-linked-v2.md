---
id: m06-invalid-doubly-linked-v2
title: Which of these is NOT a consistent doubly linked list? - variation 2
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-11-dll-v2-a.md
  - file: parts/m06-11-dll-v2-b.md
  - file: parts/m06-11-dll-v2-c.md
    correct: true
feedback:
  general: "A doubly linked list has one invariant that everything else depends on: **if `x->next` is `y`, then `y->prev` must be `x`.** The two pointers have to mirror each other at every link. In the inconsistent list, 30's `next` correctly points to 40, but 40's `prev` points back to **20** rather than 30 - so walking forwards gives 10, 20, 30, 40 while walking backwards from 40 gives 40, 20, 10, and the node holding 30 vanishes from the reverse traversal. That asymmetry is what makes this class of bug nasty: a forward traversal looks perfect and the list appears to work until something walks it backwards, which is exactly what removing from the tail does. It also explains why insertion into a doubly linked list touches **four** pointers rather than two, and why getting one of them wrong produces a list that is correct in one direction only. Checking a diagram is mechanical: for each forward arrow, find the matching backward arrow and confirm it returns to where you came from."
---

Two of these are consistent doubly linked lists. **One is not.** Select the inconsistent one.
