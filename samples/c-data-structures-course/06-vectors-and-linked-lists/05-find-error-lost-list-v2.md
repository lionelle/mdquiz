---
id: m06-find-error-lost-list-v2
title: Find the error - the free that reads freed memory - variation 2
kind: multiple_select
points: 1
tags: [module-06, debugging]
choices:
  - text: "Line 2"
  - text: "Line 5"
    correct: true
  - text: "Line 6"
    correct: true
  - text: "Line 4"
feedback:
  general: "The two statements inside the loop are in the wrong order, so both lines have to move. Line 5 hands the node back to the allocator, and line 6 then reads `cur->next` **out of memory the program no longer owns** - a use-after-free. It usually appears to work, because the bytes are often still sitting there untouched, which is exactly what makes this bug so hard to find: the loop walks the list correctly for a while and then, once the allocator reuses a block, follows a garbage pointer and crashes somewhere unrelated. The fix is to save the next pointer *before* freeing: `Node *next = cur->next; free(cur); cur = next;` - which needs a temporary, because after the `free` there is nowhere left to read it from. This is the same discipline as the insertion bug seen from the other side: **read everything you need out of a node before you destroy it.** Line 2 correctly starts the walk at the head, and line 4's condition correctly stops at the end of the list. Compiling with `-fsanitize=address` reports this immediately as a heap-use-after-free, which is a good reason to build your list code that way."
---

This function should free every node in a list.

```c
 1  void list_free(Node *head) {
 2      Node *cur = head;
 3
 4      while (cur != NULL) {
 5          free(cur);
 6          cur = cur->next;
 7      }
 8  }
```

Fix it by saving the next pointer **before** the node is freed. Select **every** line that must be changed.
