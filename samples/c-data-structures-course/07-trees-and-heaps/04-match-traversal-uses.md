---
id: m07-match-traversal-uses
title: Match each traversal to what it is good for
kind: matching
points: 1
tags: [module-07, theory]
pairs:
  - left: "In-order (left, node, right)"
    right: "Printing a BST's values in sorted order"
  - left: "Post-order (left, right, node)"
    right: "Freeing every node without dereferencing freed memory"
  - left: "Breadth-first (level by level)"
    right: "Visiting all nodes at depth 1 before any at depth 2"
distractors: ["Emitting a node before its children", "Finding the tallest subtree without recursion", "Guaranteeing the tree stays balanced"]
feedback:
  general: "Each order is defined by when the node is handled relative to its subtrees, and each has a job where that timing is exactly what is needed. In-order on a BST emits sorted values, straight from the invariant that everything left is smaller. Post-order handles both children before the node, which is the only safe order for freeing - release a node first and its `left` and `right` pointers become unusable, so you can no longer reach the children you were about to free. Breadth-first works level by level rather than diving, which is why it is the shape used for shortest paths later in the graphs module. The two unused options are not traversal orders at all: balancing is a property of insertion, not of visiting."
---

Match each traversal to the task it suits. Not every task is used.
