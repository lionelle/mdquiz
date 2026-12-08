---
id: m04-ordering-growth-classes-v2
title: Order the growth classes - variation 2
kind: ordering
points: 1
tags: [module-04, theory]
items:
  - "$O(\\log n)$ logarithmic"
  - "$O(n)$ linear"
  - "$O(n \\log n)$ linearithmic"
  - "$O(n^2)$ quadratic"
  - "$O(n^3)$ cubic"
  - "$O(2^n)$ exponential"
feedback:
  general: "Ordered by how fast the cost grows as $n$ increases, slowest first. Logarithmic grows so slowly that doubling $n$ adds a single step - which is why binary search stays fast on enormous inputs. Linear tracks $n$; linearithmic is only slightly worse, which is why $O(n \\log n)$ sorting is considered efficient. Then the polynomials in order of exponent: quadratic, where ten times the input is a hundred times the work, and cubic, where it is a thousand times - a triple-nested loop, which you meet in the naive matrix algorithms. Exponential sits in a different category entirely: it is not simply worse than cubic, it is worse than **every** polynomial, however large the exponent. $2^n$ eventually overtakes $n^{100}$, which is why the boundary between polynomial and exponential is the one computer science treats as fundamental. The gap that matters most in day-to-day practice, though, is the one between $O(n \\log n)$ and $O(n^2)$, because that is the boundary a working program most often crosses."
---

Put these growth classes in order, from the one that grows **slowest** to the one that grows **fastest** as $n$ increases.
