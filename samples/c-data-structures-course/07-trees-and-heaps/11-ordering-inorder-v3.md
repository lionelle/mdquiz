---
id: m07-ordering-inorder-v3
title: Order the in-order traversal - variation 3
kind: ordering
points: 1
tags: [module-07, diagram]
items: ["7", "16", "29", "52", "70", "88", "105"]
feedback:
  general: "An in-order traversal visits the left subtree, then the node, then the right subtree - and on a binary search tree that always produces the values in **sorted order**, straight from the invariant that everything left of a node is smaller. Starting at 52, the left subtree yields 7, 16, 29, then 52 itself, then the right subtree yields 70, 88, 105. A useful way to check your answer without re-walking the tree: the root of a balanced BST always lands in the **middle** of the in-order output, with equal counts either side - here 52 is fourth of seven, with three values before and three after. If your answer puts the root anywhere else, either the traversal went wrong or the tree is lopsided. Note that all three traversals visit the same seven nodes and cost the same $O(n)$; only the moment of visiting the node relative to its subtrees differs, and in-order is the one that happens to yield sorted output."
---

```dot
digraph t { node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.5]; edge [arrowsize=0.6];
  52 -> 16; 52 -> 88; 16 -> 7; 16 -> 29; 88 -> 70; 88 -> 105; }
```

Put the values in the order an **in-order** traversal visits them.
