---
id: m07-invalid-bst-v3
title: Which of these is NOT a valid binary search tree? - variation 3
kind: multiple_choice
points: 1
tags: [module-07, diagram]
choices:
  - file: parts/m07-10-bst-v3-b.md
    correct: true
  - file: parts/m07-10-bst-v3-a.md
  - file: parts/m07-10-bst-v3-c.md
feedback:
  general: "The BST property is not a rule about parents and children - it is a rule about **whole subtrees**. Everything in a node's left subtree must be smaller than that node, and everything in its right subtree larger, however far down it sits. In the invalid tree, 20 sits as the left child of 50, and 20 is indeed less than 50, so the immediate parent-child check passes. But 50 is the **right** child of 30, which means everything beneath it must be greater than 30 - and 20 is not. Searching for 20 starts at the root, sees 20 is less than 30, and goes left into a subtree that does not contain it. The value is in the tree and unreachable, which is the worst kind of wrong: no crash, no error, just a lookup that quietly answers 'not found'. Note how small the trees here are - four nodes - and the violation still hides from a casual read, which is precisely why 'check each node against its children' is not a valid test. An in-order traversal is: it gives 10 30 20 50 60 here, and the 30 before 20 is the giveaway."
---

Two of these are valid binary search trees. **One is not.** Select the invalid one.
