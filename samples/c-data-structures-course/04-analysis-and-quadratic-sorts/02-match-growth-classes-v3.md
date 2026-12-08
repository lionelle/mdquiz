---
id: m04-match-growth-classes-v3
title: Match each function to its Big-O class - variation 3
kind: matching
points: 1
tags: [module-04, theory]
pairs:
  - left: "$n! + n^2$"
    right: "$O(n!)$"
  - left: "$2^n + n^{100}$"
    right: "$O(2^n)$"
  - left: "$\\log_2(n^3)$"
    right: "$O(\\log n)$"
  - left: "$6n + \\log n$"
    right: "$O(n)$"
  - left: "$\\frac{n^2}{4}$"
    right: "$O(n^2)$"
distractors: ["$O(1)$", "$O(n \\log n)$"]
feedback:
  general: "Keep the fastest-growing term and drop everything else. $n! + n^2$ is $O(n!)$ and $2^n + n^{100}$ is $O(2^n)$ - that second one is the surprising pair, because $n^{100}$ is an enormous polynomial and yet $2^n$ still outgrows it eventually. Every exponential beats every polynomial in the end, which is the whole reason the exponential classes are treated as a category apart. $\\log_2(n^3)$ is the one that requires an actual step: by the logarithm rule it equals $3 \\log_2 n$, so the exponent comes out as a **constant multiplier** and the whole thing is just $O(\\log n)$ - a cube inside a logarithm is nothing like a cube outside one. $6n + \\log n$ is $O(n)$, since $n$ outgrows $\\log n$. And $\\frac{n^2}{4}$ is $O(n^2)$, because dividing by 4 is a constant factor - it is emphatically **not** $O(n)$, which is the mistake to watch for. The two unused classes are both real, just not these."
---

Match each function to the Big-O class it belongs to. Not every class on the right is used.
