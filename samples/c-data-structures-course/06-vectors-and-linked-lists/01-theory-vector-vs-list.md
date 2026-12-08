---
id: m06-theory-vector-vs-list
title: Vector compared to linked list
kind: multiple_select
points: 1
tags: [module-06, theory]
choices:
  - text: "A vector gives $O(1)$ access to any element by index; a linked list does not."
    correct: true
  - text: "Adding to the front of a vector is $O(n)$ because every existing element shifts."
    correct: true
  - text: "A singly linked list with a **tail** pointer can add to the back in $O(1)$."
    correct: true
  - text: "A linked list uses more memory per element, because each node stores a pointer as well as data."
    correct: true
  - text: "A linked list gives $O(1)$ access to the element at index 500."
feedback:
  general: "The trade is random access against cheap insertion. A vector is one contiguous block, so element $i$ sits at a fixed offset from the start and can be reached in constant time - but that same contiguity means inserting at the front has to shift everything along, which is $O(n)$. A linked list stores each element in its own node with a pointer to the next, so splicing a node in costs nothing structurally, and keeping a tail pointer means appending is $O(1)$ too. What you give up is exactly the vector's strength: to reach index 500 there is no arithmetic available, you must follow 500 pointers, so it is $O(n)$. The extra pointer in every node is also real memory overhead, and the nodes are scattered rather than contiguous."
---

Select **every** true statement.
