---
id: m09-ordering-tabulation-v3
title: Order the steps of a memoized solution - variation 3
kind: ordering
points: 1
tags: [module-09, theory]
items:
  - "Check the cache for fib(5); it is empty, so recurse"
  - "Check the cache for fib(4); it is empty, so recurse"
  - "Reach the base cases fib(1) and fib(0) and return them directly"
  - "Store fib(2), then fib(3), then fib(4) in the cache as the recursion unwinds"
  - "Reach fib(3) again from the right-hand branch and read it straight from the cache"
  - "Store fib(5) in the cache and return it"
feedback:
  general: "Memoization runs in the opposite direction from tabulation, and this ordering is the clearest way to see it. It starts at the **top**, at `fib(5)`, and descends: each call checks the cache first, finds nothing on the way down, and keeps recursing until it hits the base cases. Only then does anything get stored - the cache fills on the way back **up**, as each frame returns and records its result. The payoff comes when the right-hand branch of `fib(5)` asks for `fib(3)`: that value was cached during the unwinding of the left branch, so the whole subtree collapses into a single read. That one substitution is what turns exponential into linear. Two consequences worth carrying: the cells end up filled in the same *set* but a different **order** than tabulation produces, and memoization needs the call stack all the way down before it can store anything, which is why it uses more space and why it can overflow on a large $n$ where tabulation cannot."
---

A memoized (top-down) solution computes `fib(5)`. Put these steps in the order they happen.
