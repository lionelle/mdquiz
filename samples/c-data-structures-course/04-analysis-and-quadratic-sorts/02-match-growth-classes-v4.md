---
id: m04-match-growth-classes-v4
title: Match each function to its Big-O class - variation 4
kind: matching
points: 1
tags: [module-04, theory]
pairs:
  - left: "A loop from 0 to n inside a loop from 0 to n"
    right: "$O(n^2)$"
  - left: "Binary search on a sorted array of n items"
    right: "$O(\\log n)$"
  - left: "Reading `arr[i]` for a known `i`"
    right: "$O(1)$"
  - left: "Three nested loops, each running to n"
    right: "$O(n^3)$"
  - left: "One pass over an array of n items"
    right: "$O(n)$"
distractors: ["$O(2^n)$", "$O(n!)$"]
feedback:
  general: "These are the five shapes worth recognizing without having to derive anything. Nesting multiplies, so a loop inside a loop, each running to $n$, does $n \\times n$ work - that is $O(n^2)$ and it is the shape of every quadratic sort in this module. Binary search halves what is left on each step, and the number of times you can halve $n$ before reaching 1 is $\\log_2 n$, so it is $O(\\log n)$ - which is why it stays fast on a million elements. Indexing an array is $O(1)$: the address of element `i` is computed with one multiply and one add, and crucially that cost does not depend on how large the array is or how big `i` is. A single pass over the array is $O(n)$. And three nested loops multiply out to $n \\times n \\times n$, so $O(n^3)$ - the same nesting rule as the quadratic case, applied once more. The two unused classes are real growth rates, just not these. Being able to read a growth class straight off the *structure* of the code, rather than counting operations, is the skill this question is checking."
---

Match each operation to the Big-O class describing its cost. Not every class on the right is used.
