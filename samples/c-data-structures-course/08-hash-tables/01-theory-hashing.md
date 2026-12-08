---
id: m08-theory-hashing
title: What a hash table trades away
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "$O(1)$ lookup assumes a good hash function and few collisions - it is the average case, not a guarantee."
    correct: true
  - text: "A collision is two different keys hashing to the same bucket."
    correct: true
  - text: "Chaining stores a list (or tree) at each bucket so colliding keys can coexist."
    correct: true
  - text: "If every key collides, lookup degrades to $O(n)$."
    correct: true
  - text: "A hash table keeps its keys in sorted order."
feedback:
  general: "Perfect $O(1)$ lookup would need a perfect hash and unlimited space - hash any key to its own unique slot and read it directly. Neither holds in practice: the table is finite, so distinct keys inevitably map to the same bucket, and that is a collision. Chaining is the standard answer, hanging a list at each bucket so several keys can share it; lookup then hashes to the bucket and searches the short chain. The costs follow directly. With a good hash the chains stay short and lookup is $O(1)$ on average; with a bad hash that funnels everything into one bucket the chain becomes the whole dataset and lookup is $O(n)$ - a hash table degraded into a linked list. Sorted order is the property a hash table gives up entirely: hashing deliberately scatters keys, so there is no order to iterate in. When you need sorted order, that is what a BST is for."
---

Select **every** true statement.
