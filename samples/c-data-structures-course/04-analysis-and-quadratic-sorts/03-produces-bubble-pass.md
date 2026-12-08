---
id: m04-produces-bubble-pass
title: Trace one pass of bubble sort
kind: fill_in_blank
points: 1
tags: [module-04, code-output]
blanks:
  a:
    answers: ["1 4 2 5 3 8"]
    match: exact
  b:
    answers: ["8"]
    match: exact
feedback:
  general: "Bubble sort compares each neighboring pair left to right and swaps them when they are out of order. Walking the array `5 1 4 2 8 3`: (5,1) swaps to `1 5 4 2 8 3`; (5,4) swaps to `1 4 5 2 8 3`; (5,2) swaps to `1 4 2 5 8 3`; (5,8) is already in order, no swap; (8,3) swaps to `1 4 2 5 3 8`. That is the pass. Notice what the largest value did: 8 was carried along by every comparison it took part in and ended up at the far right. That is the guarantee bubble sort gives - **after pass k, the k largest values are in their final positions** - which is why the next pass does not need to look at the last element, and why the inner loop shrinks each time."
---

An array is about to be bubble sorted:

```
5  1  4  2  8  3
```

One pass compares each adjacent pair from left to right, swapping when the left value is larger.

After the **first complete pass**, the array is {{a}}

Which single value is now guaranteed to be in its final sorted position? {{b}}

> Give the array as six numbers separated by single spaces.
