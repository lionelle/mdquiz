---
id: m04-ordering-growth-classes-v3
title: Order the growth classes - variation 3
kind: ordering
points: 1
tags: [module-04, theory]
items:
  - "Reading `arr[i]` at a known index"
  - "Binary search on a sorted array"
  - "One pass over the whole array"
  - "Bubble sort"
  - "Three nested loops, each running to n"
feedback:
  general: "Ordered by how fast the cost grows with $n$, slowest first - the same ladder as the growth classes, attached to the operations that sit on each rung. Reading `arr[i]` is $O(1)$: the address is one multiply and one add away, and that does not change with the array's size. Binary search is $O(\\log n)$, discarding half the remaining range each step. A single pass is $O(n)$. Bubble sort is $O(n^2)$, the nested-loop shape, and three nested loops is $O(n^3)$ - each extra level of nesting multiplies by another $n$. The practical point of this ordering is that the gaps are not evenly spaced. Moving from bubble sort to merge sort is the difference between a program that finishes and one that does not, at input sizes you will actually meet; moving from merge sort to a single pass is usually not worth restructuring your code for."
---

Put these operations in order, from the one whose cost grows **slowest** with the size of the input to the one that grows **fastest**.
