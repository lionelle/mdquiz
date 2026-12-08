---
id: m04-ordering-growth-classes-v4
title: Order the growth classes - variation 4
kind: ordering
points: 1
tags: [module-04, theory]
items:
  - "$O(1)$ constant"
  - "$O(\\log n)$ logarithmic"
  - "$O(n)$ linear"
  - "$O(n^2)$ quadratic"
  - "$O(n^3)$ cubic"
  - "$O(n!)$ factorial"
feedback:
  general: "Ordered by how fast the cost grows as $n$ increases, slowest first. Constant does not grow at all - the cost is the same for $n = 10$ and $n = 10{,}000{,}000$. Logarithmic grows so slowly that doubling $n$ adds a single step. Linear tracks $n$ directly. Then the polynomials by exponent: quadratic, where ten times the input is a hundred times the work, and cubic, where it is a thousand times. Factorial is the worst class in this list and by a wide margin - it outgrows every exponential, let alone every polynomial. It is the cost of trying all orderings of $n$ things, which is why the brute-force approach to the traveling salesman problem is hopeless at $n = 20$: $20!$ is about $2.4 \\times 10^{18}$, more operations than you could execute in a human lifetime. Two things to notice. Nothing here sits between $O(1)$ and $O(\\log n)$, because you cannot do less than constant work. And the practical dividing line is around $O(n^2)$ - below it algorithms scale to large data, above it they do not, whatever the constant factors."
---

Put these growth classes in order, from the one that grows **slowest** to the one that grows **fastest** as $n$ increases.
