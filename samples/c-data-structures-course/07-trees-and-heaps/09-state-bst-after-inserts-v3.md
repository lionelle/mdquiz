---
id: m07-state-bst-after-inserts-v3
title: Which tree results from these insertions? - variation 3
kind: multiple_choice
points: 1
tags: [module-07, diagram]
choices:
  - file: parts/m07-09-bst-v3-a.md
  - file: parts/m07-09-bst-v3-b.md
    correct: true
  - file: parts/m07-09-bst-v3-c.md
feedback:
  general: "Each insertion walks down from the root and lands at the first empty spot. 25 arrives first and becomes the root. 40 is larger, so it goes right. 15 is smaller, so it goes left. 10 is smaller than 25 (left to 15) and smaller than 15, so it becomes 15's left child. **30** is the one that decides this question: it is larger than 25, so the walk goes **right** to 40, and 30 is smaller than 40, so it becomes 40's left child. The diagram that hangs 30 under 15 is the trap, and it is a natural mistake if you compare 30 against 40 first, or reason that 30 is 'closer to' 15. The walk always starts at the root, and the first comparison - 30 against 25 - commits you to the right subtree before 15 is ever considered. The chain is what you would get from inserting in ascending order, 10 15 25 30 40; it is a valid BST over the same five values, which is why the *shape* depends on insertion order rather than on the set of values alone."
---

An empty binary search tree receives these values, in this order:

```
25, 40, 15, 10, 30
```

Which diagram shows the resulting tree?
