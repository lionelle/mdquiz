---
id: m07-produces-bst-search-path-v3
title: Trace a BST search - variation 3
kind: fill_in_blank
points: 1
tags: [module-07, code-output]
blanks:
  a:
    answers: ["25 35 30"]
    match: exact
  b:
    answers: ["3"]
    match: exact
  c:
    answers: ["25 15 10"]
    match: exact
  d:
    answers: ["3"]
    match: exact
feedback:
  general: "At each node you compare and then discard an entire subtree. Searching for 30: 30 is greater than 25 so go **right** to 35; 30 is less than 35 so go left to 30; found - three nodes. Searching for 12: 12 is less than 25 so go left to 15; 12 is less than 15 so go left to 10; 12 is greater than 10 so go right, and there is nothing there, so the search fails after three comparisons. Notice that the two searches go in opposite directions from the root, and that the successful one turned right and then left - the path is not monotonic, and reading a search path is a matter of comparing at each node rather than heading generally 'up' or 'down' the number line. A failed lookup costs the same as a successful one at that depth, since what ends it is running out of tree rather than any extra work. (Count comparisons against node values; falling off into a NULL child is not another comparison.) Each step discards roughly half the remaining nodes, which is what makes this $O(\\log n)$ on a balanced tree."
---

Using this tree:

```
        25
       /  \
     15    35
    /  \   /  \
  10   20 30   45
```

- The nodes visited when searching for **30**, in order: {{a}}
- How many comparisons was that? {{b}}
- The nodes visited when searching for **12**, in order: {{c}}
- How many comparisons before the search fails? {{d}}

> Give the node lists as numbers separated by single spaces.
