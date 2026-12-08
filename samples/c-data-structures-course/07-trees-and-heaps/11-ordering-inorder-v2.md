---
id: m07-ordering-inorder-v2
title: Order the in-order traversal - variation 2
kind: ordering
points: 1
tags: [module-07, diagram]
items: ["4", "9", "17", "30", "45", "64", "120"]
feedback:
  general: "An in-order traversal visits the left subtree, then the node, then the right subtree - and on a binary search tree that always produces the values in **sorted order**. That is not a coincidence: it falls straight out of the invariant, since everything left of a node is smaller and everything right is larger. Starting at 30, the left subtree gives 4, 9, 17, then 30 itself, then the right subtree gives 45, 64, 120. Notice that you never have to compare anything - the traversal simply walks the structure, and the sortedness is a property the tree already had. This is also the cheapest way to check whether a tree really is a valid BST: run an in-order traversal and confirm the output is non-decreasing. If it is not, some node is sitting in the wrong subtree, which is exactly the failure the invalid-BST question shows."
---

```dot
digraph t { node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.5]; edge [arrowsize=0.6];
  30 -> 9; 30 -> 64; 9 -> 4; 9 -> 17; 64 -> 45; 64 -> 120; }
```

Put the values in the order an **in-order** traversal visits them.
