---
id: m04-match-sort-best-case
title: Match each sort to its best case on an already-sorted array
kind: matching
points: 1
tags: [module-04, theory]
pairs:
  - left: "Insertion sort"
    right: "$O(n)$ - one comparison per element, nothing moves"
  - left: "Bubble sort (with a swapped flag)"
    right: "$O(n)$ - one pass, no swaps, so it stops early"
  - left: "Selection sort"
    right: "$O(n^2)$ - still scans the whole remainder every pass"
distractors: ["$O(\\log n)$ - it can skip most of the array", "$O(1)$ - it detects sorted input immediately"]
feedback:
  general: "All three are $O(n^2)$ in the worst case, but they behave very differently when the data is already in order. Insertion sort compares each element with the one before it, finds it is already larger, and moves on - a single pass, $O(n)$. Bubble sort with a swapped flag makes one full pass, records that nothing swapped, and stops - also $O(n)$. Selection sort cannot take advantage of anything: to know which element is smallest it has to look at all of them, every pass, so it stays $O(n^2)$ no matter how the input is arranged. This is why insertion sort is the one worth reaching for on small or nearly-sorted data. The two unused options describe things no comparison sort can do here: you cannot skip elements you have not looked at, and you cannot detect sortedness without at least one full pass."
---

Match each sort to how it behaves when the input is **already sorted**. Not every option is used.
