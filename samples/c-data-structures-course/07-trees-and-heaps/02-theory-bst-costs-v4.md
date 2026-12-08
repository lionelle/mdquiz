---
id: m07-theory-bst-costs-v4
title: Why a BST search is fast, and when it is not - variation 4
kind: multiple_select
points: 1
tags: [module-07, theory]
choices:
  - text: "A degenerate BST uses more memory per element than a linked list while performing no better."
    correct: true
  - text: "Doubling the number of nodes in a balanced BST adds one level, so one extra comparison."
    correct: true
  - text: "A balanced tree of height 3 holds at most 15 nodes."
    correct: true
  - text: "The BST property only constrains a node against its immediate children."
feedback:
  general: "The counting is worth being able to do. A tree of height $h$ (counting edges) has at most $2^{h+1} - 1$ nodes, so height 3 tops out at 15 - which is the same statement as saying $n$ nodes need height at least $\\log_2(n+1) - 1$. Turn it around and you get the doubling rule: each extra level roughly doubles the capacity, so doubling $n$ costs exactly one more comparison. That is what makes $O(\\log n)$ feel almost free - going from a thousand nodes to a million adds about ten comparisons, not a thousand times the work. The degenerate case is the honest warning: a chain has the same $O(n)$ search as a linked list but each node also carries a second child pointer that is always NULL, so you pay extra memory for nothing. The false statement is the one this module keeps coming back to: the BST property constrains **whole subtrees**, not just immediate children. Every value in a node's left subtree must be smaller, however deep it sits - which is exactly why a tree can pass a parent-child check at every edge and still be invalid, and why validating one properly means carrying a (min, max) range down the recursion."
---

Select **every** true statement.
