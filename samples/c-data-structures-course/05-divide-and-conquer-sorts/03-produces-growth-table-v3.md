---
id: m05-produces-growth-table-v3
title: Why n log n beats n squared - variation 3
kind: fill_in_blank
points: 1
tags: [module-05, theory]
blanks:
  a:
    answers: ["2"]
    match: exact
  b:
    answers: ["8"]
    match: exact
  c:
    answers: ["8"]
    match: exact
  d:
    answers: ["2048"]
    match: exact
  e:
    answers: ["65536"]
    match: exact
feedback:
  general: "$\\log_2 n$ is the number of times you can halve $n$ before reaching 1, which is exactly the depth of merge sort's recursion: $\\log_2 4 = 2$ and $\\log_2 256 = 8$. Each level does $O(n)$ work merging, so the total is $n \\log_2 n$: $4 \\times 2 = 8$, and $256 \\times 8 = 2048$. The small row is the one worth pausing on. At $n = 4$ the quadratic sort does 16 units against 8 - only twice as much, and with merge sort's larger constant factors and its extra array, a quadratic sort would very likely **win** at this size in practice. That is not a flaw in the analysis; it is what Big-O means when it says it describes growth rather than speed. Now look at $n = 256$: 65536 against 2048, a factor of 32. The input grew 64-fold and the gap grew from 2 to 32, and it keeps widening without limit. This is exactly why real library sorts use merge or quick sort for the bulk of the work and switch to insertion sort for small subarrays."
---

Complete the table. $\log_2 n$ is the number of times $n$ can be halved before reaching 1.

| $n$ | $\log_2 n$ | $n \log_2 n$ | $n^2$ |
| :-- | :-- | :-- | :-- |
| 4 | {{a}} | {{b}} | 16 |
| 256 | {{c}} | {{d}} | {{e}} |

> Enter every answer as a plain number, with no commas.
