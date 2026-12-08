---
id: m07-produces-heap-array-v2
title: A heap stored in an array - variation 2
kind: fill_in_blank
points: 1
tags: [module-07, code-output]
blanks:
  a:
    answers: ["3"]
    match: exact
  b:
    answers: ["6"]
    match: exact
  c:
    answers: ["2"]
    match: exact
  d:
    answers: ["2"]
    match: exact
  e:
    answers: ["95"]
    match: exact
feedback:
  general: "A heap is a complete tree, which means it can be packed into an array with no gaps and no pointers at all - the parent-child relationships come out of arithmetic instead. For the node at index $i$: left child $2i + 1$, right child $2i + 2$, parent $\\lfloor (i-1)/2 \\rfloor$. So the left child of index 1 is $2(1) + 1 = 3$; the right child of index 2 is $2(2) + 2 = 6$; the parent of index 5 is $\\lfloor 4/2 \\rfloor = 2$; and the parent of index 6 is $\\lfloor 5/2 \\rfloor = 2$ as well - indices 5 and 6 are siblings, which is worth noticing, since integer division is what makes both children map back to the same parent. That is why a heap needs no node structs and no `malloc` per element, and why it has excellent cache behavior compared with a pointer-based tree. The root at index 0 is always the maximum in a max-heap - here **95** - so reading the largest value is $O(1)$; removing it and restoring the heap costs $O(\\log n)$."
---

A max-heap stored as an array:

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| value | 95 | 85 | 60 | 40 | 70 | 20 | 50 |

Using the rules left child $= 2i + 1$, right child $= 2i + 2$, parent $= \lfloor (i-1)/2 \rfloor$:

- The left child of index 1 is at index {{a}}
- The right child of index 2 is at index {{b}}
- The parent of index 5 is at index {{c}}
- The parent of index 6 is at index {{d}}
- The largest value in the heap is {{e}}
