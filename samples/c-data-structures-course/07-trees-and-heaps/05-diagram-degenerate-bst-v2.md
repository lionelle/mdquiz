---
id: m07-diagram-degenerate-bst-v2
title: The tree that is really a list - variation 2
kind: multiple_select
points: 1
tags: [module-07, diagram]
choices:
  - text: "This tree violates the binary search tree property."
  - text: "This tree was built by inserting the values in **descending** order."
    correct: true
  - text: "Searching for 10 takes 5 comparisons, the same as scanning a 5-element list."
    correct: true
  - text: "An in-order traversal still produces 10 20 30 40 50, in sorted order."
    correct: true
  - text: "Every node has at most one child, so the height is $n-1$ rather than $\\log_2 n$."
    correct: true
feedback:
  general: "Every value here is smaller than the one before, so each insertion went **left** and the tree became a chain leaning the other way from the ascending case. Descending input is exactly as bad as ascending input for a plain BST, which is worth knowing because 'sorted data' usually means either one. Nothing is *broken*, and that is the subtle part: the BST property still holds at every node, so the tree is perfectly valid and an in-order traversal still yields 10 20 30 40 50 in order - it is simply useless for fast lookup. Searching for 10 walks all five nodes, because there is never a subtree to discard, and 10 is at the very bottom. Height is what governs cost, and here the tree is a chain of 5 nodes with 4 edges, so search, insert and delete are all $O(n)$ - the same as a linked list, with the extra memory of a tree and none of the benefit. Self-balancing trees such as AVL and red-black exist precisely to prevent this shape, by rotating the structure back into balance as values are inserted."
---

```dot
digraph deg {
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.5];
  edge [arrowsize=0.7];
  50 -> 40 [label=" left"];
  40 -> 30 [label=" left"];
  30 -> 20 [label=" left"];
  20 -> 10 [label=" left"];
}
```

Select **every** true statement about this binary search tree.
