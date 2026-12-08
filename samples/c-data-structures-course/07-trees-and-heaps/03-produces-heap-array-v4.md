---
id: m07-produces-heap-array-v4
title: A heap stored in an array - variation 4
kind: fill_in_blank
points: 1
tags: [module-07, code-output]
blanks:
  a:
    answers: ["1"]
    match: exact
  b:
    answers: ["4"]
    match: exact
  c:
    answers: ["2"]
    match: exact
  d:
    answers: ["5"]
    match: exact
  e:
    answers: ["40"]
    match: exact
feedback:
  general: "This is a **min**-heap, so the invariant is reversed: every parent is no larger than its children, and the smallest value sits at the root. The index arithmetic is identical either way - left child $2i + 1$, right child $2i + 2$, parent $\\lfloor (i-1)/2 \\rfloor$ - because it describes the *shape* of a complete tree and knows nothing about the ordering. So the left child of index 0 is 1; the right child of index 1 is $2(1) + 2 = 4$; the parent of index 6 is $\\lfloor 5/2 \\rfloor = 2$. The last two blanks are the ones that test whether you read the question: the **smallest** value is 5 at the root, and the **largest** is 40 - and finding the largest is genuinely awkward, because a min-heap makes no promise about where its maximum lives beyond it being one of the leaves. You would have to scan them, which is $O(n)$. That asymmetry is the point of a heap: it gives you one end cheaply and the other not at all, which is precisely what a priority queue needs and why you choose min or max to match the priority you care about."
---

A **min**-heap stored as an array:

| index | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| value | 5 | 20 | 15 | 40 | 30 | 25 | 35 |

Using the rules left child $= 2i + 1$, right child $= 2i + 2$, parent $= \lfloor (i-1)/2 \rfloor$:

- The left child of index 0 is at index {{a}}
- The right child of index 1 is at index {{b}}
- The parent of index 6 is at index {{c}}
- The smallest value in the heap is {{d}}
- The largest value in the heap is {{e}}
