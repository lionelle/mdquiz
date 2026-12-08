---
id: m06-state-list-after-ops-v4
title: Which diagram shows the linked list after these operations? - variation 4
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-10-ll-v4-b.md
  - file: parts/m06-10-ll-v4-c.md
  - file: parts/m06-10-ll-v4-a.md
    correct: true
feedback:
  general: "Follow each call in order, and take the **two** removals separately. `add_back(60)` on an empty list gives `60`. `add_front(70)` puts 70 ahead of it: `70 -> 60`. `add_back(80)` appends: `70 -> 60 -> 80`. The first `remove_front()` takes off 70, leaving `60 -> 80`. The second `remove_front()` takes off 60, leaving a single node: `80`. The `60 -> 80` diagram is the state after only one removal, which is the easiest slip to make when two identical calls appear in a row - it is worth ticking them off individually rather than reading them as one operation. The single node holding 70 is what you would get by removing from the back twice instead of the front. A detail worth carrying forward: after the second removal this list has one node, and one more `remove_front` would leave it empty - at which point `head` must be set to NULL and, if the list keeps one, `tail` must be updated too. Forgetting the `tail` in the empty case leaves it dangling at a freed node, which is a common source of crashes on the *next* `add_back`."
---

A singly linked list starts empty. This code runs:

```c
list_add_back(list, 60);
list_add_front(list, 70);
list_add_back(list, 80);
list_remove_front(list);
list_remove_front(list);
```

Which diagram shows the list's final state?
