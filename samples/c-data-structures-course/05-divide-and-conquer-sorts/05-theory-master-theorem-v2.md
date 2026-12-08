---
id: m05-theory-master-theorem-v2
title: The merge sort recurrence - variation 2
kind: multiple_select
points: 1
tags: [module-05, theory]
choices:
  - text: "Changing the recurrence to $T(n) = 2T(n/2) + O(1)$ would still give $O(n \\log n)$."
  - text: "In $T(n) = aT(n/b) + O(n^d)$, the $a$ counts the subproblems and the $b$ says how much smaller each is."
    correct: true
  - text: "A recurrence needs a base case, such as $T(1) = O(1)$, or it describes nothing."
    correct: true
  - text: "The $+O(n)$ in merge sort's recurrence comes from the merge, not from the two recursive calls."
    correct: true
  - text: "The recurrence for merge sort would be $T(n) = T(n/2) + O(n)$ if it were written correctly."
feedback:
  general: "A recurrence describes a recursive algorithm's cost in terms of itself, and every symbol in $T(n) = aT(n/b) + O(n^d)$ maps onto something in the code: $a$ is how many recursive calls the function makes, $b$ is the factor by which each call shrinks the problem, and $O(n^d)$ is the work the function does itself, outside the calls. For merge sort that is $a = 2$, $b = 2$, and $O(n)$ from the merge. A base case is genuinely required - without $T(1) = O(1)$ the definition is circular and describes no function at all, which is the mathematical mirror of a recursion with no stopping condition. The two false statements are worth working through. $T(n) = 2T(n/2) + O(1)$ is **not** $O(n \\log n)$: with only constant work per call the cost is dominated by the sheer number of calls, of which there are about $n$, so it comes to $O(n)$. And merge sort makes **two** calls, not one - writing $T(n/2)$ once would describe binary search, which solves to $O(\\log n)$, an entirely different algorithm."
---

Select **every** true statement about recurrences.
