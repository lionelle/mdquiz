---
id: m12-match-algorithms-big-o-v3
title: Match algorithms to their Big-O
kind: matching
points: 1
tags: [module-12, big-o]
pairs:
  - left: "Multiplying two n-by-n matrices with the naive triple nested loop"
    right: "O(n^3)"
  - left: "Binary search through a sorted list"
    right: "O(log n)"
  - left: "Printing every element of a list once"
    right: "O(n)"
  - left: "Selection sort"
    right: "O(n^2)"
distractors: ["O(1)", "O(n log n)"]
feedback:
  general: "Naive matrix multiplication uses three nested loops over n, giving O(n^3). Binary search discards half of the remaining range at each step, giving O(log n). Printing every element requires visiting each of the n elements exactly once, giving O(n). Selection sort's nested loop over the whole list to find the next-smallest element on each pass gives O(n^2)."
---

Match each algorithm to its worst-case runtime.
