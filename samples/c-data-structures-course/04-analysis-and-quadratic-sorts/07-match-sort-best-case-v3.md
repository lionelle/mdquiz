---
id: m04-match-sort-best-case-v3
title: Match each sort to its behavior on all-identical input - variation 3
kind: matching
points: 1
tags: [module-04, theory]
pairs:
  - left: "Insertion sort"
    right: "$O(n)$ - the shift loop stops at once, since nothing is *strictly* greater"
  - left: "Bubble sort (with a swapped flag)"
    right: "$O(n)$ - the first pass finds no strictly out-of-order pair, so it stops after one"
  - left: "Selection sort"
    right: "$O(n^2)$ - still scans the whole remainder on every pass"
distractors: ["$O(n \\log n)$ - it groups the duplicates as it goes", "$O(1)$ - all-equal input needs no work at all"]
feedback:
  general: "An array where every value is the same behaves exactly like an already-sorted array, and the reason is one character wide. Both insertion and bubble sort test for a **strictly** out-of-order pair - `arr[j] > arr[j+1]`, or `arr[j] > key` - and with all values equal that comparison is never true. Insertion sort's inner `while` therefore exits immediately for every element, and bubble sort's first pass performs no swaps at all, so the `swapped` flag stays false and it stops. Both come in at $O(n)$. That is the same mechanism that makes these two sorts **stable**, which is worth noticing: the strict comparison is doing double duty, giving both the cheap best case and the guarantee that equal elements are never exchanged. Selection sort is unaffected, as always - it must scan the entire remainder to find a minimum, whatever the values are, so it stays $O(n^2)$. The two unused options are impossible: no comparison sort can recognize all-equal input without comparing, and even confirming it takes at least one full pass, so $O(1)$ is out of reach."
---

Match each sort to how it behaves when **every value in the array is identical**. Not every option is used.
