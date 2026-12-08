---
id: m11-theory-greedy-fails-v4
title: When greedy gives the wrong answer - variation 4
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "Greedy is described as a **local optimal search** - it has no view of the choices that follow the one it is making."
    correct: true
  - text: "In the two-stage money game, greedy takes the $2 now and never sees the $100 available down the $1 branch."
    correct: true
  - text: "Whether greedy is optimal depends on the problem, not on how well the algorithm is written."
    correct: true
  - text: "Adding lookahead of one extra step would make any greedy algorithm optimal."
  - text: "A problem where greedy fails has no efficient exact solution."
feedback:
  general: "The money game is the module's own demonstration, and the phrase to attach to it is **local optimal search**: greedy evaluates the step in front of it and nothing beyond, so a $2 that leads nowhere beats a $1 that leads to $100. The algorithm is not broken - it is doing precisely what it was designed to do - which is why optimality is a property of the *problem*, decided by whether the greedy choice happens to be safe, and why that has to be proved rather than assumed. The two false statements are both tempting fixes that do not work. Lookahead of one step just moves the problem: build a three-stage game and one-step lookahead misses the payoff at stage three, and by the time you look ahead far enough to be safe you are doing exhaustive search and have abandoned greedy entirely. And greedy failing says nothing about the problem being hard - coin change with arbitrary denominations defeats greedy and is solved exactly by dynamic programming in polynomial time. Greedy failing means *use a different technique*, not *give up on the optimum*."
---

Select **every** true statement.
