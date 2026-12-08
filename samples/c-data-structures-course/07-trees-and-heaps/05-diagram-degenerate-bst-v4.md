---
id: m07-diagram-degenerate-bst-v4
title: The tree that is really a list - variation 4
kind: multiple_select
points: 1
tags: [module-07, diagram]
choices:
  - text: "The tree can be fixed by sorting the values before inserting them."
  - text: "Searching for a value **smaller** than 5 fails after just one comparison."
    correct: true
  - text: "Searching for a value larger than 65 costs all five comparisons before failing."
    correct: true
  - text: "The root is the minimum of the whole tree, which is what forces every other node into its right subtree."
    correct: true
  - text: "This is still a valid BST, so `contains()` returns correct answers - just slowly."
    correct: true
feedback:
  general: "The two search costs show what a chain does to your worst case, and they are usefully asymmetric. Looking for something below 5 compares once at the root, tries to go left, finds NULL and fails immediately - so a miss on that side is $O(1)$. Looking for something above 65 walks the entire chain before running out, which is 5 comparisons and the full $O(n)$. The average is what suffers, not every individual case. The root being the minimum is a direct consequence of ascending insertion: the first value inserted becomes the root forever, and if it happens to be the smallest then every other value is larger and must live to its right - which is precisely why the tree has no left subtree at all. A root nearer the median is what gives a bushy tree. And the tree is genuinely **valid** - `contains()` returns correct answers, an in-order traversal is sorted, nothing is broken. Degenerate means slow, not wrong, and that is why this bug never shows up as a failing test, only as a performance collapse. The false statement is the trap: sorting the values first makes it **worse**, not better - sorted insertion order is exactly what produces this chain. Randomizing the order, or using a self-balancing tree, is what actually helps."
---

```dot
digraph deg {
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.5];
  edge [arrowsize=0.7];
  5 -> 17 [label=" right"];
  17 -> 33 [label=" right"];
  33 -> 48 [label=" right"];
  48 -> 65 [label=" right"];
}
```

Select **every** true statement about this binary search tree.
