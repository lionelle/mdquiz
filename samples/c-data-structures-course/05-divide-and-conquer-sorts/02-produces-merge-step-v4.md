---
id: m05-produces-merge-step-v4
title: Trace the merge step - variation 4
kind: fill_in_blank
points: 1
tags: [module-05, code-output]
blanks:
  a:
    answers: ["1 2 3 4 5 6 7 8"]
    match: exact
feedback:
  general: "Every comparison here goes the same way: 5 vs 1 takes 1, 5 vs 2 takes 2, 5 vs 3 takes 3, 5 vs 4 takes 4. At that point the right half is exhausted after just **four** comparisons, and the entire left half - 5, 6, 7, 8 - is copied across untouched, giving `1 2 3 4 5 6 7 8`. This is the merge's cheapest case - when every element of one run is smaller than every element of the other, you never have to alternate - and it is worth noticing because it shows the comparison count is not fixed. Merging two runs of length $n/2$ takes somewhere between $n/2$ and $n-1$ comparisons depending on how they interleave. It is $O(n)$ either way, which is why the analysis does not care, and that is a good illustration of what Big-O deliberately throws away. Note also that the merge takes from the **left** half when two values tie; that single choice is what makes merge sort stable."
---

Merge sort has split an array into two sorted halves:

```
left:   5  6  7  8
right:  1  2  3  4
```

The merge step repeatedly compares the front element of each half and takes the smaller.

The merged result is {{a}}

> Give the merged array as eight numbers separated by single spaces.
