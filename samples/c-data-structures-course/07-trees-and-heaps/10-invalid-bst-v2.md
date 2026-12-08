---
id: m07-invalid-bst-v2
title: Which of these is NOT a valid binary search tree? - variation 2
kind: multiple_choice
points: 1
tags: [module-07, diagram]
choices:
  - file: parts/m07-10-bst-v2-a.md
  - file: parts/m07-10-bst-v2-b.md
    correct: true
  - file: parts/m07-10-bst-v2-c.md
feedback:
  general: "The BST property is not a rule about parents and children - it is a rule about **whole subtrees**. Everything in a node's left subtree must be smaller than that node, and everything in its right subtree larger, however far down it sits. The invalid tree passes the parent-child check at every single edge: 45 is less than 80, so as 80's left child it looks perfectly reasonable, and a student checking only immediate children finds nothing wrong anywhere. But 45 lives in the **right subtree of 60**, and 45 is smaller than 60, so the invariant is broken. The consequence is practical rather than cosmetic: searching for 45 starts at 60, sees 45 is smaller, and goes **left** - into the subtree that does not contain it - and reports not found. A tree that stores a value it cannot find is worse than useless. The reliable way to check this is to carry a running (min, max) range down the recursion, tightening it at each step, or simply to run an in-order traversal and confirm the output is sorted; here it gives 30 40 50 60 45 80 90, which is visibly not."
---

Two of these are valid binary search trees. **One is not.** Select the invalid one.
