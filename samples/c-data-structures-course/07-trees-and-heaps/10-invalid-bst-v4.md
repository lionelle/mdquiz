---
id: m07-invalid-bst-v4
title: Which of these is NOT a valid binary search tree? - variation 4
kind: multiple_choice
points: 1
tags: [module-07, diagram]
choices:
  - file: parts/m07-10-bst-v4-b.md
  - file: parts/m07-10-bst-v4-c.md
  - file: parts/m07-10-bst-v4-a.md
    correct: true
feedback:
  general: "The BST property is not a rule about parents and children - it is a rule about **whole subtrees**. Everything in a node's left subtree must be smaller than that node, and everything in its right subtree larger, however far down it sits. In the invalid tree, 100 is the right child of 70, and 100 really is greater than 70, so the local check passes. But 70 is the **left** child of 90, so everything in its subtree must be less than 90 - and 100 is not. This one is worth noticing because it violates in the *upward* direction: the offending value is too **large** for an ancestor, whereas the more familiar version of this bug is a value too small for one. Both come from the same cause, which is checking only one level. Searching for 100 starts at 90, sees 100 is larger, and goes right - away from where 100 actually sits - and reports not found. The reliable check is a running (min, max) range carried down the recursion: on the way into a left child the maximum tightens to the parent's value, on the way into a right child the minimum tightens, and any node outside its inherited range is the violation. An in-order traversal works too: here it gives 60 70 100 90 110, which is not sorted."
---

Two of these are valid binary search trees. **One is not.** Select the invalid one.
