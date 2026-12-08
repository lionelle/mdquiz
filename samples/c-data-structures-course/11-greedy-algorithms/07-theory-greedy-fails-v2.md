---
id: m11-theory-greedy-fails-v2
title: When greedy gives the wrong answer - variation 2
kind: multiple_select
points: 1
tags: [module-11, theory]
choices:
  - text: "Greedy fails when a locally worse choice opens up a much better option later."
    correct: true
  - text: "A greedy algorithm that gives the wrong answer must have a bug in it."
  - text: "The same problem can have one greedy rule that is optimal and another that is not."
    correct: true
  - text: "When greedy fails, another technique such as dynamic programming may still find the exact answer efficiently."
    correct: true
  - text: "Greedy is safe as long as you check the result afterwards."
feedback:
  general: "The failure mode has one shape: a locally worse choice that leads somewhere much better. The module's two-stage money game is the cleanest illustration - take the $2 rather than the $1 and you never see the $100 sitting down the other branch. Nothing is implemented badly; greedy simply cannot see past the step it is taking, which is what **local optimal search** means. That is why the bug statement is false: a greedy algorithm returning a suboptimal answer is usually working exactly as designed, and the mistake was choosing greedy for a problem where the greedy choice is not safe. Activity selection shows that two rules on one problem can differ - earliest *finish* is optimal, earliest *start* is not - so 'be greedy' is not an algorithm until you say greedy about what. And greedy failing does not mean the problem is hard - it means greedy was the wrong tool. Dynamic programming, which keeps subproblem results precisely so it *can* weigh alternatives, often solves the same problem exactly and efficiently. Checking the result afterwards is no safeguard either, because that requires knowing the optimum, and if you knew that you would not have needed the algorithm."
---

Select **every** true statement.
