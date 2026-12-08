---
id: m05-match-sort-properties
title: Match each sort to its worst case
kind: matching
points: 1
tags: [module-05, theory]
pairs:
  - left: "Merge sort"
    right: "$O(n \\log n)$ - the split is positional, so no input is bad"
  - left: "Quick sort"
    right: "$O(n^2)$ - a pivot that lands at an end every time"
  - left: "Insertion sort"
    right: "$O(n^2)$ - reversed input, every element moves the whole way"
  - left: "Selection sort"
    right: "$O(n^2)$ - always, because it never gets to stop early"
distractors: ["$O(n)$ - a single pass is always enough", "$O(\\log n)$ - most elements are never examined"]
feedback:
  general: "Three of these are quadratic in the worst case but for different reasons, and the reason is the interesting part. Merge sort is the exception: it splits down the middle by position, never looking at the values, so every input costs the same $O(n \\log n)$. Quick sort looks like merge sort until the pivot goes wrong - if every pivot lands at an end, each pass removes only one element and the recursion becomes $n$ deep instead of $\\log n$ deep. Insertion sort hits its worst case on reversed input, where each new element has to be carried past everything already placed. Selection sort has no best or worst case at all: it scans the entire unsorted remainder every pass no matter what, so it is $O(n^2)$ even on sorted input. The two unused options describe impossibilities for a comparison sort - you cannot sort in one pass, and you cannot sort elements you never look at."
---

Match each sort to its worst-case behavior and the input that causes it. Not every option is used.
