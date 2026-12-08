---
id: m09-produces-dp-table-v3
title: Fill the tabulation table - variation 3
kind: fill_in_blank
points: 1
tags: [module-09, code-output]
blanks:
  a:
    answers: ["5"]
    match: exact
  b:
    answers: ["11"]
    match: exact
  c:
    answers: ["21"]
    match: exact
  d:
    answers: ["43"]
    match: exact
  e:
    answers: ["6"]
    match: exact
feedback:
  general: "This is not Fibonacci - the recurrence weights the older term by 2, so each cell is `table[i-1] + 2 * table[i-2]`. Working forwards from the base cases 1 and 1: `table[2] = 1 + 2(1) = 3`; `table[3] = 3 + 2(1) = 5`; `table[4] = 5 + 2(3) = 11`; `table[5] = 11 + 2(5) = 21`; `table[6] = 21 + 2(11) = 43`. The mechanics of tabulation are identical whatever the recurrence: fill forwards from the base cases, and each cell depends only on cells already filled. That is the whole requirement, and it is why the loop can be written without knowing anything about the mathematics. Counting operations here needs care about what you are counting - indices 2 through 7 is six cells, so six *iterations*, though each does an addition **and** a multiplication rather than the single addition Fibonacci needs. Being explicit about which operation you are counting is exactly the discipline Project 03 asks for, since 'number of operations' is meaningless until you say which."
---

Filling a table bottom-up, where `table[i] = table[i-1] + 2 * table[i-2]`:

| i | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
| :-- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| table[i] | 1 | 1 | 3 | {{a}} | {{b}} | {{c}} | {{d}} |

Counting from index 2 up to and including index 7, how many cells are computed? {{e}}
