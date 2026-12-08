---
id: m07-ordering-inorder-v4
title: Order the in-order traversal - variation 4
kind: ordering
points: 1
tags: [module-07, diagram]
items: ["6", "13", "22", "41", "60", "77", "150"]
feedback:
  general: "An in-order traversal visits the left subtree, then the node, then the right subtree, and on a binary search tree that always yields the values in **sorted order** - a direct consequence of the invariant that everything left of a node is smaller and everything right is larger. Starting at 41: descend left to 13, then further left to 6, which has no children, so 6 is emitted first. Back at 13, emit it, then its right child 22. Back at the root, emit 41. Then the right subtree in the same pattern: 60, 77, 150. Working an in-order traversal by hand is easiest if you remember that the **leftmost** node in the whole tree is always emitted first and the **rightmost** last - so you can check the two ends of your answer instantly, before verifying anything in between. Here 6 is the leftmost and 150 the rightmost, which they are. This is also the cheapest complete test that a tree is a valid BST: if the in-order output is not sorted, some node is in the wrong subtree."
---

```dot
digraph t { node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.5]; edge [arrowsize=0.6];
  41 -> 13; 41 -> 77; 13 -> 6; 13 -> 22; 77 -> 60; 77 -> 150; }
```

Put the values in the order an **in-order** traversal visits them.
