---
id: m12-match-algorithms-big-o
title: Match algorithms to their Big-O
kind: matching
points: 1
tags: [module-12, big-o]
pairs:
  - left: "Linear search through an unsorted list"
    right: "O(n)"
  - left: "Binary search through a sorted list"
    right: "O(log n)"
  - left: "Selection sort"
    right: "O(n^2)"
  - left: "Merge sort"
    right: "O(n log n)"
distractors: ["O(1)", "O(n^3)"]
feedback:
  general: "Linear search may have to check every element, so it's O(n). Binary search discards half the remaining range at each step, giving O(log n). Selection sort (like bubble sort and insertion sort) compares pairs of elements with a nested loop over the whole list, giving O(n^2). Merge sort splits the list in half at each of O(log n) levels and merges each level in O(n) time, giving O(n log n)."
---

Match each algorithm to its worst-case runtime.
