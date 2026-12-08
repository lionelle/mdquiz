---
id: m05-produces-growth-table
title: Why n log n beats n squared
kind: fill_in_blank
points: 1
tags: [module-05, theory]
blanks:
  a:
    answers: ["3"]
    match: exact
  b:
    answers: ["24"]
    match: exact
  c:
    answers: ["6"]
    match: exact
  d:
    answers: ["384"]
    match: exact
  e:
    answers: ["4096"]
    match: exact
feedback:
  general: "$\\log_2 n$ is the number of times you can halve $n$ before reaching 1, which is exactly the depth of merge sort's recursion: $\\log_2 8 = 3$ and $\\log_2 64 = 6$. Each level does $O(n)$ work merging, so the total is $n \\log_2 n$: $8 \\times 3 = 24$, and $64 \\times 6 = 384$. Compare that with $n^2$: at $n = 8$ the quadratic sort does 64 units against 24, which is barely worth mentioning. At $n = 64$ it is 4096 against 384 - **more than ten times the work**, from an input that grew only eightfold. That gap keeps widening, which is the entire argument for divide and conquer, and it is why the difference is invisible on the small test arrays you debug with and decisive on real data."
---

Complete the table. $\log_2 n$ is the number of times $n$ can be halved before reaching 1.

| $n$ | $\log_2 n$ | $n \log_2 n$ | $n^2$ |
| :-- | :-- | :-- | :-- |
| 8 | {{a}} | {{b}} | 64 |
| 64 | {{c}} | {{d}} | {{e}} |

> Enter every answer as a plain number, with no commas.
