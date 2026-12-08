---
id: m04-match-growth-classes-v2
title: Match each function to its Big-O class - variation 2
kind: matching
points: 1
tags: [module-04, theory]
pairs:
  - left: "$7n^3 + 2n$"
    right: "$O(n^3)$"
  - left: "$\\frac{n}{2} + 8$"
    right: "$O(n)$"
  - left: "$500$"
    right: "$O(1)$"
  - left: "$4n \\log_{10} n$"
    right: "$O(n \\log n)$"
  - left: "$3n^2 - n$"
    right: "$O(n^2)$"
distractors: ["$O(2^n)$", "$O(n!)$"]
feedback:
  general: "Drop the constants and keep the dominant term, and each of these collapses to one of the standard classes. $7n^3 + 2n$ is $O(n^3)$: the $2n$ is outgrown and the 7 is a constant factor. $\\frac{n}{2} + 8$ is $O(n)$ - dividing by 2 is multiplying by the constant $\\frac{1}{2}$, and a fixed $+8$ never changes a growth rate. $500$ does not depend on $n$ at all, so it is $O(1)$. $4n \\log_{10} n$ is $O(n \\log n)$; the base of the logarithm is only a constant factor, which is why we never write it. And $3n^2 - n$ is $O(n^2)$ - subtracting a lower-order term is as harmless as adding one, because $n^2$ outgrows $n$ either way. The two unused classes, exponential and factorial, are both real growth rates, just not these. Note that a **minus** sign does not make anything smaller in the sense that matters: at $n = 1000$, $3n^2 - n$ is 2,999,000, which is still overwhelmingly $n^2$-shaped."
---

Match each function to the Big-O class it belongs to. Not every class on the right is used.
