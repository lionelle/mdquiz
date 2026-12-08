---
id: m05-theory-master-theorem-v4
title: The merge sort recurrence - variation 4
kind: multiple_select
points: 1
tags: [module-05, theory]
choices:
  - text: "This is quick sort's **worst** case, where the pivot lands at one end every time."
    correct: true
  - text: "It solves to $O(n^2)$."
    correct: true
  - text: "The recursion is $n$ levels deep rather than $\\log n$, which is where the extra factor comes from."
    correct: true
  - text: "It describes merge sort on reverse-sorted input."
  - text: "Because there is only one recursive call, it must be cheaper than merge sort's two."
feedback:
  general: "$T(n) = T(n-1) + O(n)$ is what quick sort degenerates to when partitioning goes as badly as possible: the pivot lands at an end, so one side is empty and the other holds $n-1$ elements, leaving a single recursive call on a problem barely smaller than the one you started with. Because the size drops by **one** rather than by a *factor*, the recursion is $n$ levels deep, and each level still does $O(n)$ work partitioning - so the total is $n \\times O(n) = O(n^2)$. One recursive call against merge sort's two is the instructive false one, and the intuition it appeals to is a real trap. Fewer recursive calls is not automatically cheaper: what governs the depth is how fast the subproblem **shrinks**, not how many pieces it is cut into. Merge sort's two calls each on $n/2$ give $\\log n$ levels; this one call on $n-1$ gives $n$ levels, and $n$ is enormously worse than $\\log n$. Subtracting is not dividing, and that single distinction separates $O(n \\log n)$ from $O(n^2)$. And merge sort cannot produce this recurrence at all: it splits positionally at the midpoint, so it always gets $2T(n/2)$ whatever the input looks like."
---

Consider the recurrence $T(n) = T(n-1) + O(n)$.

Select **every** true statement.
