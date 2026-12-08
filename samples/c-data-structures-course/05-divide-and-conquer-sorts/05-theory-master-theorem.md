---
id: m05-theory-master-theorem
title: The merge sort recurrence
kind: multiple_select
points: 1
tags: [module-05, theory]
choices:
  - text: "$T(n) = 2T(n/2) + O(n)$ is the recurrence for merge sort."
    correct: true
  - text: "The $2$ is the number of subproblems, and the $n/2$ is how much smaller each one is."
    correct: true
  - text: "The $+O(n)$ term is the cost of merging the two sorted halves back together."
    correct: true
  - text: "The recurrence solves to $O(n \\log n)$."
    correct: true
  - text: "The recurrence has to be solved by running the algorithm and timing it."
feedback:
  general: "A recurrence describes a recursive algorithm's cost in terms of itself, and each piece of $T(n) = 2T(n/2) + O(n)$ maps onto a line of the code. Merge sort makes **two** recursive calls, hence the 2; each is on **half** the array, hence the $n/2$; and after they return it merges the halves in a single linear pass, hence the $+O(n)$. That is the whole algorithm expressed as arithmetic. The module shows three ways to solve it - drawing the recursion tree, substitution, and the Master Theorem, whose general form is $T(n) = aT(n/b) + O(n^d)$ - and all three give $O(n \\log n)$. Solving the recurrence by running the algorithm and timing it is the one to reject: this is a derivation done on paper, and it holds for every machine and every input. Timing tells you what one computer did on one day; the recurrence tells you why."
---

Select **every** true statement about the recurrence for merge sort.
