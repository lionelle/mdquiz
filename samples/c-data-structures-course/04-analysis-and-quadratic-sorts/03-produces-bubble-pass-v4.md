---
id: m04-produces-bubble-pass-v4
title: Trace one pass of bubble sort - variation 4
kind: fill_in_blank
points: 1
tags: [module-04, code-output]
blanks:
  a:
    answers: ["3 1 7 5 2 9"]
    match: exact
  b:
    answers: ["9"]
    match: exact
feedback:
  general: "Bubble sort compares each neighboring pair left to right and swaps them when they are out of order. Walking the array `3 9 1 7 5 2`: (3,9) is already in order, no swap; (9,1) swaps to `3 1 9 7 5 2`; (9,7) swaps to `3 1 7 9 5 2`; (9,5) swaps to `3 1 7 5 9 2`; (9,2) swaps to `3 1 7 5 2 9`. That is the pass. The 9 met the walk at position 1 and was then pushed right by every remaining comparison - one large value can travel the entire array in a single pass. That is the guarantee bubble sort gives: **after pass k, the k largest values are in their final positions**, which is why the inner loop can shrink by one each time. It is worth counting the swaps as well as tracking the result: four of the five comparisons swapped, and that swap count is what a `swapped` flag watches. If a pass makes **zero** swaps the array is sorted and the algorithm can stop, which is the optimization that gives bubble sort its $O(n)$ best case - the only thing separating it from selection sort, which has no such shortcut."
---

An array is about to be bubble sorted:

```
3  9  1  7  5  2
```

One pass compares each adjacent pair from left to right, swapping when the left value is larger.

After the **first complete pass**, the array is {{a}}

Which single value is now guaranteed to be in its final sorted position? {{b}}

> Give the array as six numbers separated by single spaces.
