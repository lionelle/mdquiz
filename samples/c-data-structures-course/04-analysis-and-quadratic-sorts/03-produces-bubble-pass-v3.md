---
id: m04-produces-bubble-pass-v3
title: Trace one pass of bubble sort - variation 3
kind: fill_in_blank
points: 1
tags: [module-04, code-output]
blanks:
  a:
    answers: ["2 6 3 1 8"]
    match: exact
  b:
    answers: ["8"]
    match: exact
feedback:
  general: "Bubble sort compares each neighboring pair left to right and swaps them when they are out of order. Walking the array `6 2 8 3 1`: (6,2) swaps to `2 6 8 3 1`; (6,8) is already in order, no swap; (8,3) swaps to `2 6 3 8 1`; (8,1) swaps to `2 6 3 1 8`. Four comparisons for five elements - one fewer than the length, because you are comparing pairs. Notice what the largest value did: 8 was carried along by every comparison it took part in and ended up at the far right. That is the guarantee bubble sort gives - **after pass k, the k largest values are in their final positions** - which is why the next pass does not need to look at the last element, and why the inner loop shrinks each time. The 1 is worth watching too: it started at the far right and moved only **one** place left, because a single pass can carry a large value all the way right but can only nudge a small value one step. That asymmetry is why an array with a small value near the end takes close to $n$ passes to sort."
---

An array is about to be bubble sorted:

```
6  2  8  3  1
```

One pass compares each adjacent pair from left to right, swapping when the left value is larger.

After the **first complete pass**, the array is {{a}}

Which single value is now guaranteed to be in its final sorted position? {{b}}

> Give the array as five numbers separated by single spaces.
