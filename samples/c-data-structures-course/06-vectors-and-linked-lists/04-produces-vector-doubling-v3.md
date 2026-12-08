---
id: m06-produces-vector-doubling-v3
title: Vector growth by doubling - variation 3
kind: fill_in_blank
points: 1
tags: [module-06, code-output]
blanks:
  a:
    answers: ["8"]
    match: exact
  b:
    answers: ["16"]
    match: exact
  c:
    answers: ["32"]
    match: exact
  d:
    answers: ["3"]
    match: exact
feedback:
  general: "A vector doubles its capacity whenever it runs out of room, so starting from 4 the capacity goes 4, 8, 16, 32. Storing the 5th element triggers the first resize (4 to 8), the 9th triggers the second (8 to 16), and the 17th triggers the third (16 to 32) - **three** copies to get from capacity 4 to capacity 32. Starting larger does not change the shape of the growth, only where it begins: the resizes still happen one element past each capacity, and the gaps between them still double. Each resize costs $O(n)$, but the vector must double again before the next one is needed, so the total copying spread across all the appends works out to $O(1)$ per append. That is what **amortized $O(1)$** means - not that every append is cheap, but that the expensive ones are rare enough to be absorbed. Choosing a sensible starting capacity is a constant-factor optimization rather than a complexity one: if you know roughly how many elements are coming, reserving that much up front avoids the early copies entirely, but it does not change the $O(1)$ amortized bound."
---

A vector starts with capacity 4 and doubles whenever it runs out of room.

| Elements stored | Capacity |
| :-- | :-- |
| 4 | 4 |
| 5 | {{a}} |
| 9 | {{b}} |
| 17 | {{c}} |

Growing from capacity 4 up to capacity 32, how many times did the vector copy its contents into a bigger array? {{d}}
