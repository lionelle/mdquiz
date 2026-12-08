---
id: m05-produces-growth-table-v4
title: Why n log n beats n squared - variation 4
kind: fill_in_blank
points: 1
tags: [module-05, theory]
blanks:
  a:
    answers: ["5"]
    match: exact
  b:
    answers: ["160"]
    match: exact
  c:
    answers: ["9"]
    match: exact
  d:
    answers: ["4608"]
    match: exact
  e:
    answers: ["262144"]
    match: exact
feedback:
  general: "$\\log_2 n$ is the number of times you can halve $n$ before reaching 1, which is exactly the depth of merge sort's recursion: $\\log_2 32 = 5$ and $\\log_2 512 = 9$. Each level does $O(n)$ work merging, so the total is $n \\log_2 n$: $32 \\times 5 = 160$, and $512 \\times 9 = 4608$. Compare that with $n^2$. At $n = 32$ the quadratic sort does 1024 units against 160, about six times as much. At $n = 512$ it is 262144 against 4608 - roughly **57 times** the work. Notice how slowly the $\\log_2 n$ column moves: multiplying $n$ by 16 took it only from 5 to 9. That is the whole point of a logarithm, and it is why $n \\log_2 n$ stays close to linear while $n^2$ runs away. Put concretely: if 4608 units take a second, the quadratic sort on the same data takes nearly a minute - and at $n = 5000$ it would be hours against seconds."
---

Complete the table. $\log_2 n$ is the number of times $n$ can be halved before reaching 1.

| $n$ | $\log_2 n$ | $n \log_2 n$ | $n^2$ |
| :-- | :-- | :-- | :-- |
| 32 | {{a}} | {{b}} | 1024 |
| 512 | {{c}} | {{d}} | {{e}} |

> Enter every answer as a plain number, with no commas.
