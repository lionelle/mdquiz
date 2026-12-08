---
id: m05-produces-merge-step-v2
title: Trace the merge step - variation 2
kind: fill_in_blank
points: 1
tags: [module-05, code-output]
blanks:
  a:
    answers: ["1 2 3 4 7 8 9 10"]
    match: exact
feedback:
  general: "The merge repeatedly compares the two front elements and takes the smaller: 1 vs 2 takes 1; 4 vs 2 takes 2; 4 vs 3 takes 3; 4 vs 8 takes 4; 7 vs 8 takes 7; 10 vs 8 takes 8; 10 vs 9 takes 9. At that point the right half is exhausted, so 10 is simply copied across. Notice that the tail costs nothing extra: once one half runs out the rest is a straight copy, with no comparisons left to make. Merging two halves totaling $n$ elements is $O(n)$ work overall, and that is the fact the whole analysis rests on - $O(n)$ work at each of $\\log n$ levels gives $O(n \\log n)$. Note also that the merge takes from the **left** half when the two values are equal; that single choice is what makes merge sort stable."
---

Merge sort has split an array into two sorted halves:

```
left:   1  4  7  10
right:  2  3  8  9
```

The merge step repeatedly compares the front element of each half and takes the smaller.

The merged result is {{a}}

> Give the merged array as eight numbers separated by single spaces.
