---
id: m09-match-dp-approaches-v4
title: Match each approach to its cost - variation 4
kind: matching
points: 1
tags: [module-09, theory]
pairs:
  - left: "Plain recursion"
    right: "$fib(n+1) - 1$ additions, growing by a factor of about 1.618 per step"
  - left: "Memoization (top-down)"
    right: "$n - 1$ additions, with a cache lookup before each one"
  - left: "Tabulation (bottom-up)"
    right: "$n - 1$ additions, in a single loop with no lookups"
  - left: "Binary search"
    right: "Not applicable - Fibonacci is not a search problem"
distractors: ["$n^2$ additions, one per pair of indices", "$n \\log n$ additions, one per level of the tree"]
feedback:
  general: "Putting exact counts against the three Fibonacci approaches makes the gap concrete in a way Big-O does not. Plain recursion performs $fib(n+1) - 1$ additions - 20 for `fib(7)`, 1,346,268 for `fib(30)` - and because that count is itself a Fibonacci number, it multiplies by roughly $\\varphi \\approx 1.618$ for every increment of $n$ rather than adding to it. Both DP approaches do exactly $n - 1$: 6 for `fib(7)`, 29 for `fib(30)`. That they land on the **same** number is the point Project 03 is built on - memoization and tabulation do identical arithmetic and differ only in direction and overhead, with memoization paying for a cache lookup before each addition and a call stack underneath. The binary search row is there deliberately: it is a perfectly good algorithm that simply does not apply, because Fibonacci is a computation rather than a lookup in ordered data, and there is nothing to halve. The two unused options are plausible-looking growth rates that no version here exhibits."
---

Match each approach to the number of additions it performs computing `fib(n)`. Not every option is used.
