---
id: m06-result-of-buggy-add-front
title: What does the buggy add_front actually build?
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-12-bug-a.md
    correct: true
  - file: parts/m06-12-bug-b.md
  - file: parts/m06-12-bug-c.md
feedback:
  general: "Trace the two assignments in the order written. `head = node;` runs **first**, so `head` now refers to the new node - and the only pointer to the old list is gone. Then `node->next = head;` reads the value `head` holds *now*, which is the new node itself, so the node's `next` points at itself. The result is a one-node list that loops, and the node holding 10 has been leaked: nothing refers to it and nothing can free it. The `20 -> 10` diagram is what the *correct* version produces, with the assignments swapped. The single node holding 10 is what you would get if the new node were never linked at all. The practical danger is that the list still looks plausible from `head` - a traversal does not crash, it simply never terminates, which is why this bug often shows up as a hang rather than a segfault."
---

This is a buggy `add_front`. The list already contains one node holding **10**, and `add_front(head, 20)` is called.

```c
Node *add_front(Node *head, int value) {
    Node *node = malloc(sizeof(Node));
    node->data = value;
    head = node;
    node->next = head;
    return head;
}
```

Which diagram shows what this actually builds?
