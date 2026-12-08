---
id: m07-produces-heap-array
title: A heap stored in an array
kind: fill_in_blank
points: 1
tags: [module-07, code-output]
blanks:
  a:
    answers: ["1"]
    match: exact
  b:
    answers: ["2"]
    match: exact
  c:
    answers: ["4"]
    match: exact
  d:
    answers: ["1"]
    match: exact
  e:
    answers: ["90"]
    match: exact
feedback:
  general: "A heap is a complete tree, which means it can be packed into an array with no gaps and no pointers at all - the parent-child relationships come out of arithmetic instead. For the node at index $i$: left child $2i + 1$, right child $2i + 2$, parent $\\lfloor (i-1)/2 \\rfloor$. So index 0's children are 1 and 2; index 1's children are 3 and 4; index 4's parent is $(4-1)/2 = 1$. That is why a heap needs no node structs and no `malloc` per element, and why it has excellent cache behavior compared with a pointer-based tree. The root at index 0 is always the maximum in a max-heap, which is the property that makes a priority queue's 'give me the highest priority item' an $O(1)$ read - though removing it and restoring the heap costs $O(\\log n)$."
---

A max-heap stored as an array:

| index | 0 | 1 | 2 | 3 | 4 | 5 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: |
| value | 90 | 70 | 80 | 30 | 60 | 10 |

Using the rules left child $= 2i + 1$, right child $= 2i + 2$, parent $= \lfloor (i-1)/2 \rfloor$:

- The left child of index 0 is at index {{a}}
- The right child of index 0 is at index {{b}}
- The right child of index 1 is at index {{c}}
- The parent of index 4 is at index {{d}}
- The largest value in the heap is {{e}}
