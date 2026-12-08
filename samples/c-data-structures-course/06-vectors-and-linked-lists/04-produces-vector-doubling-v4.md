---
id: m06-produces-vector-doubling-v4
title: Vector growth by doubling - variation 4
kind: fill_in_blank
points: 1
tags: [module-06, code-output]
blanks:
  a:
    answers: ["6"]
    match: exact
  b:
    answers: ["12"]
    match: exact
  c:
    answers: ["24"]
    match: exact
  d:
    answers: ["3"]
    match: exact
feedback:
  general: "Doubling means multiplying the current capacity by two, whatever that capacity happens to be - it does not have to be a power of two. Starting from 3 the capacity goes 3, 6, 12, 24. Storing the 4th element triggers the first resize (3 to 6), the 7th triggers the second (6 to 12), and the 13th triggers the third (12 to 24) - **three** copies to get from capacity 3 to capacity 24. This variation is worth working through precisely because the numbers are not the familiar 2, 4, 8, 16: if you answered 4, 8, 16 here, you were pattern-matching on powers of two rather than doubling the actual capacity. The reasoning is unchanged. Each resize costs $O(n)$, but the vector must double again before the next is needed, so the copying spread across all the appends works out to $O(1)$ per append - **amortized $O(1)$**. Note also that a resize happens when you store *past* the current capacity, so capacity 3 holds elements 1, 2 and 3 comfortably, and it is the 4th that forces the copy."
---

A vector starts with capacity 3 and doubles whenever it runs out of room.

| Elements stored | Capacity |
| :-- | :-- |
| 3 | 3 |
| 4 | {{a}} |
| 7 | {{b}} |
| 13 | {{c}} |

Growing from capacity 3 up to capacity 24, how many times did the vector copy its contents into a bigger array? {{d}}
