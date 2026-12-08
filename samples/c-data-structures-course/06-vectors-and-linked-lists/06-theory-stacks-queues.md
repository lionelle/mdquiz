---
id: m06-theory-stacks-queues
title: Stacks and queues
kind: multiple_select
points: 1
tags: [module-06, theory]
choices:
  - text: "A stack is LIFO - the last item pushed is the first popped."
    correct: true
  - text: "A queue is FIFO - items leave in the order they arrived."
    correct: true
  - text: "A stack built on a linked list can push and pop in $O(1)$ by working at the head."
    correct: true
  - text: "A stack built on a vector has $O(1)$ amortized push, because the vector occasionally has to double."
    correct: true
  - text: "A queue built on a plain vector can add and remove at both ends in $O(1)$."
feedback:
  general: "A stack and a queue are defined by *where* you are allowed to touch them, not by what stores them. Stacks are last-in-first-out and only ever act at one end, which is why both a vector (push and pop at the back) and a linked list (push and pop at the head) give $O(1)$ - amortized in the vector's case, because a full vector must double and copy. A queue is first-in-first-out and therefore needs both ends, and that is where a plain vector struggles: removing from the front shifts every remaining element down, which is $O(n)$. That is the whole reason the module builds a **circular** queue, which keeps front and back indices and wraps them around so neither end costs a shift. A linked list with head and tail pointers solves the same problem a different way."
---

Select **every** true statement.
