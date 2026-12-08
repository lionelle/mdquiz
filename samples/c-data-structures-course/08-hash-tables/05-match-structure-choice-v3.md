---
id: m08-match-structure-choice-v3
title: Match each structure to what it gives up - variation 3
kind: matching
points: 1
tags: [module-08, theory]
pairs:
  - left: "Hash table"
    right: "Gives up all ordering, and any worst-case guarantee"
  - left: "Vector"
    right: "Gives up cheap insertion anywhere but the end"
  - left: "Singly linked list"
    right: "Gives up indexed access and the ability to move backwards"
  - left: "Heap"
    right: "Gives up knowing anything about the order of the values below the root"
distractors: ["Gives up the ability to store duplicate values", "Gives up constant-time access to its first element"]
feedback:
  general: "Turning each structure around and asking what it **sacrificed** is often more revealing than listing what it does well, because the sacrifice is what tells you when not to use it. A hash table scatters keys to buy $O(1)$ average lookup, so ordering is gone entirely and the worst case is $O(n)$ - which matters if you need a guarantee rather than an average. A vector's contiguity buys $O(1)$ indexing and pays for it with $O(n)$ insertion anywhere but the back. A singly linked list buys $O(1)$ splicing and gives up both indexing and reverse traversal, which is exactly why removing its last node is $O(n)$. A heap buys a cheap maximum and gives up everything else about the ordering: siblings have no defined relationship, so searching a heap for an arbitrary value is $O(n)$. The two unused options are things none of these structures actually give up - all of them can hold duplicates if you let them, and all four give constant-time access to their first element or root."
---

Match each structure to the capability it sacrifices. Not every option is used.
