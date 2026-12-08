---
id: m05-produces-quicksort-partition-v4
title: Where the pivot lands - variation 4
kind: fill_in_blank
points: 1
tags: [module-05, code-output]
blanks:
  a:
    answers: ["1"]
    match: exact
  b:
    answers: ["4"]
    match: exact
  c:
    answers: ["1"]
    match: exact
feedback:
  general: "Partitioning puts every smaller value to the pivot's left and every larger value to its right, so the pivot lands in its final sorted position and never moves again. With pivot 6 the only smaller value is 2, and the larger ones are 13, 9, 17 and 11 - four of them. One element sits before the pivot, so counting from 0 the pivot ends up at index 1. This split is the interesting part: 1 against 4 is badly lopsided, and it is exactly the shape that makes quick sort slow. A good pivot roughly halves the work, so the next level of recursion faces two pieces of about $n/2$ and the depth is $\\log n$. Here the next level faces pieces of 1 and 4, so almost nothing was eliminated and the recursion will be close to $n$ deep - which is the $O(n^2)$ case. Note *why* it went wrong: 6 is the second-smallest value in the array, and it was chosen because it happened to be first. That is precisely the failure mode of a first-element pivot, and it is why real implementations use median-of-three or a random choice instead."
---

Quick sort is partitioning this array around the pivot **6**:

```
6  2  13  9  17  11
```

After partitioning, every value smaller than 6 sits somewhere to its left and every larger value somewhere to its right.

- How many values are smaller than the pivot? {{a}}
- How many values are larger than the pivot? {{b}}
- What index does the pivot end up at, counting from 0? {{c}}
