---
id: m07-find-error-bst-insert
title: Find the error - the insert that loses every node but the first
kind: multiple_select
points: 1
tags: [module-07, debugging]
choices:
  - text: "Line 11 - the new node is assigned to a local variable, so nothing in the tree ever points at it"
    correct: true
  - text: "Line 4 - the loop body must record the node it is leaving, before it descends"
    correct: true
  - text: "Line 3 - the empty-tree case is handled incorrectly"
  - text: "Line 5 - the comparison sends smaller values the wrong way"
  - text: "Line 8 - larger values should not go right"
feedback:
  general: "The walk is correct and the destination is correct, but nothing is attached when it gets there. The loop runs until `cur` is NULL, which is exactly the empty slot the value belongs in - and then line 11 assigns the new node to `cur`, a **local variable** that goes out of scope immediately. The tree is never modified. Inserting 40, 20, 60, 10, 30 into an empty tree leaves a tree with **one** node in it, the 40 from the base case on line 3, and leaks the other four. The fix needs both marked lines: the loop must track the **parent** as it descends (`Node *parent = NULL;` updated before each step), and the final line must attach through that parent - `if (value < parent->data) parent->left = make_node(value); else parent->right = make_node(value);`. Line 3 is correct, and lines 5 and 8 send values the right way: smaller left, larger or equal right. This is the same lesson as the linked-list bug in Module 06 - walking to the right place is only half the job, you also have to be holding onto something that can still reach it."
---

This insert compiles and runs, but after inserting 40, 20, 60, 10, 30 the tree contains only one node.

```c
 1  void insert(Node **root, int value) {
 2      Node *cur = *root;
 3      if (cur == NULL) { *root = make_node(value); return; }
 4      while (cur != NULL) {
 5          if (value < cur->data) {
 6              cur = cur->left;
 7          } else {
 8              cur = cur->right;
 9          }
10      }
11      cur = make_node(value);
12  }
```

Fix it by tracking the **parent** as the loop descends. Select **every** statement describing something that must change.
