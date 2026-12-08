---
id: m08-match-structure-choice
title: Pick the structure for the job
kind: matching
points: 1
tags: [module-08, theory]
pairs:
  - left: "Look up a user by exact username, millions of times"
    right: "Hash table - $O(1)$ average, order does not matter"
  - left: "Print every record in sorted order"
    right: "Binary search tree - in-order traversal is already sorted"
  - left: "Always process the highest-priority job next"
    right: "Heap - the maximum is at the root"
  - left: "Add and remove only at the front, constantly"
    right: "Linked list - $O(1)$ at the head, no shifting"
  - left: "Read element 4000 by index, constantly"
    right: "Vector - address arithmetic gives $O(1)$"
distractors: ["Bubble sort - stable and in-place", "Adjacency matrix - constant-time edge lookup"]
feedback:
  general: "Every structure in this course is a trade, and the right question is always which operation you do most. Hash tables win on exact-match lookup and give up ordering entirely. BSTs are slower for lookup but keep the data sorted for free, so an in-order traversal costs nothing extra. Heaps do not sort at all - they only guarantee the extreme is at the root, which is precisely enough for a priority queue and cheaper than maintaining full order. Linked lists trade indexing away for cheap insertion at the ends. Vectors do the reverse. Notice that no single structure wins all five rows: that is the actual lesson of the data structures half of this course, and the reason Project 02 measures them against each other rather than declaring a winner."
---

Match each requirement to the structure that fits it best. Not every option is used.
