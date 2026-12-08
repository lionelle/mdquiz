---
id: m07-diagram-bst-traversals-v3
title: Traverse a binary search tree - variation 3
kind: fill_in_blank
points: 1
tags: [module-07, diagram]
blanks:
  a:
    answers: ["25 50 75 100 125 150 175"]
    match: exact
  b:
    answers: ["100 50 25 75 150 125 175"]
    match: exact
  c:
    answers: ["25 75 50 125 175 150 100"]
    match: exact
feedback:
  general: "The three orders differ only in **when the node itself is visited** relative to its two subtrees. In-order is left, node, right, and on a binary search tree that always produces sorted output - which is why it is the traversal for printing or flattening a tree, and the cheapest way to check that a tree really is a valid BST. Pre-order is node, left, right: the root 100 comes out first, then all of its left subtree (50, 25, 75), then all of its right (150, 125, 175). Post-order is left, right, node, so the root comes out **last** and every node follows both its children - the only safe order for freeing a tree, since releasing a node first would destroy the `left` and `right` pointers you still need. Note that all three visit exactly the same seven nodes and do the same amount of work, $O(n)$; only the moment of visiting differs. A useful check: the root is first in pre-order, last in post-order, and in the middle in in-order."
---

```dot
digraph bst {
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.5];
  edge [arrowsize=0.7];
  100 -> 50; 100 -> 150;
  50 -> 25; 50 -> 75;
  150 -> 125; 150 -> 175;
}
```

Give each traversal of this tree, as seven numbers separated by single spaces.

- **In-order** (left, node, right): {{a}}
- **Pre-order** (node, left, right): {{b}}
- **Post-order** (left, right, node): {{c}}
