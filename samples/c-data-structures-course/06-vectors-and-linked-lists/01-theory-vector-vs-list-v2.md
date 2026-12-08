---
id: m06-theory-vector-vs-list-v2
title: Vector compared to linked list - variation 2
kind: multiple_select
points: 1
tags: [module-06, theory]
choices:
  - text: "Removing from the front of a linked list is $O(1)$; from a vector it is $O(n)$."
    correct: true
  - text: "A vector's elements are contiguous, so iterating one is friendlier to the CPU cache than walking a list."
    correct: true
  - text: "Searching an unsorted vector for a value is $O(1)$, because indexing is $O(1)$."
  - text: "Inserting into the middle of a linked list is $O(1)$ **once you already hold a pointer to the node before it**."
    correct: true
  - text: "A linked list needs to know its total length before you can add to it."
feedback:
  general: "Removing from the front is the mirror of inserting there: a linked list just moves `head` and frees one node, while a vector must shift every remaining element down a slot. Contiguity is the vector's other, less obvious advantage - the elements sit next to each other in memory, so the CPU's cache prefetches them and a scan runs considerably faster than walking a list of scattered nodes, even though both are $O(n)$. That is a constant-factor difference Big-O deliberately ignores, and it is large enough to matter in practice. The qualification on mid-list insertion is the one to read carefully: it is $O(1)$ **only** given a pointer to the preceding node. Finding that node from the head is $O(n)$, so 'insert into the middle' as a whole operation is $O(n)$ - the cheap part is the splicing, not the searching. The two false statements: indexing is $O(1)$ but **searching** an unsorted vector still means examining elements until you find a match, which is $O(n)$; indexing tells you where slot 500 is, not which slot holds the value you want. And a linked list has no fixed size at all - growing it is exactly one `malloc` and a pointer assignment, which is its other selling point."
---

Select **every** true statement.
