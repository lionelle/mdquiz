---
id: m11-theory-greedy-v4
title: What a greedy algorithm does - variation 4
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "A greedy algorithm explores every possibility and keeps the best."
  - text: "Greedy algorithms are usually simple to write and fast to run."
    correct: true
  - text: "Dijkstra's algorithm is greedy: it commits to the closest unfinalized vertex and never revises it."
    correct: true
  - text: "Greedy is sometimes used deliberately as an approximation when the optimal answer is too expensive to compute."
    correct: true
  - text: "A problem where greedy fails cannot be solved correctly by any algorithm."
feedback:
  general: "Greedy is a strategy for *structuring* a solution, not a search: it commits to one choice at each step and moves on, which is what makes it simple and fast and also what makes it fallible. Dijkstra is the module's worked example of greedy done right - finalize the closest unvisited vertex, never revise it - and it is provably optimal so long as the weights are non-negative. The approximation point is worth knowing, because it changes how you should think about greedy failing. For genuinely hard problems, where computing the true optimum would take exponential time, a greedy algorithm that gets close in $O(n \\log n)$ is often the right engineering answer; 'not optimal' and 'not useful' are different things. The two false statements: exploring every possibility is exhaustive search, the opposite approach. And greedy failing says nothing about the problem being unsolvable - it usually means you need dynamic programming or exhaustive search instead. Coin change with arbitrary denominations is exactly that case: greedy fails, and DP solves it exactly."
---

Select **every** true statement.
