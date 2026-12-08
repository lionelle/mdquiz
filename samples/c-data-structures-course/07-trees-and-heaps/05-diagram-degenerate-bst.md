---
id: m07-diagram-degenerate-bst
title: The tree that is really a list
kind: multiple_select
points: 1
tags: [module-07, diagram]
choices:
  - text: "This tree was built by inserting the values in ascending order."
    correct: true
  - text: "Searching for 50 in this tree takes 5 comparisons, not $\\log_2 5$."
    correct: true
  - text: "Every node has at most one child, so the work to reach the deepest node grows as $O(n)$."
    correct: true
  - text: "An in-order traversal still produces the values in sorted order."
    correct: true
  - text: "This tree violates the binary search tree property."
feedback:
  general: "Every value here is larger than the one before, so each insertion went right and the tree became a chain. That is what ascending input does to a plain BST, and it is the worst case rather than the best. Nothing is *broken*, which is the subtle part: the BST property still holds at every node, and an in-order traversal still yields sorted values - so the tree is perfectly valid and simply useless for fast lookup. Searching for 50 walks all five nodes, because there is never a subtree to discard. Height is what governs cost, and here the tree is a chain: 5 nodes and 4 edges, so height $n-1$ rather than the $\\log_2 n$ a balanced tree would give. Search, insert and delete are therefore all $O(n)$ - the same as a linked list, with the extra memory of a tree and none of the benefit. Self-balancing trees such as AVL and red-black exist precisely to prevent this shape."
---

```dot
digraph deg {
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.5];
  edge [arrowsize=0.7];
  10 -> 20 [label=" right"];
  20 -> 30 [label=" right"];
  30 -> 40 [label=" right"];
  40 -> 50 [label=" right"];
}
```

Select **every** true statement about this binary search tree.
