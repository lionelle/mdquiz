---
id: m12-theory-efficiency-v2
title: Efficiency & Big-O (concepts)
kind: multiple_select
points: 1
tags: [module-12, theory]
choices:
  - text: "Big-O notation focuses on how the number of computational steps grows as $n$ gets large, ignoring constant factors and lower-order terms."
    correct: true
  - text: "If algorithm A has a better (smaller) Big-O classification than algorithm B, then A is guaranteed to run faster than B on every input, no matter how small."
  - text: "Selection sort's nested loops compare pairs of elements across the whole list, giving it a quadratic, $O(n^2)$, worst-case runtime."
    correct: true
  - text: "Because binary search is $O(\\log n)$, doubling the size of the input roughly doubles the number of comparisons it needs."
  - text: "Two algorithms can share the same Big-O classification while still differing significantly in real-world speed, due to differing constant factors."
    correct: true
feedback:
  general: "Big-O describes how the step count grows as $n$ increases, stripping away constant factors and lower-order terms - that's why it's useful for comparing algorithms independent of hardware. A better Big-O classification only wins out for large enough $n$; for small inputs, constant factors can make a 'worse' algorithm faster in practice. Selection sort's nested loop over pairs of elements gives it $O(n^2)$. Because binary search is $O(\\log n)$, doubling $n$ only adds about one more comparison, not double the comparisons. Finally, Big-O only classifies growth rate, so two algorithms in the same class can still have very different constant-factor performance."
---

Select **all** statements that are true about algorithmic efficiency and Big-O notation.
