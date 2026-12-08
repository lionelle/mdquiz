---
id: m11-theory-greedy
title: What a greedy algorithm does
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "A greedy algorithm makes the locally best choice at each step and never revisits it."
    correct: true
  - text: "Greedy algorithms are usually simple to write and fast to run."
    correct: true
  - text: "A greedy choice does not always lead to a globally optimal answer."
    correct: true
  - text: "When greedy *is* optimal, that has to be proved - it is not obvious from the code."
    correct: true
  - text: "A greedy algorithm explores every possibility and keeps the best."
feedback:
  general: "Greedy means committing: take whatever looks best right now, and never back out. That gives simple code and good speed, because there is no backtracking and no table of subproblems to maintain - the contrast with dynamic programming, which keeps results precisely so it *can* reconsider. The catch is that a locally optimal sequence of choices need not be globally optimal, and whether it is depends entirely on the problem. Making change with coins 1, 5, 10, 25 works greedily; add a 21-coin and it stops working. So when a greedy algorithm is correct, that correctness is a theorem requiring proof - which is why this module is paired with the proof techniques in Module 12 and why Dijkstra's correctness is shown by induction and by loop invariant. Exploring every possibility and keeping the best describes exhaustive search, which is the opposite approach."
---

Select **every** true statement.
