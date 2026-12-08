---
id: m07-find-error-bst-insert-v2
title: Find the error - the insert whose result is thrown away - variation 2
kind: multiple_select
points: 1
tags: [module-07, debugging]
choices:
  - text: "Line 2 - the empty-tree base case is wrong"
  - text: "Line 6 - the value returned by the recursive call is discarded instead of being stored"
    correct: true
  - text: "Line 5 - the comparison sends smaller values the wrong way"
  - text: "Line 8 - the value returned by the recursive call is discarded instead of being stored"
    correct: true
  - text: "Line 10 - returning `root` is wrong; it should return the newly created node"
feedback:
  general: "This version is written in the returning style, where `insert` hands back the root of the subtree it was given - and the whole style depends on the caller **storing** what comes back. Lines 6 and 8 call `insert` and throw the result away. When the recursion reaches a NULL child, line 3 dutifully creates a node and returns it, and nobody catches it: the new node is leaked and the tree is unchanged. Inserting 40, 20, 60, 10, 30 into an empty tree leaves a tree containing exactly **one** node, the 40, with the other four allocated and unreachable. The fix is to assign: `root->left = insert(root->left, value);` and `root->right = insert(root->right, value);`. That assignment is the entire mechanism by which the returning style attaches anything - the recursive call returns either the unchanged subtree or a brand-new node, and the parent stores it either way, which is why no separate parent pointer is needed. Line 2's base case is correct, line 5 sends smaller values left as it should, and line 10 correctly returns the **unchanged** root so the caller's assignment is a harmless no-op at every level except the one that created a node."
---

This insert compiles and runs, but after inserting 40, 20, 60, 10, 30 the tree contains only one node.

```c
 1  Node *insert(Node *root, int value) {
 2      if (root == NULL) {
 3          return make_node(value);
 4      }
 5      if (value < root->data) {
 6          insert(root->left, value);
 7      } else {
 8          insert(root->right, value);
 9      }
10      return root;
11  }
```

Select **every** statement describing something that must change.
