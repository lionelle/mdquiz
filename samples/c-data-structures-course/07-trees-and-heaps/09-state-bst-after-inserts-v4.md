---
id: m07-state-bst-after-inserts-v4
title: Which tree results from these insertions? - variation 4
kind: multiple_choice
points: 1
tags: [module-07, diagram]
choices:
  - file: parts/m07-09-bst-v4-a.md
  - file: parts/m07-09-bst-v4-b.md
    correct: true
  - file: parts/m07-09-bst-v4-c.md
feedback:
  general: "Each insertion walks down from the root and lands at the first empty spot. 70 arrives first and becomes the root. 90 is larger, so it goes right. 50 is smaller, so it goes left. 60 is smaller than 70 (left to 50) but **larger** than 50, so it becomes 50's **right** child. 80 is larger than 70 (right to 90) but smaller than 90, so it becomes 90's **left** child. Both of the last two values end up on the 'inside' of the tree, which is the detail this question turns on: the diagram showing 60 as 50's *left* child is wrong, because 60 is greater than 50 and the second comparison decides the side. The chain is what you would get from inserting in ascending order, 50 60 70 80 90 - a valid BST over the same values, and a reminder that the same set can produce very different shapes. Worth noticing that the correct tree here is perfectly balanced in *count* - two nodes on each side - but 60 and 80 are both only children, so its height is 2 rather than the 1 you would get from a full tree of five nodes."
---

An empty binary search tree receives these values, in this order:

```
70, 90, 50, 60, 80
```

Which diagram shows the resulting tree?
