---
id: m05-match-sort-properties-v4
title: Match each sort to its defining property - variation 4
kind: matching
points: 1
tags: [module-05, theory]
pairs:
  - left: "Merge sort"
    right: "Stable, out-of-place, and $O(n \\log n)$ guaranteed"
  - left: "Quick sort"
    right: "Unstable, in-place, and usually fastest in practice despite an $O(n^2)$ worst case"
  - left: "Insertion sort"
    right: "Stable, in-place, and $O(n)$ on nearly-sorted data"
  - left: "Selection sort"
    right: "Unstable, in-place, and the same cost on every input"
distractors: ["Stable, out-of-place, and $O(n)$ on every input", "Unstable, out-of-place, and $O(\\log n)$ in the worst case"]
feedback:
  general: "Three properties describe each sort, and no algorithm wins on all of them - which is exactly why more than one exists. Merge sort trades memory for a guarantee: stable and always $O(n \\log n)$, at the cost of an $O(n)$ scratch array. Quick sort trades the guarantee for speed and space: in place, excellent constant factors, usually the fastest thing available, but unstable and capable of $O(n^2)$ on unlucky input. Insertion sort is stable, in place, and genuinely the best choice on small or nearly-sorted data, where its $O(n)$ best case beats anything asymptotically better. Selection sort's distinguishing feature is its **invariance** - the same $n(n-1)/2$ comparisons on sorted, reversed and random input alike - and it is unstable because it swaps over long distances. The unused option promising linear time on every input is worth rejecting on principle: no comparison sort can be $O(n)$ on **every** input, because deciding among $n!$ possible orderings needs at least $n \\log n$ comparisons. That is a proven lower bound, not a limitation of the algorithms we happen to know."
---

Match each sort to the combination of properties that describes it. Not every option is used.
