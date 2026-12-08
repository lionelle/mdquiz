---
id: m04-theory-big-o
title: What Big-O notation describes
kind: multiple_select
points: 1
tags: [module-04, theory]
choices:
  - text: "Big-O describes the **worst case** growth rate of an algorithm."
    correct: true
  - text: "Only the fastest-growing term is kept, so $3n^2 + 24$ is $O(n^2)$."
    correct: true
  - text: "Constant factors are dropped, so $2n - 1$ is $O(n)$."
    correct: true
  - text: "$\\Omega$ (omega) describes a **lower** bound, the best case."
    correct: true
  - text: "Big-O tells you how many seconds an algorithm will take to run."
feedback:
  general: "Big-O answers one question: how does the cost grow as the input grows? Because it is about growth, everything that does not affect growth is discarded - constant factors and every term but the fastest-growing one. So $3n^2 + 24$ is $O(n^2)$, and the $2n - 1$ operations from the find-the-largest example are $O(n)$. Big-O is specifically the **worst case**; $\\Omega$ is the matching lower bound, and it is worth stating the condition that produces it (for instance $\\Omega(n)$ for a sort *when the array is already in order*). The false statement is the one to reject firmly: Big-O says nothing about seconds. It describes how the work **grows**, which is a property of the algorithm and holds on any machine - timings depend on your processor, your compiler and whatever else is running, which is exactly why Project 01 has you count operations as well as time them."
---

Select **every** true statement.
