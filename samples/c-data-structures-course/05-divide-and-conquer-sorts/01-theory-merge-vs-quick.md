---
id: m05-theory-merge-vs-quick
title: Merge sort compared to quick sort
kind: multiple_select
points: 1
tags: [module-05, theory]
choices:
  - text: "Merge sort is $O(n \\log n)$ in the best, average **and** worst case."
    correct: true
  - text: "Merge sort is stable; quick sort is not."
    correct: true
  - text: "Merge sort is out-of-place, needing $O(n)$ extra space."
    correct: true
  - text: "Quick sort's worst case is $O(n^2)$, and which input triggers it depends on how the pivot is chosen."
    correct: true
  - text: "Quick sort is always faster than merge sort because it is in-place."
feedback:
  general: "These two are the standard trade-off. Merge sort is **predictable**: it always splits in half, so the recursion depth is always $\\log n$ and the runtime is $O(n \\log n)$ whatever the input looks like. It pays for that with memory - merging needs somewhere to put the result, so it is out-of-place with $O(n)$ extra space - and it earns stability, because when two values tie the merge can take from the left half first. Quick sort partitions around a pivot instead. When the pivot splits the data evenly it is $O(n \\log n)$ and very fast in practice, but a badly chosen pivot on unlucky input degenerates to $O(n^2)$, which is why pivot selection is the interesting part of the algorithm. It is also unstable, because partitioning swaps elements over long distances. So 'always faster' is wrong on two counts: the worst cases differ, and quick sort's advantage is a constant-factor and memory advantage, not a growth-rate one."
---

Select **every** true statement.
