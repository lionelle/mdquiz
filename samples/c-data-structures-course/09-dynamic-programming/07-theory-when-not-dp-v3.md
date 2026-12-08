---
id: m09-theory-when-not-dp-v3
title: When dynamic programming does not help - variation 3
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "If a cache survives between top-level calls, a timing sweep over increasing $n$ measures cache hits rather than the algorithm."
    correct: true
  - text: "Clearing the cache between measurements is what makes the numbers comparable."
    correct: true
  - text: "Memoizing a problem whose subproblems are all distinct still costs memory."
    correct: true
  - text: "Because memoization is faster, its measured times will always be lower than the iterative version's."
  - text: "Warming the cache before timing is the honest way to benchmark a memoized function."
feedback:
  general: "Cache persistence and clearing between measurements are the experimental discipline Project 03 depends on. If the cache persists across top-level calls, then measuring `fib(10)`, `fib(20)`, `fib(30)` in sequence means the later runs find most of their answers already computed - so the numbers you plot describe your loop rather than the algorithm, and they will look impossibly flat. Clearing between measurements is what restores meaning. Expecting memoization to always measure faster than the iterative version is the interesting false one, and it is worth being concrete: memoization is asymptotically far better than plain recursion, but against a **tight iterative loop** it can measure slower at small $n$, because every value costs a function call, a cache probe and a cache write, where the loop costs an addition. $O(n)$ against $O(n)$ leaves only the constant factors, and memoization's are much larger. Warming the cache is not a defensible benchmark either - it measures lookups, which is not the operation you claimed to be timing. Say what you are measuring, and make the measurement match."
---

Select **every** true statement.
