---
id: m11-theory-greedy-fails
title: When greedy gives the wrong answer
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "In the two-stage money game from the module, greedy takes the $2 now and never sees the $100 available down the $1 branch."
    correct: true
  - text: "Greedy is described as a **local optimal search** - it has no view of the choices that follow the one it is making."
    correct: true
  - text: "Whether greedy is optimal depends on the problem, not on the algorithm being written well."
    correct: true
  - text: "Dijkstra is greedy, and it *is* optimal - on graphs with non-negative weights."
    correct: true
  - text: "A greedy algorithm that gives the wrong answer must have a bug in it."
feedback:
  general: "The two-stage money game is the module's own demonstration of the failure mode. Offered $1 or $2, the greedy choice is obviously $2 - and the game then reveals that the $1 branch leads to a further $100. Greedy was not implemented badly; it simply cannot see past the step it is taking, which is what **local optimal search** means and what the module calls *missing the global context*. That is why a wrong answer does not imply a bug: a greedy algorithm returning a suboptimal answer is usually working exactly as designed, and the fault is in choosing greedy for a problem where the greedy choice is not safe. Whether it is safe is a property of the problem, which is why it has to be proved. Dijkstra sits on the other side of that line: greedy, and provably optimal - but only while edge weights are non-negative. That qualifier is the proof's hypothesis, not a footnote."
---

Select **every** true statement.
