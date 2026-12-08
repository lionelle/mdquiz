---
id: m05-theory-master-theorem-v3
title: The merge sort recurrence - variation 3
kind: multiple_select
points: 1
tags: [module-05, theory]
choices:
  - text: "$T(n) = T(n/2) + O(1)$ describes binary search, and solves to $O(\\log n)$."
    correct: true
  - text: "The one call and the constant work mean the recursion tree is a single path, not a branching tree."
    correct: true
  - text: "Because the problem halves each time, the number of levels is $\\log_2 n$."
    correct: true
  - text: "Halving the problem is what makes something $O(\\log n)$, whatever else the recurrence says."
  - text: "This recurrence and merge sort's differ only in the constant factors, so both are $O(n \\log n)$."
feedback:
  general: "Binary search discards half the remaining range and then searches the other half - **one** recursive call, and a constant amount of work to decide which half - which is exactly $T(n) = T(n/2) + O(1)$. Because there is only one call, the recursion tree is not a tree at all but a single chain, and the total cost is just the number of links in that chain: $\\log_2 n$. Comparing it with merge sort's $T(n) = 2T(n/2) + O(n)$ shows how much the two other symbols matter. Both halve the problem, yet one is $O(\\log n)$ and the other $O(n \\log n)$ - a difference of a factor of $n$, which is why this recurrence and merge sort's do not differ merely in their constant factors. That also settles the claim that halving alone makes something $O(\\log n)$: halving is **not** sufficient on its own. $T(n) = 2T(n/2) + O(n)$ halves too and is $O(n \\log n)$; $T(n) = 2T(n/2) + O(1)$ halves and is $O(n)$. What decides the answer is the interaction of all three - how many calls, how much smaller, and how much work per call - which is precisely what the Master Theorem exists to resolve."
---

Consider the recurrence $T(n) = T(n/2) + O(1)$.

Select **every** true statement.
