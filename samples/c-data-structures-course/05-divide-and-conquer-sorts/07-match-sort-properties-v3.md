---
id: m05-match-sort-properties-v3
title: Match each sort to its best case - variation 3
kind: matching
points: 1
tags: [module-05, theory]
pairs:
  - left: "Merge sort"
    right: "$O(n \\log n)$ - identical to its worst case, since the split ignores the values"
  - left: "Quick sort"
    right: "$O(n \\log n)$ - every pivot splits its piece roughly in half"
  - left: "Insertion sort"
    right: "$O(n)$ - already sorted, so each element compares once and stays put"
  - left: "Selection sort"
    right: "$O(n^2)$ - its best case is no cheaper than its worst"
distractors: ["$O(1)$ - it recognizes sorted input and returns immediately", "$O(\\log n)$ - most elements are never examined"]
feedback:
  general: "Best cases separate these four more sharply than worst cases do. Insertion sort is the standout: on already-sorted input each element is compared once with its predecessor, found to be in order, and left alone - a single pass, $O(n)$. That is why it is the algorithm of choice for nearly-sorted data and for the small subarrays inside a real library sort. Selection sort is the opposite extreme and the one people get wrong: its best case is no cheaper than its worst, because finding the minimum requires looking at every remaining element regardless of what they are, so it is $O(n^2)$ even on perfectly sorted input. Merge sort's best case equals its worst case, which is precisely its selling point - the split is positional and never consults the data, so nothing about the input can make it faster or slower. Quick sort achieves $O(n \\log n)$ when the pivots happen to split evenly. The two unused options are impossible for a comparison sort: you cannot conclude an array is sorted without at least one full pass, and you cannot sort elements you never look at."
---

Match each sort to its **best-case** behavior and the input that produces it. Not every option is used.
