---
id: m07-produces-heap-array-v3
title: A heap stored in an array - variation 3
kind: fill_in_blank
points: 1
tags: [module-07, code-output]
blanks:
  a:
    answers: ["5"]
    match: exact
  b:
    answers: ["2"]
    match: exact
  c:
    answers: ["1"]
    match: exact
  d:
    answers: ["2"]
    match: exact
  e:
    answers: ["88"]
    match: exact
feedback:
  general: "A heap is a complete tree, so it packs into an array with no gaps and no pointers - the parent-child relationships come out of arithmetic. For the node at index $i$: left child $2i + 1$, right child $2i + 2$, parent $\\lfloor (i-1)/2 \\rfloor$. The left child of index 2 is $2(2) + 1 = 5$; the right child of index 0 is $2(0) + 2 = 2$; the parent of index 3 is $\\lfloor 2/2 \\rfloor = 1$; the parent of index 5 is $\\lfloor 4/2 \\rfloor = 2$. Note that this heap has only six elements, so index 2's **right** child would be at index 6 - which is past the end of the array, meaning that node has a left child and no right child. Checking the computed index against the array length before using it is exactly the bounds check a real heap implementation needs, and forgetting it reads past the end. The root at index 0 is always the maximum in a max-heap - here **88** - so reading the largest value is $O(1)$; removing it and restoring the heap costs $O(\\log n)$."
---

A max-heap stored as an array:

| index | 0 | 1 | 2 | 3 | 4 | 5 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: |
| value | 88 | 55 | 72 | 30 | 45 | 12 |

Using the rules left child $= 2i + 1$, right child $= 2i + 2$, parent $= \lfloor (i-1)/2 \rfloor$:

- The left child of index 2 is at index {{a}}
- The right child of index 0 is at index {{b}}
- The parent of index 3 is at index {{c}}
- The parent of index 5 is at index {{d}}
- The largest value in the heap is {{e}}
