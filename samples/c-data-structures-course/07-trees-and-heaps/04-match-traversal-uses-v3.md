---
id: m07-match-traversal-uses-v3
title: Match each traversal to what it is good for - variation 3
kind: matching
points: 1
tags: [module-07, theory]
pairs:
  - left: "Pre-order (node, left, right)"
    right: "Copying a tree, since a node is created before the children hung off it"
  - left: "In-order (left, node, right)"
    right: "Checking that a tree really is a valid BST, by confirming the output is sorted"
  - left: "Breadth-first (level by level)"
    right: "Finding the shallowest node matching some condition"
distractors: ["Rebalancing a tree after an insertion", "Computing a node's height without recursion", "Freeing every node without dereferencing freed memory"]
feedback:
  general: "Each order is defined by when the node is handled relative to its subtrees, and each has jobs where that timing is exactly what is needed. Pre-order emits a node before its children, which is what copying requires: you must create the parent before you can attach anything to it. In-order on a BST yields sorted values, so running one and checking the output is non-decreasing is the cheapest complete validity test - and it catches the deep violations that a parent-child check misses entirely. Breadth-first works level by level, so the first match it finds is the shallowest one; that same property is what makes BFS find shortest paths in Module 10, while a depth-first search would dive down one branch and might report a much deeper match first. The three unused options are worth rejecting for different reasons. Freeing needs **post**-order specifically, so it belongs to a traversal not listed here. Rebalancing is a property of insertion and deletion, not of visiting. And computing height is naturally recursive - the iterative alternative is a level-by-level count, which is breadth-first rather than a separate technique."
---

Match each traversal to the task it suits. Not every task is used.
