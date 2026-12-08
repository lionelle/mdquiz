---
id: m05-theory-merge-vs-quick-v2
title: Merge sort compared to quick sort - variation 2
kind: multiple_select
points: 1
tags: [module-05, theory]
choices:
  - text: "Merge sort's recursion depth depends on how disordered the input is."
  - text: "Quick sort does its work **before** the recursive calls; merge sort does its work after them."
    correct: true
  - text: "Quick sort needs $O(n)$ extra memory for the same reason merge sort does."
  - text: "Choosing the pivot at random makes quick sort's worst case unlikely rather than impossible."
    correct: true
  - text: "Merge sort's merge takes from the **left** half whenever two values tie, which is what makes it stable."
    correct: true
feedback:
  general: "The cleanest way to hold these two apart is *when* each does its real work. Quick sort partitions first and then recurses on the two sides, which are already correctly placed relative to each other - so once the recursion finishes there is nothing left to do. Merge sort recurses first on two arbitrary halves and then merges, so all its work happens on the way back up. That single difference explains most of the rest. Randomizing the pivot is the standard defense against the $O(n^2)$ case, and the precise claim matters: the worst case is still *possible* - random choices can be unlucky - but no particular input triggers it reliably, which is what stops an adversary or an already-sorted file from being pathological. And merge sort's stability comes from one specific decision inside the merge: when the two front values are equal it takes from the **left** half, so equal elements keep their original relative order. Note that this is a property of the comparison, not of the scratch array - the buffer makes the merge convenient, but it is the tie-break that makes it stable. The two false statements: merge sort splits **positionally**, always down the middle, so its depth is $\\log n$ for every input regardless of order. And quick sort partitions **in place** by swapping - its extra cost is stack frames for the recursion, $O(\\log n)$ when balanced, not a second copy of the array."
---

Select **every** true statement.
