---
id: m07-produces-bst-search-path-v2
title: Trace a BST search - variation 2
kind: fill_in_blank
points: 1
tags: [module-07, code-output]
blanks:
  a:
    answers: ["60 40 50"]
    match: exact
  b:
    answers: ["3"]
    match: exact
  c:
    answers: ["60 80 70"]
    match: exact
  d:
    answers: ["3"]
    match: exact
feedback:
  general: "At each node you compare and then discard an entire subtree, which is where the speed comes from. Searching for 50: 50 is less than 60 so go left to 40; 50 is greater than 40 so go right to 50; found - three nodes visited. Searching for 75: 75 is greater than 60 so go right to 80; 75 is less than 80 so go left to 70; 75 is greater than 70 so go right, and there is nothing there, so the search fails. Three nodes were compared against in each case, so a failed lookup costs exactly as much as a successful one at the same depth - worth knowing when you are reasoning about a workload full of misses. (Count comparisons against node values; running off the end into a NULL child is what ends the search, not another comparison.) In both cases each step throws away roughly half the remaining tree, which is what makes this $O(\\log n)$ on a balanced tree - here 7 nodes and never more than 3 comparisons, matching $\\log_2 8 = 3$."
---

Using this tree:

```
        60
       /  \
     40    80
    /  \   /  \
  30   50 70   90
```

- The nodes visited when searching for **50**, in order: {{a}}
- How many comparisons was that? {{b}}
- The nodes visited when searching for **75**, in order: {{c}}
- How many comparisons before the search fails? {{d}}

> Give the node lists as numbers separated by single spaces.
