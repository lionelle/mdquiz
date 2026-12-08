---
id: m07-diagram-degenerate-bst-v3
title: The tree that is really a list - variation 3
kind: multiple_select
points: 1
tags: [module-07, diagram]
choices:
  - text: "Rebuilding the same five values as a balanced tree would cut the worst-case search to 3 comparisons."
    correct: true
  - text: "The same five values inserted in a different order could produce a tree of height 2."
    correct: true
  - text: "This shape wastes memory: every node carries a `left` pointer that is currently NULL."
    correct: true
  - text: "Because the tree is a chain, an in-order traversal will produce the values out of order."
  - text: "A heap could not be shaped like this, because a heap must be a complete tree."
    correct: true
feedback:
  general: "Four of these are true and together they make the case for balancing. Five values fit in a balanced tree of height 2 - root, two children, and up to four grandchildren - so the worst-case search drops from 5 comparisons to 3, and that gap widens dramatically with size: a thousand values need up to 1000 comparisons in a chain against about 10 balanced. The *shape* is decided entirely by insertion order, not by the values, so inserting 30, 20, 40, 10, 50 instead would give exactly the balanced tree. The wasted pointer is a real if minor cost: each node has both `left` and `right`, and in a right-leaning chain every `left` is NULL forever. The heap comparison is a useful contrast - a heap is required to be **complete**, filled level by level with no gaps, so a degenerate chain is not a legal heap at all, which is precisely why a heap can guarantee $O(\\log n)$ where a plain BST cannot. The false statement is the trap this question shares with its siblings: the BST property still holds at every node here, so an in-order traversal **does** produce sorted values. A degenerate tree is slow, not wrong."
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
