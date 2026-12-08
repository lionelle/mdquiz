---
id: m07-diagram-bst-traversals-v2
title: Traverse a binary search tree - variation 2
kind: fill_in_blank
points: 1
tags: [module-07, diagram]
blanks:
  a:
    answers: ["15 25 35 45 55 65 75"]
    match: exact
  b:
    answers: ["45 25 15 35 65 55 75"]
    match: exact
  c:
    answers: ["15 35 25 55 75 65 45"]
    match: exact
feedback:
  general: "The three orders differ only in **when the node itself is visited** relative to its two subtrees. In-order is left, node, right - and on a binary search tree that always produces the values in sorted order, which is the single most useful property of a BST and the reason it is the traversal you reach for to print or flatten one. Pre-order is node, left, right, so the root comes out first: 45, then the whole left subtree (25, 15, 35), then the whole right (65, 55, 75). That is the order you would use to copy a tree, because each node is emitted before the children that hang off it. Post-order is left, right, node, so every node appears after both its children and the root comes out **last** - which is exactly what you need when freeing a tree, since you must not release a node while you still have to follow its pointers. A quick check on any of these: the root appears first in pre-order, last in post-order, and in the middle in in-order."
---

```dot
digraph bst {
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.5];
  edge [arrowsize=0.7];
  45 -> 25; 45 -> 65;
  25 -> 15; 25 -> 35;
  65 -> 55; 65 -> 75;
}
```

Give each traversal of this tree, as seven numbers separated by single spaces.

- **In-order** (left, node, right): {{a}}
- **Pre-order** (node, left, right): {{b}}
- **Post-order** (left, right, node): {{c}}
