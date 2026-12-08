---
id: m04-theory-big-o-v2
title: What Big-O notation describes - variation 2
kind: multiple_select
points: 1
tags: [module-04, theory]
choices:
  - text: "$O(n)$ and $O(100n)$ describe different growth classes."
  - text: "Big-O describes how the cost **grows**, so the classification holds whatever machine you run on."
    correct: true
  - text: "Doubling the input doubles the running time of an $O(n^2)$ algorithm."
  - text: "An $O(n)$ algorithm can still be slower than an $O(n^2)$ one on a small input."
    correct: true
  - text: "$\\Theta$ (theta) is used when the upper and lower bounds match."
    correct: true
feedback:
  general: "Big-O answers one question: how does the cost grow as the input grows? Because it is a statement about *growth*, it is independent of hardware - a faster processor changes the seconds but not the shape of the curve, which is exactly why counting operations is a more portable measure than timing. $\\Theta$ is the notation for the case where the upper and lower bounds agree, so you can say the cost grows *exactly* like that function rather than merely no faster. The small-input statement is true and worth taking seriously: constants and lower-order terms are discarded precisely because they stop mattering **as $n$ grows**, so at small $n$ they may dominate entirely. An $O(n^2)$ algorithm with tiny constants routinely beats an $O(n \\log n)$ one on twenty elements, which is why real sort implementations switch to insertion sort for small subarrays. The two false statements: $O(n)$ and $O(100n)$ are the **same** class, since 100 is a constant factor and constant factors are exactly what gets dropped. And doubling the input **quadruples** the work for $O(n^2)$ - squaring the input growth is what quadratic means, and it is the single most useful thing to be able to predict."
---

Select **every** true statement.
