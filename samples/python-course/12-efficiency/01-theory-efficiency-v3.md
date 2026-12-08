---
id: m12-theory-efficiency-v3
title: Efficiency & Big-O (concepts)
kind: multiple_select
points: 1
tags: [module-12, theory]
choices:
  - text: "Big-O notation is concerned with how runtime scales as input size grows, not with the exact running time on one particular input."
    correct: true
  - text: "Merge sort and linear search have the same worst-case Big-O classification, since both algorithms may eventually look at every element."
  - text: "Linear search does not require its input list to be sorted, since it checks each element in order until it finds a match or reaches the end."
    correct: true
  - text: "An algorithm that takes exactly 5 steps no matter the input size is classified as $O(n)$, since 5 is a constant multiple of $n$."
  - text: "Counting computational steps (rather than measuring wall-clock time) lets us compare two algorithms independent of the hardware they run on."
    correct: true
feedback:
  general: "Big-O describes how runtime scales as $n$ grows large, not the exact number of steps for one specific input. Merge sort is $O(n \\log n)$ while linear search is $O(n)$ - 'eventually looking at every element' isn't enough to put two algorithms in the same class, since merge sort also does $O(\\log n)$ levels of splitting and merging work. Linear search only needs to check elements in order until it finds a match (or reaches the end), so it works correctly on an unsorted list - unlike binary search. An algorithm that always takes exactly 5 steps regardless of $n$ is constant time, $O(1)$, not $O(n)$. Finally, we count abstract steps rather than wall-clock time because wall-clock time depends on hardware and coding style we don't control."
---

Select **all** statements that are true about algorithmic efficiency and Big-O notation.
