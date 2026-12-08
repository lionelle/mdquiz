---
id: m04-ordering-growth-classes
title: Order the growth classes
kind: ordering
points: 1
tags: [module-04, theory]
items:
  - "$O(1)$ constant"
  - "$O(\\log n)$ logarithmic"
  - "$O(n)$ linear"
  - "$O(n \\log n)$ linearithmic"
  - "$O(n^2)$ quadratic"
  - "$O(2^n)$ exponential"
  - "$O(n!)$ factorial"
feedback:
  general: "Ordered by how fast the cost grows as $n$ increases, slowest first. Constant does not grow at all. Logarithmic grows so slowly that doubling $n$ adds a single step - which is why binary search stays fast on enormous inputs. Linear tracks $n$; linearithmic is only slightly worse, which is why $O(n \\log n)$ sorting is considered efficient. Quadratic is where things stop scaling: ten times the input is a hundred times the work. Exponential and factorial are in a different category again - they become unusable at input sizes you could count on your fingers, which is why plain recursive Fibonacci fails at $n = 50$ while an $O(n^2)$ algorithm handles $n = 50{,}000$ comfortably. The gap that matters most in practice is the one between $O(n \\log n)$ and $O(n^2)$, because that is the boundary a working program most often crosses."
---

Put these growth classes in order, from the one that grows **slowest** to the one that grows **fastest** as $n$ increases.
