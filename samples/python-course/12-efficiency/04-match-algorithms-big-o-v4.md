---
id: m12-match-algorithms-big-o-v4
title: Match algorithms to their Big-O
kind: matching
points: 1
tags: [module-12, big-o]
pairs:
  - left: "Accessing a list element by its index (like items[3])"
    right: "O(1)"
  - left: "Linear search through an unsorted list"
    right: "O(n)"
  - left: "Merge sort"
    right: "O(n log n)"
  - left: "Bubble sort"
    right: "O(n^2)"
distractors: ["O(log n)", "O(n^3)"]
feedback:
  general: "Accessing a list element by its index takes the same constant time no matter how long the list is, so O(1). Linear search may have to check every element, so it's O(n). Merge sort splits the list in half at each of O(log n) levels and merges each level in O(n) time, giving O(n log n). Bubble sort (like selection sort and insertion sort) repeatedly compares adjacent pairs across the whole list, giving O(n^2)."
---

Match each algorithm to its worst-case runtime.
