---
id: m07-match-traversal-uses-v2
title: Match each traversal to its output on this tree - variation 2
kind: matching
points: 1
tags: [module-07, theory]
pairs:
  - left: "In-order (left, node, right)"
    right: "20 30 40 50 60"
  - left: "Pre-order (node, left, right)"
    right: "50 30 20 40 60"
  - left: "Post-order (left, right, node)"
    right: "20 40 30 60 50"
distractors: ["50 60 30 40 20", "60 50 40 30 20"]
feedback:
  general: "The tree is 50 at the root, with 30 (children 20 and 40) on the left and 60 on the right. Each order differs only in **when the node itself is emitted** relative to its subtrees, and the fastest way to tell the three apart is to look at where the root goes. In-order is left, node, right, so 50 comes out in the **middle** - and the whole sequence is sorted, which is the defining property of an in-order walk over a BST. Pre-order is node, left, right, so 50 comes **first**; that is the order for copying a tree, since each node is emitted before the children hanging off it. Post-order is left, right, node, so 50 comes **last** and every node follows both its children - the only safe order for freeing, since releasing a node destroys the pointers you still need to reach its children. The two unused options are not traversals of this tree at all: one is a plausible-looking scramble, and the other is simply the sorted order reversed, which no standard traversal produces (that would be a *reverse* in-order, right-node-left)."
---

```dot
digraph t { node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.45]; edge [arrowsize=0.6];
  50 -> 30; 50 -> 60; 30 -> 20; 30 -> 40; }
```

Match each traversal to the sequence it produces on this tree. Not every sequence is used.
