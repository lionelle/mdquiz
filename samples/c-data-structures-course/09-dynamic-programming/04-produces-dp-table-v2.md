---
id: m09-produces-dp-table-v2
title: Fill the tabulation table - variation 2
kind: fill_in_blank
points: 1
tags: [module-09, code-output]
blanks:
  a:
    answers: ["8"]
    match: exact
  b:
    answers: ["13"]
    match: exact
  c:
    answers: ["21"]
    match: exact
  d:
    answers: ["34"]
    match: exact
  e:
    answers: ["9"]
    match: exact
feedback:
  general: "Tabulation fills the table forwards from the base cases, each entry being the sum of the two before it: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34. No recursion and no cache lookups - just a loop reading two cells back. The number of additions is $n - 1$: to fill indices 2 through 10 takes nine additions, one per entry computed. That is the same count a memoized version performs, which is the observation Project 03 is built on - **tabulation and memoization do identical work**, they simply arrive from opposite directions. Compare it with plain recursion at the same size: `fib(10)` recursively costs $fib(11) - 1 = 88$ additions against these 9, and the ratio only widens. It also shows why this version needs only $O(1)$ space if you want it: nothing beyond `table[i-1]` and `table[i-2]` is ever read again, so two variables would do, whereas memoization must keep the whole cache **and** the call stack."
---

Filling a table bottom-up, where `table[i] = table[i-1] + table[i-2]`:

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| table[i] | 0 | 1 | 1 | 2 | 3 | 5 | {{a}} | {{b}} | {{c}} | {{d}} |

To fill the table up to index 10, how many additions are performed? {{e}}
