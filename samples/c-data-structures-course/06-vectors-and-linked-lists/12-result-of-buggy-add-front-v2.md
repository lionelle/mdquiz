---
id: m06-result-of-buggy-add-front-v2
title: What does the buggy add_back actually build? - variation 2
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-12-bug-v2-a.md
    correct: true
  - file: parts/m06-12-bug-v2-b.md
  - file: parts/m06-12-bug-v2-c.md
feedback:
  general: "Trace the last two assignments in the order written. `list->tail = node;` runs **first**, so `tail` now refers to the new node - and the only pointer to the old last node is gone. Then `list->tail->next = node;` reads `tail` as it is *now*, which is the new node, so it sets `node->next = node` - a node pointing at itself. The result is the diagram where `head` still reaches only the node holding 10, whose `next` is still NULL, while `tail` points at a self-referencing node holding 20 that is not part of the list at all. The list looks unchanged from the front and broken from the back, which is the worst combination for finding the bug: a length check or a print-from-head both pass. The diagram where 10's `next` reaches 20 is what the *correct* version produces, with the assignments swapped - attach first (`list->tail->next = node;`), then advance (`list->tail = node;`). The diagram with 20 ahead of 10 is what an `add_front` would have built. Same rule as every pointer bug in this module: **use the old pointer before you overwrite it.**"
---

The list already contains one node holding **10**, with both `head` and `tail` pointing at it. This buggy `add_back` is called with 20:

```c
void add_back(List *list, int value) {
    Node *node = malloc(sizeof(Node));
    node->data = value;
    node->next = NULL;
    list->tail = node;
    list->tail->next = node;
}
```

Which diagram shows what this actually builds?
