---
id: m12-theory-efficiency-v4
title: Efficiency & Big-O (concepts)
kind: multiple_select
points: 1
tags: [module-12, theory]
choices:
  - text: "Merge sort's $O(n \\log n)$ runtime comes from doing $O(\\log n)$ levels of splitting, with $O(n)$ total work merging at each level."
    correct: true
  - text: "A hash table lookup is always $O(1)$, even in the worst case, regardless of how many items hash to the same slot."
  - text: "Big-O notation describes an upper bound on an algorithm's growth rate as $n$ increases; it does not promise that the algorithm actually takes that long on every single input."
    correct: true
  - text: "Since selection sort and merge sort are both sorting algorithms, they must have the same Big-O worst-case runtime."
  - text: "Binary search's requirement that the list be sorted is what allows it to safely eliminate half of the remaining candidates at each step."
    correct: true
feedback:
  general: "Merge sort splits the list into halves across $O(\\log n)$ levels and does $O(n)$ work merging at each level, multiplying out to $O(n \\log n)$. A hash table lookup is $O(1)$ only on average; in the worst case (many keys colliding into the same slot) it can degrade toward $O(n)$. Big-O is an upper bound on growth rate - it doesn't claim every single input takes exactly that long, just that runtime won't grow faster than that as $n$ increases. Being sorting algorithms doesn't put selection sort and merge sort in the same class: selection sort is $O(n^2)$ while merge sort is $O(n \\log n)$. And binary search only works because the list is sorted - that's precisely what lets it safely discard half the remaining range at each step."
---

Select **all** statements that are true about algorithmic efficiency and Big-O notation.
