---
id: m07-diagram-bst-traversals-v4
title: Traverse a binary search tree - variation 4
kind: fill_in_blank
points: 1
tags: [module-07, diagram]
blanks:
  a:
    answers: ["2 4 6 8 10 12 14"]
    match: exact
  b:
    answers: ["8 4 2 6 12 10 14"]
    match: exact
  c:
    answers: ["2 6 4 10 14 12 8"]
    match: exact
feedback:
  general: "The three orders differ only in **when the node itself is visited** relative to its two subtrees. In-order is left, node, right, and on a binary search tree that always produces the values in sorted order - here the even numbers 2 through 14 in sequence, which falls straight out of the invariant that everything left of a node is smaller. Pre-order is node, left, right, so the root 8 comes out first, followed by its entire left subtree (4, 2, 6) and then its entire right (12, 10, 14). Post-order is left, right, node, so every node appears after both its children and the root comes out last. Two things worth noticing here. This tree is perfectly balanced with 7 nodes and height 2, so a search costs at most 3 comparisons - $\\log_2 8 = 3$. And the in-order result being an obvious arithmetic sequence is a good self-check: if your in-order answer is not sorted, either you traversed wrongly or the tree is not a valid BST."
---

```dot
digraph bst {
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.5];
  edge [arrowsize=0.7];
  8 -> 4; 8 -> 12;
  4 -> 2; 4 -> 6;
  12 -> 10; 12 -> 14;
}
```

Give each traversal of this tree, as seven numbers separated by single spaces.

- **In-order** (left, node, right): {{a}}
- **Pre-order** (node, left, right): {{b}}
- **Post-order** (left, right, node): {{c}}
