---
id: m05-theory-merge-vs-quick-v4
title: Merge sort compared to quick sort - variation 4
kind: multiple_select
points: 1
tags: [module-05, theory]
choices:
  - text: "Both are divide-and-conquer algorithms: they split the problem, solve the pieces, and combine."
    correct: true
  - text: "Quick sort is unstable because partitioning swaps elements over long distances."
    correct: true
  - text: "Merge sort is the safer choice when a predictable worst case matters more than raw speed."
    correct: true
  - text: "Quick sort's recursion is $\\log n$ deep regardless of how the pivots happen to fall."
  - text: "Merge sort compares elements only at the bottom level, where the pieces are single elements."
feedback:
  general: "Both algorithms follow the same three-step shape - divide, conquer, combine - and it is only *where the intelligence sits* that differs: quick sort puts it in the divide step (partitioning does the real work) and merge sort puts it in the combine step (merging does). Quick sort's instability follows directly from how it partitions: elements are swapped across long distances, and a long-distance swap can lift one value clean over an equal one. And merge sort is the choice when predictability matters - real-time systems, or anywhere a worst case is a contractual limit rather than a curiosity - because $O(n \\log n)$ is a guarantee rather than an average. The two false statements are worth being precise about. Quick sort's depth is **not** guaranteed: balanced pivots give $\\log n$ levels, but pivots that land at an end give $n$, and that gap is exactly the difference between its $O(n \\log n)$ average and its $O(n^2)$ worst case. Depth is the thing pivot choice controls, which is why selecting the pivot is the interesting part of the algorithm. And merge sort compares at **every** level, not just the bottom: each merge compares the front elements of two runs. The bottom level is the one place it does *no* comparing, since a single element is sorted by definition."
---

Select **every** true statement.
