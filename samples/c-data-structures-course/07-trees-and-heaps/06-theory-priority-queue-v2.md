---
id: m07-theory-priority-queue-v2
title: Priority queues - variation 2
kind: multiple_select
points: 1
tags: [module-07, theory]
choices:
  - text: "Reading the highest-priority item **without removing it** is $O(1)$ in a heap."
    correct: true
  - text: "Inserting sifts the new value **up** from the bottom; removing the top sifts a value **down** from the root."
    correct: true
  - text: "Backed by an **unsorted** array, insert is $O(1)$ but removing the top is $O(n)$."
    correct: true
  - text: "A heap keeps all its values in sorted order, so an in-order traversal of one is sorted."
feedback:
  general: "The heap's whole design is that the item you want next is already at the root, so peeking costs a single array read - $O(1)$ - and only *removing* it requires work. The two sift directions are worth keeping straight: a new value is appended at the end of the array and sifted **up** while it outranks its parent, whereas removing the root moves the last element into position 0 and sifts it **down** while a child outranks it. Each touches one node per level, hence $O(\\log n)$. The unsorted array is the instructive alternative: appending is trivially $O(1)$, but finding the maximum means scanning everything, so removal is $O(n)$ - the exact opposite trade from a sorted array, where insertion costs $O(n)$ and removal is cheap. The heap sits between them, paying $O(\\log n)$ for both, which is why it wins when you do a lot of each. The false statement is the important one: a heap is **not** a search tree and is only partially ordered. A parent outranks its children, but siblings have no defined relationship at all, so an in-order traversal of a heap produces no meaningful order - and searching a heap for an arbitrary value is $O(n)$, not $O(\\log n)$."
---

Select **every** true statement.
