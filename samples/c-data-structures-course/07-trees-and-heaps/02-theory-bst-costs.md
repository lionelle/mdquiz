---
id: m07-theory-bst-costs
title: Why a BST search is fast, and when it is not
kind: multiple_select
points: 1
tags: [module-07, theory]
choices:
  - text: "Search is $O(\\log n)$ **when the tree is balanced**, because each comparison discards half the remaining nodes."
    correct: true
  - text: "Inserting already-sorted values one at a time produces a single chain of $n$ nodes."
    correct: true
  - text: "In that degenerate case, search becomes $O(n)$ - no better than walking a linked list."
    correct: true
  - text: "A binary search tree guarantees $O(\\log n)$ search no matter how it was built."
feedback:
  general: "The $\\log n$ comes from the **height**, not from the structure being a tree. Each comparison at a node sends you down one side and throws the other away, so if the height is $\\log n$ you make $\\log n$ comparisons. Nothing in the plain BST rules enforces that height, though - insert 10, 20, 30, 40, 50 in order and every value goes to the right of the last one, producing a single chain of $n$ nodes - height $n-1$, counting edges as the module does - where a search degrades to $O(n)$. Sorted input is the worst possible input for a plain BST, which is a genuinely counter-intuitive result and exactly why no BST guarantees $O(\\log n)$ search however it was built. Self-balancing variants such as AVL and red-black trees exist to restore the guarantee by rearranging as they insert."
---

Select **every** true statement.
