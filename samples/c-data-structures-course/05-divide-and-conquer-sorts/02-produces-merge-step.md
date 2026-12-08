---
id: m05-produces-merge-step
title: Trace the merge step
kind: fill_in_blank
points: 1
tags: [module-05, code-output]
blanks:
  a:
    answers: ["1 2 3 5 6 7 8 9"]
    match: exact
feedback:
  general: "The merge repeatedly compares the two front elements and takes the smaller: 2 vs 1 takes 1; 2 vs 3 takes 2; 5 vs 3 takes 3; 5 vs 6 takes 5; 8 vs 6 takes 6; 8 vs 7 takes 7. At that point the right half is exhausted, so 8 and 9 are simply copied across. Notice that the tail costs nothing extra: once one half runs out the rest is a straight copy. Merging two halves totaling $n$ elements is $O(n)$ work overall, and that is the fact the whole analysis rests on: $O(n)$ work at each of $\\log n$ levels gives $O(n \\log n)$. Note also that the merge takes from the **left** half when the two values are equal - that single choice is what makes merge sort stable."
---

Merge sort has split an array into two sorted halves:

```
left:   2  5  8  9
right:  1  3  6  7
```

The merge step repeatedly compares the front element of each half and takes the smaller.

The merged result is {{a}}

> Give the merged array as eight numbers separated by single spaces.
