---
id: m06-produces-vector-doubling-v2
title: Vector growth by doubling - variation 2
kind: fill_in_blank
points: 1
tags: [module-06, code-output]
blanks:
  a:
    answers: ["2"]
    match: exact
  b:
    answers: ["4"]
    match: exact
  c:
    answers: ["8"]
    match: exact
  d:
    answers: ["16"]
    match: exact
  e:
    answers: ["4"]
    match: exact
feedback:
  general: "A vector doubles its capacity whenever it runs out of room, so starting from 1 the capacity goes 1, 2, 4, 8, 16. Storing the 2nd element triggers the first resize (1 to 2), the 3rd triggers the second (2 to 4), the 5th triggers the third (4 to 8), and the 9th triggers the fourth (8 to 16) - **four** copies to get from capacity 1 to capacity 16. Notice the pattern in *when* resizes happen: at 2, 3, 5, 9, 17 - one more than each power of two. The gaps between them double as well, which is the whole point. Each resize costs $O(n)$, but the vector must double in size again before the next one is needed, so the total copying spread across all the appends works out to $O(1)$ per append. That is what **amortized $O(1)$** means: not that every append is cheap, because the one that triggers a resize certainly is not, but that the expensive ones are rare enough to be absorbed. Growing by a constant amount instead, say one slot at a time, would need a copy on *every* append and make appending $O(n)$."
---

A vector starts with capacity 1 and doubles whenever it runs out of room.

| Elements stored | Capacity |
| :-- | :-- |
| 1 | 1 |
| 2 | {{a}} |
| 3 | {{b}} |
| 5 | {{c}} |
| 9 | {{d}} |

Growing from capacity 1 up to capacity 16, how many times did the vector copy its contents into a bigger array? {{e}}
