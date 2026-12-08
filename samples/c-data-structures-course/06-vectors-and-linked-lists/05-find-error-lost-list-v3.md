---
id: m06-find-error-lost-list-v3
title: Find the error - the splice that loses the tail - variation 3
kind: multiple_select
points: 1
tags: [module-06, debugging]
choices:
  - text: "Line 2"
  - text: "Line 3"
  - text: "Line 6"
    correct: true
  - text: "Line 7"
    correct: true
feedback:
  general: "The two assignments are in the wrong order, so both lines have to move. Line 6 overwrites `prev->next` before line 7 has read the old value, so line 7 then sets `node->next` to `prev->next` - which now holds the address of `node` itself. The new node points at itself, and everything that used to follow `prev` is unreachable and leaked. Swapping them fixes it: read first (`node->next = prev->next;`), then overwrite (`prev->next = node;`). This is the single most common linked-list bug and the rule that prevents it is worth memorising: **wire the new node up before you disturb any existing pointer.** It is the same mistake as the broken `add_front`, just one node further along the list. Line 2 correctly allocates and line 3 correctly stores the value; neither depends on the ordering. Note that the damage here is silent - the list still has a valid `head`, a forward traversal from `prev` simply loops forever on the self-referencing node, so the symptom is usually a hang rather than a crash."
---

This function should splice a new node in immediately after `prev`.

```c
 1  void insert_after(Node *prev, int value) {
 2      Node *node = malloc(sizeof(Node));
 3      node->data = value;
 4
 5      /* splice node in between prev and whatever followed it */
 6      prev->next = node;
 7      node->next = prev->next;
 8  }
```

Fix it by **reordering the two assignments**, keeping both. Select **every** line that must be changed.
