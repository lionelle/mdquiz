---
id: m06-state-list-after-ops-v3
title: Which diagram shows the linked list after these operations? - variation 3
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-10-ll-v3-c.md
    correct: true
  - file: parts/m06-10-ll-v3-a.md
  - file: parts/m06-10-ll-v3-b.md
feedback:
  general: "Follow each call in order, and watch what the three `add_front` calls do to each other. `add_front(40)` gives `40`. `add_front(30)` puts 30 ahead of it: `30 -> 40`. `add_front(20)` puts 20 ahead of both: `20 -> 30 -> 40` - so the values come out in the **reverse** of the order you added them, which is the defining behavior of front-insertion and exactly why a stack built this way is LIFO. Then `remove_front()` takes off 20, leaving `30 -> 40`, and `add_back(50)` appends: `30 -> 40 -> 50`. The `20 -> 30 -> 50` diagram is what you get by removing from the back instead of the front - the length is right, so counting nodes will not distinguish it. The four-node diagram forgets the removal. Notice that `add_back` here is the expensive operation: without a tail pointer it has to walk from the head to find the last node, making it $O(n)$, while every `add_front` and `remove_front` was $O(1)$."
---

A singly linked list starts empty. This code runs:

```c
list_add_front(list, 40);
list_add_front(list, 30);
list_add_front(list, 20);
list_remove_front(list);
list_add_back(list, 50);
```

Which diagram shows the list's final state?
