---
id: m06-state-list-after-ops-v2
title: Which diagram shows the linked list after these operations? - variation 2
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-10-ll-v2-a.md
  - file: parts/m06-10-ll-v2-b.md
    correct: true
  - file: parts/m06-10-ll-v2-c.md
feedback:
  general: "Follow each call in order. `add_front(5)` on an empty list gives `5`. `add_back(15)` appends: `5 -> 15`. `add_front(25)` puts 25 ahead of everything: `25 -> 5 -> 15`. Then `remove_front()` detaches the **head**, which is now 25, leaving `5 -> 15`. The three-node diagram is the state one step early - it forgets the removal. The `25 -> 5` diagram removes from the **back** instead of the front, which is the answer you get by tracking values rather than positions. The thing to hold on to is that `add_front` and `remove_front` both act on whatever is at the head *at that moment*, and each `add_front` pushes the previous head back a place - so the node you removed is not the one you added first, it is the one you added most recently. Note also that unlike the vector, nothing shifted and no data moved: `remove_front` reassigns `head` and frees one node, which is $O(1)$ however long the list is."
---

A singly linked list starts empty. This code runs:

```c
list_add_front(list, 5);
list_add_back(list, 15);
list_add_front(list, 25);
list_remove_front(list);
```

Which diagram shows the list's final state?
