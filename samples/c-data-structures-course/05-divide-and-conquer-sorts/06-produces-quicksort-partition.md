---
id: m05-produces-quicksort-partition
title: Where the pivot lands
kind: fill_in_blank
points: 1
tags: [module-05, code-output]
blanks:
  a:
    answers: ["4"]
    match: exact
  b:
    answers: ["2"]
    match: exact
  c:
    answers: ["4"]
    match: exact
feedback:
  general: "Partitioning puts every smaller value to the pivot's left and every larger value to its right, which means the pivot itself lands in the position it will occupy in the fully sorted array - it never moves again. With pivot 6 the smaller values are 3, 1, 5 and 2 (four of them) and the larger are 8 and 7 (two). Four elements sit before the pivot, so counting from 0 the pivot ends up at index 4. You do not need to know the order within either side; the recursion sorts those next. This is also exactly where quick sort's runtime comes from. A pivot landing near the middle splits the remaining work roughly in half and gives $O(n \\log n)$. A pivot landing at one end peels off a single element per pass and gives $O(n^2)$ - which is what choosing the first element as pivot does on already-sorted input, the classic worst case."
---

Quick sort is partitioning this array around the pivot **6**:

```
3  8  1  5  6  7  2
```

After partitioning, every value smaller than 6 sits somewhere to its left and every larger value somewhere to its right.

- How many values are smaller than the pivot? {{a}}
- How many values are larger than the pivot? {{b}}
- What index does the pivot end up at, counting from 0? {{c}}
