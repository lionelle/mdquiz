---
id: m08-match-structure-choice-v4
title: Match each structure to its lookup cost - variation 4
kind: matching
points: 1
tags: [module-08, theory]
pairs:
  - left: "Hash table, good hash, average case"
    right: "$O(1)$"
  - left: "Hash table, every key colliding"
    right: "$O(n)$, a chain walked from the front"
  - left: "Balanced binary search tree"
    right: "$O(\\log n)$, guaranteed rather than average"
  - left: "Sorted array with binary search"
    right: "$O(\\log n)$, and cheaper in practice thanks to contiguous memory"
  - left: "Unsorted array"
    right: "$O(n)$, a linear scan with no way to skip anything"
distractors: ["$O(n \\log n)$", "$O(n^2)$"]
feedback:
  general: "Lining the lookup costs up side by side is the clearest way to see what a hash table is actually buying. Its $O(1)$ is an **average** that assumes a good hash and a controlled load factor; when every key collides the table degenerates into a single chain and lookup is $O(n)$, no better than an unsorted array and with more memory spent. A balanced BST's $O(\\log n)$ is weaker on paper but it is a **guarantee**, which is the trade worth naming: predictable versus usually-faster. The sorted array is the interesting entry, because it matches the BST's $O(\\log n)$ and generally beats it in wall-clock time - the elements are contiguous, so binary search is cache-friendly in a way that chasing tree pointers is not. What the array gives up is insertion, which costs $O(n)$ of shifting, so it suits data that is built once and then queried. The two unused options are real complexity classes but no lookup here is that slow: $O(n \\log n)$ is a sorting cost, not a lookup cost."
---

Match each structure and scenario to the cost of a single lookup. Not every option is used.
