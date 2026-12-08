---
id: m07-state-bst-after-inserts
title: Which tree results from these insertions?
kind: multiple_choice
points: 1
tags: [module-07, diagram]
choices:
  - file: parts/m07-09-bst-a.md
    correct: true
  - file: parts/m07-09-bst-b.md
  - file: parts/m07-09-bst-c.md
feedback:
  general: "Each insertion walks down from the root, going left when the new value is smaller and right when it is larger, and lands wherever it first finds an empty spot. 40 arrives first and becomes the root. 20 is smaller, so it goes left. 60 is larger, so it goes right. 10 is smaller than 40 (left to 20) and smaller than 20, so it becomes 20's left child. 30 is smaller than 40 (left to 20) but larger than 20, so it becomes 20's right child. The diagram that hangs 10 and 30 under **60** breaks the BST property outright - every value in 60's subtree must exceed 40, and neither does. The chain is what you would get from inserting in ascending order, 10 20 30 40 60; it is a valid BST holding the same five values, which is exactly why the *shape* depends on insertion order and not just on the set of values."
---

An empty binary search tree receives these values, in this order:

```
40, 20, 60, 10, 30
```

Which diagram shows the resulting tree?
