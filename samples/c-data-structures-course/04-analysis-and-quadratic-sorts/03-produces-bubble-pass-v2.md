---
id: m04-produces-bubble-pass-v2
title: Trace one pass of bubble sort - variation 2
kind: fill_in_blank
points: 1
tags: [module-04, code-output]
blanks:
  a:
    answers: ["4 2 7 1 5 9"]
    match: exact
  b:
    answers: ["9"]
    match: exact
feedback:
  general: "Bubble sort compares each neighboring pair left to right and swaps them when they are out of order. Walking the array `4 7 2 9 1 5`: (4,7) is already in order, no swap; (7,2) swaps to `4 2 7 9 1 5`; (7,9) is in order, no swap; (9,1) swaps to `4 2 7 1 9 5`; (9,5) swaps to `4 2 7 1 5 9`. That is the pass. Notice what the largest value did: once the walk reached 9 it was carried along by every subsequent comparison and ended at the far right. That is the guarantee bubble sort gives - **after pass k, the k largest values are in their final positions** - which is why the next pass does not need to look at the last element, and why the inner loop shrinks each time. Notice also that the front of the array is still a mess: `4 2 7 1` is no closer to sorted than it started. Bubble sort makes no promises about the unsorted region, only about the suffix it has finished."
---

An array is about to be bubble sorted:

```
4  7  2  9  1  5
```

One pass compares each adjacent pair from left to right, swapping when the left value is larger.

After the **first complete pass**, the array is {{a}}

Which single value is now guaranteed to be in its final sorted position? {{b}}

> Give the array as six numbers separated by single spaces.
