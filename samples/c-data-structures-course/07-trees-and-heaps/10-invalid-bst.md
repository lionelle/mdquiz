---
id: m07-invalid-bst
title: Which of these is NOT a valid binary search tree?
kind: multiple_choice
points: 1
tags: [module-07, diagram]
choices:
  - file: parts/m07-10-bst-c.md
    correct: true
  - file: parts/m07-10-bst-a.md
  - file: parts/m07-10-bst-b.md
feedback:
  general: "The BST property is not a rule about parents and children - it is a rule about **whole subtrees**. Everything in a node's left subtree must be smaller than that node, and everything in its right subtree larger, however far down it sits. The invalid tree passes the parent-child check at every single edge: 20 is less than 30, and 60 is greater than 30, so a student checking only immediate children finds nothing wrong. But 60 lives in the **left subtree of 50**, and 60 is greater than 50, so the invariant is broken. The consequence is practical rather than cosmetic: searching for 60 starts at 50, sees 60 is larger, and goes **right** - into the subtree that does not contain it - and reports not found. A tree that stores a value it cannot find is worse than useless. The usual way to check this properly is to carry a running (min, max) range down the recursion, or simply to do an in-order traversal and confirm the output is sorted."
---

Two of these are valid binary search trees. **One is not.** Select the invalid one.
