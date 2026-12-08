---
id: m07-find-error-bst-insert-v3
title: Find the error - the insert that always goes left - variation 3
kind: multiple_select
points: 1
tags: [module-07, debugging]
choices:
  - text: "Line 4 - the empty-tree case is handled incorrectly"
  - text: "Line 6 - `parent` should be updated after the step, not before it"
  - text: "Line 13 - the new node is always attached as a left child, whichever way the walk went"
    correct: true
  - text: "Line 7 - the comparison sends smaller values the wrong way"
  - text: "Line 5 - the loop should stop one node earlier"
feedback:
  general: "The walk is correct and `parent` really does end up holding the last node visited - but line 13 then attaches the new node on the **left** every time, regardless of which branch the walk actually took. That does two kinds of damage at once. Values that belong on the right are put on the left, so the BST property is broken and an in-order traversal is no longer sorted; and if `parent` already had a left child, the assignment **overwrites** it, silently leaking that entire subtree. Inserting 40, 20, 60, 10, 30 leaves a tree with only **four** nodes - the 20 is overwritten by the 60 - and an in-order traversal produces `30 10 60 40`, which is not sorted. The fix is to choose the side the same way the walk did: `if (value < parent->data) parent->left = make_node(value); else parent->right = make_node(value);`. Lines 4, 5, 6 and 7 are all correct - the empty case is handled, the loop runs until it falls off the tree, `parent` is saved before each step so it survives the loop, and smaller values go left as they should. This is worth remembering as a pair of symptoms: a tree that is both **too small** and **out of order** usually means something is being attached to a slot that was already occupied."
---

This insert compiles and runs, but after inserting 40, 20, 60, 10, 30 the tree contains only four nodes and an in-order traversal gives `30 10 60 40`.

```c
 1  void insert(Node **root, int value) {
 2      Node *parent = NULL;
 3      Node *cur = *root;
 4      if (cur == NULL) { *root = make_node(value); return; }
 5      while (cur != NULL) {
 6          parent = cur;
 7          if (value < cur->data) {
 8              cur = cur->left;
 9          } else {
10              cur = cur->right;
11          }
12      }
13      parent->left = make_node(value);
14  }
```

Select **every** statement describing something that must change.
