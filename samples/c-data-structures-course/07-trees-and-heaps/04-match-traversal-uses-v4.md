---
id: m07-match-traversal-uses-v4
title: Match each traversal to where the root appears - variation 4
kind: matching
points: 1
tags: [module-07, theory]
pairs:
  - left: "Pre-order"
    right: "The root is first, then its **entire left subtree**, before anything on the right"
  - left: "Post-order"
    right: "The root is the **last** value emitted"
  - left: "In-order"
    right: "The root appears somewhere in the middle, after its whole left subtree"
  - left: "Breadth-first"
    right: "The root is first, then both its children, then their children"
distractors: ["The root is emitted twice, once on the way down and once on the way back", "The root is never emitted"]
feedback:
  general: "Where the root lands is the quickest way to identify a traversal from its output, and it follows directly from the definition of each. Pre-order is **node**, left, right - the node comes before both subtrees, so the root is first and is then followed by the whole of its left subtree before anything on the right is touched. Post-order is left, right, **node** - the node comes after both, so the root is last. In-order is left, **node**, right, so the root sits after everything in its left subtree and before everything in its right; on a BST that puts it in sorted position, though not necessarily in the physical middle of the list, since the two subtrees may hold different numbers of nodes. Breadth-first also starts at the root but then differs from pre-order immediately: it takes the entire next level before descending, rather than following one branch all the way down. That is the distinction worth being able to spot, because pre-order and breadth-first agree on the first two values of many trees and then diverge. The two unused options describe things no standard traversal does - each node is visited exactly once, and every node is emitted."
---

Match each traversal to where the **root** appears in its output. Not every description is used.
