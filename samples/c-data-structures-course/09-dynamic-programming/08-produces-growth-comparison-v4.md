---
id: m09-theory-growth-comparison-v4
title: What the growth rates mean in practice - variation 4
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "For $n \\ge 2$, adding 1 to $n$ adds exactly **one** addition to the iterative version."
    correct: true
  - text: "Memoization and tabulation perform the same number of additions as each other."
    correct: true
  - text: "The recursive and iterative versions return the same answer; only the amount of work differs."
    correct: true
  - text: "Because both DP versions are $O(n)$, they will run in the same wall-clock time."
  - text: "The recursive version is wrong as well as slow, since it recomputes values."
feedback:
  general: "What does and does not change between the approaches is worth pinning down. The iterative version does $n - 1$ additions, so each increment of $n$ costs exactly one more - additive growth, the thing you can extrapolate in your head. Memoization and tabulation both perform exactly $n - 1$ too, which is the observation Project 03 rests on: they do **identical arithmetic** and differ only in direction and overhead. And every version returns the same number, because they all implement the same recurrence - which is precisely why the recursive version is not *wrong*, only slow. Recomputation is waste, not error; plain recursive `fib(30)` gives the correct 832,040, it just performs 1,346,268 additions to get there instead of 29. Expecting two $O(n)$ versions to run in the same wall-clock time is the subtler false one and worth being careful about. Sharing a complexity class does **not** mean sharing a runtime: memoization pays a function call, a cache probe and a cache write per value, while tabulation pays an array write inside a tight loop, so tabulation is typically several times faster in practice. Big-O deliberately discards exactly the constant factors that decide which of two $O(n)$ implementations you should ship."
---

Select **every** true statement about how these approaches to Fibonacci grow.
