---
id: m07-find-error-bst-insert-v4
title: Find the error - the insert that crashes on the second value - variation 4
kind: multiple_select
points: 1
tags: [module-07, debugging]
choices:
  - text: "Line 12 - it must be rewritten to use `cur` instead of `parent`"
  - text: "Line 5 - the loop body must record `parent = cur;` before it descends"
    correct: true
  - text: "Line 4 - the empty-tree case is handled incorrectly"
  - text: "Line 6 - the comparison sends smaller values the wrong way"
  - text: "Line 3 - `cur` should start at the root's left child"
feedback:
  general: "`parent` is declared and set to NULL on line 2 and then **never assigned again**. The loop walks correctly all the way down to the empty slot, but it does not remember where it came from, so when line 12 evaluates `parent->data` it dereferences a null pointer and the program segfaults. Note *when* it crashes: the very first insertion returns early at line 4, so the empty-tree case works fine and the failure appears on the **second** value - which is a useful diagnostic habit, since 'works once, crashes on the second call' points straight at state that should have been updated during a loop. Only **one** line needs changing, and it is not the line that crashes: the loop must record `parent = cur;` as its first statement. Line 12 is then correct exactly as written - it is the *victim* of the bug rather than its cause, and rewriting it to use `cur` would not help, since `cur` is NULL by the time the loop exits. That distinction is worth making every time you read a stack trace: where a program dies and where it went wrong are frequently different lines. It is worth seeing why a parent pointer is needed at all: the loop ends when `cur` is NULL, and a NULL pointer tells you *where* the value belongs but gives you nothing to attach it to. You have to be holding the node above. Lines 3, 4 and 6 are correct - `cur` starts at the root, the empty case is handled, and smaller values go left."
---

This insert compiles, inserts the first value correctly, and then crashes with a segmentation fault when the second value is inserted.

```c
 1  void insert(Node **root, int value) {
 2      Node *parent = NULL;
 3      Node *cur = *root;
 4      if (cur == NULL) { *root = make_node(value); return; }
 5      while (cur != NULL) {
 6          if (value < cur->data) {
 7              cur = cur->left;
 8          } else {
 9              cur = cur->right;
10          }
11      }
12      if (value < parent->data) parent->left = make_node(value);
13      else parent->right = make_node(value);
14  }
```

Select **every** statement describing something that must change.
