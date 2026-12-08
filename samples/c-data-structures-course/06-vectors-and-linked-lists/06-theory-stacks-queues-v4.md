---
id: m06-theory-stacks-queues-v4
title: Stacks and queues - variation 4
kind: multiple_select
points: 1
tags: [module-06, theory]
choices:
  - text: "Undo history and matching brackets are natural uses for a stack."
    correct: true
  - text: "A print spooler and a breadth-first traversal are natural uses for a queue."
    correct: true
  - text: "Both are **abstract data types**: they specify the operations, not the storage."
    correct: true
  - text: "A stack offers $O(1)$ access to its middle element, since it is built on a vector."
  - text: "Removing from the front of a plain vector is $O(1)$, so a vector-backed queue is efficient."
feedback:
  general: "The applications are the fastest way to tell the two apart. A stack fits anything where the most recent thing matters most: undo history returns your last action first, and bracket matching pops the most recently opened bracket to check it against the one now closing. A queue fits anything that should be fair to arrival order: print jobs run in the order submitted, and breadth-first search visits nodes in the order discovered - which is exactly why BFS finds shortest paths in Module 10 while a stack-based DFS does not. Calling them **abstract data types** is the framing that ties it together: 'stack' names a contract - push, pop, peek, is_empty - and says nothing about whether a vector or a linked list is underneath, which is why the same interface can have several implementations with different performance. The two false statements: a stack deliberately offers **no** access to its middle at all, and restricting the interface that way is the point rather than a limitation. And removing from the front of a plain vector is $O(n)$, because every remaining element shifts down - which is precisely the problem the circular buffer exists to solve."
---

Select **every** true statement.
