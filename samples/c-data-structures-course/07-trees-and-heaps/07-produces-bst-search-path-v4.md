---
id: m07-produces-bst-search-path-v4
title: Trace a BST search - variation 4
kind: fill_in_blank
points: 1
tags: [module-07, code-output]
blanks:
  a:
    answers: ["100 60 40"]
    match: exact
  b:
    answers: ["3"]
    match: exact
  c:
    answers: ["100 140 120"]
    match: exact
  d:
    answers: ["3"]
    match: exact
feedback:
  general: "At each node you compare and then discard an entire subtree, which is where the speed comes from. Searching for 40: 40 is less than 100 so go left to 60; 40 is less than 60 so go left to 40; found - three nodes visited, and the path went left twice, straight down the edge of the tree. Searching for 130: 130 is greater than 100 so go right to 140; 130 is less than 140 so go left to 120; 130 is greater than 120 so go right, and there is nothing there, so the search fails after three comparisons. Two things to take away. A failed lookup costs the same as a successful one at that depth - what ends it is running out of tree, not extra work, so a workload full of misses is no cheaper than one full of hits. And notice how much was discarded: the very first comparison for 40 eliminated 140, 120 and 160 without ever looking at them, which is exactly the halving that makes this $O(\\log n)$. On this balanced 7-node tree no search ever exceeds 3 comparisons, matching $\\log_2 8 = 3$."
---

Using this tree:

```
        100
       /   \
     60     140
    /  \    /   \
  40   80 120   160
```

- The nodes visited when searching for **40**, in order: {{a}}
- How many comparisons was that? {{b}}
- The nodes visited when searching for **130**, in order: {{c}}
- How many comparisons before the search fails? {{d}}

> Give the node lists as numbers separated by single spaces.
