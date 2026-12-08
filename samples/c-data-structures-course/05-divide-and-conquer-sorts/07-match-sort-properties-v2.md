---
id: m05-match-sort-properties-v2
title: Match each sort to its extra memory - variation 2
kind: matching
points: 1
tags: [module-05, theory]
pairs:
  - left: "Merge sort"
    right: "$O(n)$ - a second array to merge into"
  - left: "Quick sort"
    right: "No second copy of the data - it partitions in place, and only the recursion uses stack"
  - left: "Insertion sort"
    right: "$O(1)$ - one temporary variable, and it shifts within the array"
  - left: "Selection sort"
    right: "$O(1)$ - one temporary variable, for the swap"
distractors: ["$O(n^2)$ - a copy is kept for every pass", "$O(n \\log n)$ - one array per level of recursion"]
feedback:
  general: "Space is the axis on which merge sort loses, and it is the price of everything it gains. Merging two sorted runs cannot easily be done in place, so it writes into a second array of the same size - $O(n)$ extra, which is why it is called out-of-place and why it can be a problem on memory-constrained systems or very large data. Quick sort partitions **in place** by swapping - the course's phrasing is that you \"don't need extra room in order to implement it\" - so it makes no copy of the data at all. Its only extra cost is the recursion itself, which holds a stack frame per level: modest when the partitions are balanced, and proportional to $n$ in the degenerate case where the recursion goes $n$ deep. The two quadratic sorts need a single temporary variable each and are $O(1)$. The unused option offering one array per level of recursion is the one worth rejecting explicitly: merge sort does **not** allocate a fresh array per level. A single scratch array is reused throughout, or allocated and freed within each merge, so the total in use at any moment is $O(n)$ rather than $O(n \\log n)$. Notice that this ordering is almost the reverse of the time ordering - merge sort is the best on time guarantees and the worst on space, which is the trade-off in one line."
---

Match each sort to how much **extra** memory it needs beyond the array itself. Not every option is used.
