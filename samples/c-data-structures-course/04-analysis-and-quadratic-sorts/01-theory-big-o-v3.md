---
id: m04-theory-big-o-v3
title: What Big-O notation describes - variation 3
kind: multiple_select
points: 1
tags: [module-04, theory]
choices:
  - text: "$O(\\log n)$ and $O(\\log_2 n)$ are different classes, because the base changes the growth rate."
  - text: "Dropping the lower-order terms is valid because they are outgrown as $n$ increases."
    correct: true
  - text: "An algorithm's Big-O class can be determined by timing it on a single input."
  - text: "Counting operations gives a machine-independent measure, which is why Project 01 asks for counts as well as timings."
    correct: true
  - text: "$O(n \\log n)$ grows more slowly than $O(n^2)$."
    correct: true
feedback:
  general: "Every rule for simplifying a Big-O expression comes from the same place: only the behavior as $n$ grows large is being described. Lower-order terms are dropped because they are outgrown - in $3n^2 + 24$, the 24 is most of the cost at $n = 2$ and utterly irrelevant at $n = 2000$. And $O(n \\log n)$ really does grow more slowly than $O(n^2)$, which is the gap that separates a usable sort from an unusable one at scale. The logarithm base is the neat case: $\\log_2 n$ and $\\log_{10} n$ differ by a constant multiplier, and constant multipliers are exactly what Big-O discards, so they are the **same** class - which is why nobody writes the base. The timing statement is the important false one, and it is the reason Project 01 asks for operation counts rather than a stopwatch alone. A single timing is one point on a curve, and one point determines nothing; worse, it is contaminated by your processor, your compiler's optimizer and whatever else the machine is doing. To see a growth rate you have to vary $n$ and watch how the cost responds - and counting operations gives you a number that means the same thing on every machine."
---

Select **every** true statement.
