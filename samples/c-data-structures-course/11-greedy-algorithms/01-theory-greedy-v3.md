---
id: m11-theory-greedy-v3
title: What a greedy algorithm does - variation 3
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "Showing a greedy algorithm is **wrong** takes only one counter-example; showing it is right takes a proof."
    correct: true
  - text: "Greedy keeps no record of the choices it did not take, so it cannot undo one later."
    correct: true
  - text: "A greedy algorithm makes the locally best choice at each step and never revisits it."
    correct: true
  - text: "Greedy algorithms always run in $O(n)$ time."
  - text: "If greedy gives the right answer on every input you test, it is correct."
feedback:
  general: "The asymmetry between disproof and proof is the practical heart of this module. Disproving a greedy rule is easy - you need only one input where it loses - but *proving* one takes an argument covering every possible input, which is why greedy correctness is a theorem and why Module 12's proof techniques follow immediately after. Keeping no record of the roads not taken is what makes greedy cheap - there is no table of subproblems and no stack of alternatives - and it is equally what makes it fallible, since there is nothing to back up to when the locally best choice turns out badly. That is the trade in one line. The two false statements: there is no complexity guarantee attached to being greedy, and Dijkstra with a priority queue is $O((V + E) \\log V)$, not linear. And testing is exactly the thing that cannot establish correctness here, because the failing inputs are often rare and unobvious: a greedy rule can be right on every case you happen to try and still be wrong in general, which is precisely why nobody notices until it matters."
---

Select **every** true statement.
