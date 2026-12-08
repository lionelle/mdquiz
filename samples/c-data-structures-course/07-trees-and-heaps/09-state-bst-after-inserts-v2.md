---
id: m07-state-bst-after-inserts-v2
title: Which tree results from these insertions? - variation 2
kind: multiple_choice
points: 1
tags: [module-07, diagram]
choices:
  - file: parts/m07-09-bst-v2-a.md
    correct: true
  - file: parts/m07-09-bst-v2-b.md
  - file: parts/m07-09-bst-v2-c.md
feedback:
  general: "Each insertion walks down from the root, going left when the new value is smaller and right when it is larger, and lands wherever it first finds an empty spot. 50 arrives first and becomes the root. 30 is smaller, so it goes left. 70 is larger, so it goes right. 60 is larger than 50 (right to 70) but smaller than 70, so it becomes 70's **left** child. 80 is larger than 50 (right to 70) and larger than 70, so it becomes 70's right child. The diagram that hangs 60 and 80 under **30** breaks the BST property outright - every value in 30's subtree must be smaller than 50, and neither is. The chain is what you would get from inserting in ascending order, 30 50 60 70 80; it is a perfectly valid BST holding the same five values, which is exactly why the *shape* depends on insertion order and not just on the set of values. Note that the correct tree here is lopsided - the left subtree has one node and the right has three - because 30 arrived with nothing to follow it. A plain BST does nothing to even that out."
---

An empty binary search tree receives these values, in this order:

```
50, 30, 70, 60, 80
```

Which diagram shows the resulting tree?
