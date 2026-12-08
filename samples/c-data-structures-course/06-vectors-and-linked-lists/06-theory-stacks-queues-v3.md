---
id: m06-theory-stacks-queues-v3
title: Stacks and queues - variation 3
kind: multiple_select
points: 1
tags: [module-06, theory]
choices:
  - text: "Pushing 1, 2, 3 onto a stack and popping three times gives 3, 2, 1."
    correct: true
  - text: "Enqueuing 1, 2, 3 into a queue and dequeuing three times gives 1, 2, 3."
    correct: true
  - text: "A queue built on a singly linked list needs a **tail** pointer to enqueue in $O(1)$."
    correct: true
  - text: "A stack must be built on a linked list; a vector cannot provide LIFO behavior."
  - text: "In a circular buffer, front and back indices being equal always means the queue is full."
feedback:
  general: "The pop order 3, 2, 1 and the dequeue order 1, 2, 3 are the definitions in their most concrete form, and they are worth being able to produce without hesitation: a stack reverses (LIFO), a queue preserves (FIFO). The tail pointer follows from the list's asymmetry - to add at the back without walking the whole list you must already hold a pointer to it, and dequeuing happens at the head where removal is $O(1)$ anyway. A stack does **not** have to be built on a linked list, and the reason matters: a stack works perfectly well on a vector, pushing and popping at the **back**, where a vector is cheap - amortized $O(1)$ for push, and genuinely $O(1)$ for pop since nothing shifts. It is the *queue* a plain vector struggles with, because it needs both ends. Reading front == back as 'full' is the classic circular-buffer trap: it is ambiguous, since it happens both when the buffer is completely empty and when it is completely full. Implementations resolve it by keeping a separate count, or by deliberately leaving one slot unused so that full and empty are distinguishable. Choosing not to handle it is how a queue silently starts overwriting its own contents."
---

Select **every** true statement.
