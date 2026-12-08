---
id: m07-theory-priority-queue-v4
title: Priority queues - variation 4
kind: multiple_select
points: 1
tags: [module-07, theory]
choices:
  - text: "Because a heap is complete, it can be stored in an array with no pointers and no gaps."
    correct: true
  - text: "A heap's height is always about $\\log_2 n$, which is what bounds insert and remove."
    correct: true
  - text: "Finding an arbitrary value in a heap is $O(\\log n)$, the same as in a balanced BST."
  - text: "A priority queue is an abstract data type; a heap is one way of implementing it."
    correct: true
feedback:
  general: "The distinction between an abstract data type and its implementation is the one worth being precise about. 'Priority queue' names a **contract** - insert, peek at the highest priority, remove it - and says nothing about the implementation. A heap is the usual choice, but a sorted array, an unsorted array and a balanced BST all satisfy the same interface with different costs. Completeness is what makes the heap implementation so economical: because the tree is filled level by level with no gaps, it packs into an array where the children of index $i$ are at $2i+1$ and $2i+2$, so there are no node structs, no `malloc` per element and excellent cache behavior. Completeness also forces the height to be about $\\log_2 n$ - unlike a plain BST, a heap **cannot** degenerate into a chain, which is why its $O(\\log n)$ is a guarantee rather than a hope. The false statement is the heap's real limitation: it is only **partially** ordered. A parent outranks its children, but siblings are unrelated, so there is no way to decide which subtree to search and finding an arbitrary value means scanning - $O(n)$. A heap answers one question quickly, and that question is only ever 'what is at the top?'"
---

Select **every** true statement.
