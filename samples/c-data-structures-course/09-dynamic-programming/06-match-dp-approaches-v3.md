---
id: m09-match-dp-approaches-v3
title: Match each approach to how it behaves - variation 3
kind: matching
points: 1
tags: [module-09, theory]
pairs:
  - left: "Plain recursion"
    right: "Computes `fib(3)` five separate times on the way to `fib(7)`"
  - left: "Memoization"
    right: "Computes `fib(3)` once, then reads it from the cache"
  - left: "Tabulation with a full table"
    right: "Computes `fib(3)` once, before anything that needs it is asked for"
  - left: "Iterative, keeping only the last two values"
    right: "Never stores `fib(3)` at all once it has moved past it"
distractors: ["Computes `fib(3)` only if the caller asks for it directly", "Skips `fib(3)` entirely by halving the problem"]
feedback:
  general: "Following one subproblem across all four approaches is the clearest way to see what actually differs. Plain recursion derives `fib(3)` from scratch on every branch that needs it - **five** separate times on the way to `fib(7)`, each rebuilding the whole subtree beneath it. (One genuine computation and four wasted repeats, which is the cost memoization removes.) Memoization computes it once and turns every later request into a lookup, but note the ordering: it is computed **on demand**, the first time something asks. Tabulation computes it before anything asks, simply because the loop reaches index 3 on its way up - which is the essential difference between the two DP styles, demand-driven versus systematic. The iterative two-variable version is the interesting fourth case: it computes `fib(3)` in passing and then **discards** it, because once the window has moved past it that value can never be needed again. Same $O(n)$ time as the DP versions, less memory, and it works precisely because this recurrence never looks back more than two cells - a property not every DP problem has."
---

Match each way of computing Fibonacci to how it treats the subproblem `fib(3)`. Not every option is used.
