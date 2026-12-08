---
id: m05-produces-merge-step-v3
title: Trace the merge step - variation 3
kind: fill_in_blank
points: 1
tags: [module-05, code-output]
blanks:
  a:
    answers: ["1 2 3 5 6 7 9"]
    match: exact
feedback:
  general: "The merge repeatedly compares the two front elements and takes the smaller: 3 vs 1 takes 1; 3 vs 2 takes 2; 3 vs 5 takes 3; 6 vs 5 takes 5; 6 vs 7 takes 6; 9 vs 7 takes 7. At that point the right half is exhausted, so 9 is simply copied across. The halves here are **uneven** - three elements against four - which is what happens whenever the array length is odd, and it changes nothing about the procedure: you compare the fronts until one side runs out, then copy the rest. Merge sort splits at the midpoint, so an odd length always gives one half a single extra element, and the recursion handles that without any special case. Merging two runs totaling $n$ elements is $O(n)$ work overall, which is the fact the whole analysis rests on: $O(n)$ per level across $\\log n$ levels gives $O(n \\log n)$. Note also that the merge takes from the **left** half when two values tie; that single choice is what makes merge sort stable."
---

Merge sort has split an array into two sorted halves:

```
left:   3  6  9
right:  1  2  5  7
```

The merge step repeatedly compares the front element of each half and takes the smaller.

The merged result is {{a}}

> Give the merged array as seven numbers separated by single spaces.
