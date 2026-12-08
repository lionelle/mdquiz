---
id: m05-theory-merge-vs-quick-v3
title: Merge sort compared to quick sort - variation 3
kind: multiple_select
points: 1
tags: [module-05, theory]
choices:
  - text: "Taking the first element as the pivot makes already-sorted input the worst case."
    correct: true
  - text: "Merge sort is $O(n \\log n)$ in the best, average **and** worst case."
    correct: true
  - text: "Quick sort's average case is $O(n \\log n)$."
    correct: true
  - text: "Because quick sort can be $O(n^2)$, it is a worse choice than merge sort in every situation."
  - text: "Merge sort's worst case is $O(n^2)$ when the two halves are very different in size."
feedback:
  general: "The first-element pivot on sorted input is the classic failure, and it is worth being able to reconstruct rather than just recall: if the array is already in order, the first element is the smallest, so partitioning puts *nothing* on its left and everything on its right. Each pass removes exactly one element, the recursion is $n$ deep instead of $\\log n$ deep, and the cost is $O(n^2)$ - on the input you would most expect to be easy. Merge sort has no such case, because it splits by position rather than by value. Quick sort's average is $O(n \\log n)$, and in practice its constant factors are small enough that it often beats merge sort outright, which is exactly why quick sort is **not** the worse choice in every situation: that verdict ignores that quick sort is in-place and cache-friendly, and that a randomized pivot makes the bad case a lottery rather than a property of the data. Merge sort has no $O(n^2)$ case from unbalanced halves - its halves cannot be very different in size, because it chooses the midpoint itself rather than letting the data choose. The most an odd length produces is a difference of one."
---

Select **every** true statement.
