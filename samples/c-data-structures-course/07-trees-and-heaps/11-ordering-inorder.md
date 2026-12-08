---
id: m07-ordering-inorder
title: Order the in-order traversal
kind: ordering
points: 1
tags: [module-07, diagram]
items: ["3", "8", "12", "25", "40", "67", "100"]
feedback:
  general: "An in-order traversal visits the left subtree, then the node, then the right subtree - and on a binary search tree that always produces the values in **sorted order**. That is not a coincidence: it falls straight out of the invariant, since everything left of a node is smaller and everything right is larger. Starting at 25, the left subtree gives 3, 8, 12, then 25 itself, then the right subtree gives 40, 67, 100. This is also the cheapest way to check whether a tree really is a valid BST: run an in-order traversal and confirm the output is sorted. If it is not, some node is in the wrong subtree - which is exactly the failure shown in the invalid-BST question."
---

```dot
digraph t { node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.5]; edge [arrowsize=0.6];
  25 -> 8; 25 -> 67; 8 -> 3; 8 -> 12; 67 -> 40; 67 -> 100; }
```

Put the values in the order an **in-order** traversal visits them.
