---
id: m04-match-growth-classes
title: Match each function to its Big-O class
kind: matching
points: 1
tags: [module-04, theory]
pairs:
  - left: "$5n^2 + 5n$"
    right: "$O(n^2)$"
  - left: "$3n + 100$"
    right: "$O(n)$"
  - left: "$10000$"
    right: "$O(1)$"
  - left: "$n \\log_2 n$"
    right: "$O(n \\log n)$"
  - left: "$2^{n-1}$"
    right: "$O(2^n)$"
distractors: ["$O(n!)$", "$O(n^3)$"]
feedback:
  general: "Drop the constants and keep the dominant term, and each of these collapses to one of the standard classes. $5n^2 + 5n$ is $O(n^2)$: the $5n$ is outgrown and the 5 is a constant factor. $3n + 100$ is $O(n)$ - adding a fixed 100 never changes a growth rate. $10000$ does not depend on $n$ at all, so it is $O(1)$, constant. $n \\log_2 n$ is $O(n \\log n)$; the base of the logarithm is only a constant factor, which is why we do not write it. And $2^{n-1}$ is $2^n / 2$, so halving is again a constant factor and it is $O(2^n)$ - exponential. The two unused classes, factorial and cubic, are both real growth rates, just not these."
---

Match each function to the Big-O class it belongs to. Not every class on the right is used.
