---
id: m04-match-sort-best-case-v2
title: Match each sort to its worst-case input - variation 2
kind: matching
points: 1
tags: [module-04, theory]
pairs:
  - left: "Insertion sort"
    right: "Reverse-sorted - every element has to shift all the way to the front"
  - left: "Bubble sort (with a swapped flag)"
    right: "Reverse-sorted - no pass is ever swap-free, so the flag never helps"
  - left: "Selection sort"
    right: "Any input at all - the cost does not depend on the arrangement"
distractors: ["An already-sorted array - having to verify the order costs the most", "An array where every value is identical - every comparison ties"]
feedback:
  general: "All three sorts are $O(n^2)$ in the worst case, but they do not agree on what the worst case *is*. Insertion and bubble are both hurt most by reverse-sorted input, for related reasons: insertion sort has to shift every element past every earlier one, and bubble sort finds a swap at literally every comparison, so its `swapped` flag is set on every pass and the early exit never triggers. Selection sort is the odd one out and the interesting answer - it has **no** worst case, because it does the same $n(n-1)/2$ comparisons no matter what. To know which element is smallest it must look at all of them, every pass, and no arrangement of the data can shorten that. Its cost is $O(n^2)$ in the best, average and worst case alike. The two unused options are worth rejecting explicitly. An already-sorted array is the *best* case for insertion and bubble, not the worst. And an all-identical array is also cheap for them, because they only swap on a **strictly** out-of-order pair, so no comparison ever triggers a move."
---

Match each sort to the input that makes it do the most work. Not every option is used.
