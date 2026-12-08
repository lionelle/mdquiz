---
id: m05-produces-quicksort-partition-v2
title: Where the pivot lands - variation 2
kind: fill_in_blank
points: 1
tags: [module-05, code-output]
blanks:
  a:
    answers: ["2"]
    match: exact
  b:
    answers: ["3"]
    match: exact
  c:
    answers: ["2"]
    match: exact
feedback:
  general: "Partitioning puts every smaller value to the pivot's left and every larger value to its right, which means the pivot itself lands in the position it will occupy in the fully sorted array - it never moves again. With pivot 8 the smaller values are 3 and 5 (two of them) and the larger are 12, 15 and 10 (three). Two elements sit before the pivot, so counting from 0 the pivot ends up at index 2. You do not need to know the order within either side; the recursion sorts those next, and that is the point - partitioning does not sort anything except the pivot, yet it places that one element permanently. This is also where quick sort's runtime comes from. A pivot landing near the middle, as this one roughly does, splits the remaining work into pieces of 2 and 3 and gives $O(n \\log n)$. A pivot landing at one end peels off a single element per pass and gives $O(n^2)$ - which is exactly what choosing the first element as pivot does on already-sorted input, the classic worst case."
---

Quick sort is partitioning this array around the pivot **8**:

```
8  3  12  5  15  10
```

After partitioning, every value smaller than 8 sits somewhere to its left and every larger value somewhere to its right.

- How many values are smaller than the pivot? {{a}}
- How many values are larger than the pivot? {{b}}
- What index does the pivot end up at, counting from 0? {{c}}
