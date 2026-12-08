---
id: m07-diagram-bst-traversals
title: Traverse a binary search tree
kind: fill_in_blank
points: 1
tags: [module-07, diagram]
blanks:
  a:
    answers: ["20 30 40 50 60 70 80"]
    match: exact
  b:
    answers: ["50 30 20 40 70 60 80"]
    match: exact
  c:
    answers: ["20 40 30 60 80 70 50"]
    match: exact
feedback:
  general: "The three orders differ only in **when the node itself is visited** relative to its two subtrees. In-order is left, node, right - and on a binary search tree that always produces the values in sorted order, which is the single most useful property of a BST and the reason it is the traversal you reach for to print or flatten one. Pre-order is node, left, right, so the root comes out first; that is the order you would use to copy a tree, because each node is emitted before the children that hang off it. Post-order is left, right, node, so every node appears after both its children - which is exactly what you need when freeing a tree, since you must not release a node while you still have to follow its pointers."
---

```dot
digraph bst {
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.5];
  edge [arrowsize=0.7];
  50 -> 30; 50 -> 70;
  30 -> 20; 30 -> 40;
  70 -> 60; 70 -> 80;
}
```

Give each traversal of this tree, as seven numbers separated by single spaces.

- **In-order** (left, node, right): {{a}}
- **Pre-order** (node, left, right): {{b}}
- **Post-order** (left, right, node): {{c}}
