---
id: m07-produces-bst-search-path
title: Trace a BST search
kind: fill_in_blank
points: 1
tags: [module-07, code-output]
blanks:
  a:
    answers: ["50 30 40"]
    match: exact
  b:
    answers: ["3"]
    match: exact
  c:
    answers: ["50 70 60"]
    match: exact
  d:
    answers: ["3"]
    match: exact
feedback:
  general: "At each node you compare and then discard an entire subtree, which is where the speed comes from. Searching for 40: 40 is less than 50 so go left to 30; 40 is greater than 30 so go right to 40; found - three nodes visited. Searching for 65: 65 is greater than 50 so go right to 70; 65 is less than 70 so go left to 60; 65 is greater than 60 so go right, and there is nothing there, so the search fails. Three nodes were compared against in each case, so a failed lookup costs exactly as much as a successful one at the same depth - worth knowing when you are reasoning about a workload full of misses. (Count comparisons against node values; running off the end into a NULL child is what ends the search, not another comparison.) In both cases each step throws away roughly half the remaining tree, which is what makes this $O(\\log n)$ on a balanced tree."
---

Using this tree:

```
        50
       /  \
     30    70
    /  \   /  \
  20   40 60   80
```

- The nodes visited when searching for **40**, in order: {{a}}
- How many comparisons was that? {{b}}
- The nodes visited when searching for **65**, in order: {{c}}
- How many comparisons before the search fails? {{d}}

> Give the node lists as numbers separated by single spaces.
