---
id: m06-produces-vector-doubling
title: Vector growth by doubling
kind: fill_in_blank
points: 1
tags: [module-06, code-output]
blanks:
  a:
    answers: ["4"]
    match: exact
  b:
    answers: ["8"]
    match: exact
  c:
    answers: ["16"]
    match: exact
  d:
    answers: ["3"]
    match: exact
feedback:
  general: "A vector doubles its capacity whenever it runs out of room, so the capacity goes 2, 4, 8, 16. Storing the 3rd element triggers the first resize (2 to 4), the 5th triggers the second (4 to 8), and the 9th triggers the third (8 to 16) - **three** copies to get from capacity 2 to capacity 16. The point of doubling rather than adding a fixed amount is that it makes copying rare in exactly the right way: each resize costs $O(n)$, but the vector must double in size again before the next one is needed, so the total copying cost spread across all the appends works out to $O(1)$ per append. That is what **amortized $O(1)$** means - not that every append is cheap, because the one that triggers a resize certainly is not, but that the expensive ones are rare enough to be absorbed. Growing by a constant amount instead, say 2 slots at a time, would need a copy every other append and make appending $O(n)$ on average."
---

A vector starts with capacity 2 and doubles whenever it runs out of room.

| Elements stored | Capacity |
| :-- | :-- |
| 2 | 2 |
| 3 | {{a}} |
| 5 | {{b}} |
| 9 | {{c}} |

Growing from capacity 2 up to capacity 16, how many times did the vector copy its contents into a bigger array? {{d}}
