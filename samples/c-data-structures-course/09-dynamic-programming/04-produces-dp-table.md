---
id: m09-produces-dp-table
title: Fill the tabulation table
kind: fill_in_blank
points: 1
tags: [module-09, code-output]
blanks:
  a:
    answers: ["2"]
    match: exact
  b:
    answers: ["3"]
    match: exact
  c:
    answers: ["5"]
    match: exact
  d:
    answers: ["8"]
    match: exact
  e:
    answers: ["7"]
    match: exact
feedback:
  general: "Tabulation fills the table forwards from the base cases, each entry being the sum of the two before it: 0, 1, 1, 2, 3, 5, 8. No recursion and no cache lookups - just a loop reading two cells back. The number of additions is $n - 1$: to fill indices 2 through 8 takes seven additions, one per entry computed. That is the same count a memoized version performs, which is the observation Project 03 is built on - **tabulation and memoization do identical work**, they simply arrive from opposite directions. It also shows why this version needs only $O(1)$ space if you want: nothing beyond `table[i-1]` and `table[i-2]` is ever read again, so two variables would do, whereas memoization must keep the whole cache and the call stack."
---

Filling a table bottom-up, where `table[i] = table[i-1] + table[i-2]`:

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| table[i] | 0 | 1 | 1 | {{a}} | {{b}} | {{c}} | {{d}} |

To fill the table up to index 8, how many additions are performed? {{e}}
