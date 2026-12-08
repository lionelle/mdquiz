---
id: m06-find-error-lost-list
title: Find the error - the list that loses its tail
kind: multiple_select
points: 1
tags: [module-06, debugging]
choices:
  - text: "Line 4"
    correct: true
  - text: "Line 5"
    correct: true
  - text: "Line 3"
  - text: "Line 6"
feedback:
  general: "The two assignments are in the wrong order, so both lines have to move. Line 4 overwrites `head` before line 5 has read the old value, so `node->next` is set to the *new* node itself - a node pointing at itself, with the entire rest of the list now unreachable and leaked. Swapping them fixes it: attach first (`node->next = head;`), then move the head (`head = node;`). This is the same discipline as the insertion diagram - **wire the new node up before you disturb any existing pointer** - and it is the single most common linked-list bug. Line 3 correctly allocates, and line 6 correctly returns the new head so the caller can update its own pointer, which is necessary because C passes by value and reassigning the parameter alone would change nothing."
---

This function should add a node to the front of a list and return the new head.

```c
 1  Node *add_front(Node *head, int value) {
 2      Node *node = malloc(sizeof(Node));
 3      node->data = value;
 4      head = node;
 5      node->next = head;
 6      return head;
 7  }
```

Fix it by **reordering the two assignments**, keeping both. Select **every** line that must be changed.
