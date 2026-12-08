---
id: m11-theory-greedy-v2
title: What a greedy algorithm does - variation 2
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "Greedy keeps no table of subproblem results, which is why it uses less memory than dynamic programming."
    correct: true
  - text: "A greedy algorithm does no backtracking - once a choice is made it stands."
    correct: true
  - text: "Two different greedy rules on the same problem can give different answers, and only one may be optimal."
    correct: true
  - text: "If a greedy algorithm is fast, it is optimal."
  - text: "Greedy and dynamic programming are the same technique described differently."
feedback:
  general: "Greedy's advantages all follow from what it refuses to do. It never reconsiders, so there is no backtracking; it never needs an earlier subproblem again, so there is no table to keep - which is exactly why it is both faster and lighter than dynamic programming when it applies. The activity-selection example shows how two rules on one problem can differ: selecting by earliest **finish** time is optimal, while selecting by earliest **start** time is a perfectly reasonable-looking greedy rule that gives a worse answer. Same problem, same greedy shape, different rule, different result - which is why 'be greedy' is not an algorithm until you say *greedy about what*. The two false statements are both category errors. Speed says nothing about correctness: a wrong greedy algorithm is usually the fastest of the options, and that is what makes it tempting. And greedy is not DP: DP stores subproblem results precisely so it *can* weigh alternatives, while greedy commits and moves on. They are opposite responses to the same difficulty."
---

Select **every** true statement.
