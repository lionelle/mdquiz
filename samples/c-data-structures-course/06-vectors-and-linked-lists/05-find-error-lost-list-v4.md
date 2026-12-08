---
id: m06-find-error-lost-list-v4
title: Find the error - the append that loses the list - variation 4
kind: multiple_select
points: 1
tags: [module-06, debugging]
choices:
  - text: "Line 3"
  - text: "Line 4"
  - text: "Line 7"
    correct: true
  - text: "Line 8"
    correct: true
feedback:
  general: "The two assignments are in the wrong order, so both lines have to move. Line 7 moves `list->tail` to the new node **before** line 8 has used the old tail, so line 8 then evaluates `list->tail->next = node` - which is now `node->next = node`, a node pointing at itself. The old tail is never linked to anything, so the new node is not part of the list at all, and a traversal from `head` never reaches it while a traversal from `tail` loops forever. Swapping them fixes it: attach first (`list->tail->next = node;`), then advance (`list->tail = node;`). Same rule as every other pointer bug in this module: **use the old pointer before you overwrite it.** Lines 3 and 4 are correct and worth noticing - setting `node->next = NULL` matters, because a freshly `malloc`ed node contains garbage rather than zeros, and a list terminated by a garbage pointer will crash on traversal. One caveat this function is missing entirely: if the list is empty, `list->tail` is NULL and line 8 dereferences it, so a real `add_back` needs an empty-list case as well as the correct ordering."
---

This function should append a node to the back of a list that keeps a `tail` pointer.

```c
 1  void add_back(List *list, int value) {
 2      Node *node = malloc(sizeof(Node));
 3      node->data = value;
 4      node->next = NULL;
 5
 6      /* attach the new node and move the tail */
 7      list->tail = node;
 8      list->tail->next = node;
 9  }
```

Assume the list is not empty. Fix it by **reordering the two assignments**, keeping both. Select **every** line that must be changed.
