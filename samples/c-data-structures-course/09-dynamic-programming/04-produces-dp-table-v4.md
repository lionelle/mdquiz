---
id: m09-produces-dp-table-v4
title: Fill the tabulation table - variation 4
kind: fill_in_blank
points: 1
tags: [module-09, code-output]
blanks:
  a:
    answers: ["3"]
    match: exact
  b:
    answers: ["5"]
    match: exact
  c:
    answers: ["8"]
    match: exact
  d:
    answers: ["13"]
    match: exact
  e:
    answers: ["5"]
    match: exact
feedback:
  general: "The recurrence is the familiar `table[i] = table[i-1] + table[i-2]`, but the **base cases are 1 and 1** rather than 0 and 1, so the whole sequence is shifted: 1, 1, 2, 3, 5, 8, 13. Every value is the same set of Fibonacci numbers, just starting one place further along - `table[i]` here equals `fib(i+1)` in the 0-based convention. That is worth noticing, because 'the Fibonacci sequence' is written both ways in different textbooks and getting the base cases wrong is the most common way to produce an answer that is off by exactly one position and looks almost right. The mechanics are unchanged: fill forwards, each cell reading the two before it, no recursion. Filling indices 2 through 6 is five additions, one per computed cell - the count depends only on how many cells you fill, not on what the base cases were. And as always, since each cell reads only the two before it, the table could be collapsed to two variables for $O(1)$ space."
---

Filling a table bottom-up, where `table[i] = table[i-1] + table[i-2]`:

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| table[i] | 1 | 1 | 2 | {{a}} | {{b}} | {{c}} | {{d}} |

To fill the table up to index 6, how many additions are performed? {{e}}
