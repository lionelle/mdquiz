---
id: m09-theory-growth-comparison
title: What the growth rates mean in practice
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "Iterative Fibonacci is $O(n)$ time: computing `fib(30)` performs 29 additions."
    correct: true
  - text: "Plain recursive Fibonacci grows exponentially, so adding 1 to $n$ multiplies the work by a roughly constant factor."
    correct: true
  - text: "For $n \\ge 2$, adding 1 to $n$ adds exactly **one** addition to the iterative version."
    correct: true
  - text: "Memoization and tabulation both bring the time back to $O(n)$."
    correct: true
  - text: "Plain recursion is $O(n^2)$ - slow, but still polynomial."
feedback:
  general: "The iterative version does $n - 1$ additions, so `fib(30)` costs 29 and each increment of $n$ costs exactly one more - that is what $O(n)$ feels like from the inside. Plain recursion behaves completely differently: the call tree obeys the Fibonacci recurrence itself, so each increment of $n$ multiplies the work by roughly $\\varphi \\approx 1.618$ rather than adding to it. That is the difference between growth that you can extrapolate by adding and growth you can only extrapolate by multiplying, and it is why one becomes unusable long before the other looks slow. It is **not** $O(n^2)$ - quadratic growth would still be polynomial and perfectly tractable at $n = 50$, whereas plain recursive `fib(50)` is not something you can wait for. (Worth knowing: $O(2^n)$ is a valid but loose bound; the tree is unbalanced because the $n-2$ branch is shorter than the $n-1$ branch, so the true base is $\\varphi$, not 2.) Both DP approaches solve each subproblem once and return the cost to $O(n)$."
---

Select **every** true statement about how these three approaches to Fibonacci grow.
