---
id: m12-match-algorithms-big-o-v2
title: Match algorithms to their Big-O
kind: matching
points: 1
tags: [module-12, big-o]
pairs:
  - left: "Accessing an element of an array by its index"
    right: "O(1)"
  - left: "Linear search through an unsorted list"
    right: "O(n)"
  - left: "Insertion sort"
    right: "O(n^2)"
  - left: "Merge sort"
    right: "O(n log n)"
distractors: ["O(log n)", "O(n^3)"]
feedback:
  general: "Array indexing computes a memory address directly from the index, taking the same small number of steps regardless of array size, so it's O(1). Linear search may have to check every element, so it's O(n). Insertion sort (like bubble sort and selection sort) compares and shifts elements with a nested loop over the list, giving O(n^2). Merge sort splits the list in half at each of O(log n) levels and merges each level in O(n) time, giving O(n log n)."
---

Match each algorithm to its worst-case runtime.
