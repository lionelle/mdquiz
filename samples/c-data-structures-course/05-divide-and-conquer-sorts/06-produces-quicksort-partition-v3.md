---
id: m05-produces-quicksort-partition-v3
title: Where the pivot lands - variation 3
kind: fill_in_blank
points: 1
tags: [module-05, code-output]
blanks:
  a:
    answers: ["5"]
    match: exact
  b:
    answers: ["2"]
    match: exact
  c:
    answers: ["5"]
    match: exact
feedback:
  general: "Partitioning puts every smaller value to the pivot's left and every larger value to its right, which means the pivot itself lands in the position it will occupy in the fully sorted array - it never moves again. With pivot 11 the smaller values are 2, 9, 4, 6 and 1 (five of them) and the larger are 14 and 17 (two). Five elements sit before the pivot, so counting from 0 the pivot ends up at index 5. Notice the shortcut this reveals: **the pivot's final index is simply the count of values smaller than it**, so once you have counted the left side you already have the answer and never need to work out the arrangement. That is worth internalising, because it is also the definition of what 'sorted position' means. The split here is 5 against 2, which is lopsided but not disastrous - the recursion continues on both sides. It is only when one side is repeatedly *empty* that quick sort degrades to $O(n^2)$, and that happens when the pivot is the smallest or largest value in the piece."
---

Quick sort is partitioning this array around the pivot **11**:

```
14  2  9  4  17  6  11  1
```

After partitioning, every value smaller than 11 sits somewhere to its left and every larger value somewhere to its right.

- How many values are smaller than the pivot? {{a}}
- How many values are larger than the pivot? {{b}}
- What index does the pivot end up at, counting from 0? {{c}}
