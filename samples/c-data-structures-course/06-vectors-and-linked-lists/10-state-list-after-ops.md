---
id: m06-state-list-after-ops
title: Which diagram shows the linked list after these operations?
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-10-ll-a.md
    correct: true
  - file: parts/m06-10-ll-b.md
  - file: parts/m06-10-ll-c.md
feedback:
  general: "Follow each call in order. `add_front(10)` on an empty list gives `10`. `add_front(20)` puts 20 ahead of it: `20 -> 10`. `add_back(30)` appends: `20 -> 10 -> 30`. Then `remove_front()` detaches the **head**, which is 20, leaving `10 -> 30`. The two wrong diagrams are the trap. The three-node diagram is the state one step early - it forgets the removal. The `20 -> 30` diagram removes 10 rather than the head, which is the mistake you make if you think of `add_front` as having put 10 'at the front' and left it there; each new `add_front` pushes the previous head back one place. Note that unlike the vector, nothing shifted and no data moved - only `head` was reassigned, which is why this removal is $O(1)$."
---

A singly linked list starts empty. This code runs:

```c
list_add_front(list, 10);
list_add_front(list, 20);
list_add_back(list, 30);
list_remove_front(list);
```

Which diagram shows the list's final state?
