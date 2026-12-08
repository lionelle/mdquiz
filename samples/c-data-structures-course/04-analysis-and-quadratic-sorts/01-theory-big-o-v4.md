---
id: m04-theory-big-o-v4
title: What Big-O notation describes - variation 4
kind: multiple_select
points: 1
tags: [module-04, theory]
choices:
  - text: "Two algorithms in the same Big-O class must perform the same number of operations."
  - text: "A loop nested inside another, each running to $n$, is normally $O(n^2)$."
    correct: true
  - text: "Adding a fixed number of extra steps to a loop body raises its complexity class."
  - text: "A loop that halves the range it is searching on each pass is normally $O(\\log n)$."
    correct: true
  - text: "$3n^2 + 24$ and $n^2$ belong to the same class."
    correct: true
feedback:
  general: "The two loop shapes in this list are the ones worth recognizing on sight, because between them they cover most of what you will meet. Nesting multiplies: an inner loop running $n$ times for each of $n$ outer passes is $n \\times n$ work, hence $O(n^2)$ - that is the shape of every quadratic sort in this module. Halving is the opposite: each pass throws away half of what is left, so the number of passes is how many times you can halve $n$ before reaching 1, which is $\\log_2 n$. That is why binary search stays fast on enormous inputs. And $3n^2 + 24$ is $O(n^2)$, since the 3 is a constant factor and the 24 is outgrown. The two false statements both misread what a class is. Belonging to the same class means growing the *same way*, not costing the same: two $O(n)$ algorithms might do $n$ and $50n$ operations, and on real data that factor of 50 matters enormously - Big-O is deliberately silent about it. And adding a fixed number of steps to a loop body multiplies the cost by a constant, which changes nothing about the class: a loop doing 5 operations per pass and one doing 500 are both $O(n)$."
---

Select **every** true statement.
