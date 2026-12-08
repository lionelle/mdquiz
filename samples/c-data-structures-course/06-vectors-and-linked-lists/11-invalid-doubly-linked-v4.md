---
id: m06-invalid-doubly-linked-v4
title: Which of these is NOT a consistent doubly linked list? - variation 4
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-11-dll-v4-a.md
  - file: parts/m06-11-dll-v4-b.md
    correct: true
  - file: parts/m06-11-dll-v4-c.md
feedback:
  general: "A doubly linked list has one invariant that everything else depends on: **if `x->next` is `y`, then `y->prev` must be `x`.** This inconsistency runs the opposite way from the usual one - the broken pointer is a `next`, not a `prev`. The node holding 20 has its `next` pointing straight at **40**, skipping 30 entirely, while 40's `prev` still points back at 30. So a forward walk gives 10, 20, 40 and a backward walk from 40 gives 40, 30, 20, 10 - the two directions disagree about whether 30 is in the list at all, and they even disagree about its **length**. That is the signature of a half-finished removal: someone unlinked 30 from the forward chain and forgot the backward one, which is precisely why removal in a doubly linked list needs both `x->prev->next = x->next;` **and** `x->next->prev = x->prev;`. Doing one and not the other leaves a list that passes every forward test you would think to write. Checking a diagram is mechanical: follow the `next` arrows and the `prev` arrows separately and confirm they visit the same nodes in opposite orders."
---

Two of these are consistent doubly linked lists. **One is not.** Select the inconsistent one.
