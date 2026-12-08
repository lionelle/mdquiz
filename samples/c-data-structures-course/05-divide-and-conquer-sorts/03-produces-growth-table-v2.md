---
id: m05-produces-growth-table-v2
title: Why n log n beats n squared - variation 2
kind: fill_in_blank
points: 1
tags: [module-05, theory]
blanks:
  a:
    answers: ["4"]
    match: exact
  b:
    answers: ["64"]
    match: exact
  c:
    answers: ["7"]
    match: exact
  d:
    answers: ["896"]
    match: exact
  e:
    answers: ["16384"]
    match: exact
feedback:
  general: "$\\log_2 n$ is the number of times you can halve $n$ before reaching 1, which is exactly the depth of merge sort's recursion: $\\log_2 16 = 4$ and $\\log_2 128 = 7$. Each level does $O(n)$ work merging, so the total is $n \\log_2 n$: $16 \\times 4 = 64$, and $128 \\times 7 = 896$. Compare that with $n^2$. At $n = 16$ the quadratic sort does 256 units against 64 - four times as much, noticeable but survivable. At $n = 128$ it is 16384 against 896, more than **eighteen times** the work, from an input that grew only eightfold. Notice what happened to the ratio: it went from 4 to 18 while $n$ grew by a factor of 8, and it keeps widening without limit. That is the entire argument for divide and conquer, and it is why the difference is invisible on the small test arrays you debug with and decisive on real data."
---

Complete the table. $\log_2 n$ is the number of times $n$ can be halved before reaching 1.

| $n$ | $\log_2 n$ | $n \log_2 n$ | $n^2$ |
| :-- | :-- | :-- | :-- |
| 16 | {{a}} | {{b}} | 256 |
| 128 | {{c}} | {{d}} | {{e}} |

> Enter every answer as a plain number, with no commas.
