---
id: m06-result-of-buggy-add-front-v3
title: What does the buggy insert_after actually build? - variation 3
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-12-bug-v3-b.md
  - file: parts/m06-12-bug-v3-a.md
    correct: true
  - file: parts/m06-12-bug-v3-c.md
feedback:
  general: "Trace the two assignments in the order written. `prev->next = node;` runs **first**, so the node holding 10 now points at the new node - and in doing so it discards the only pointer to the node holding 30. Then `node->next = prev->next;` reads `prev->next` as it is *now*, which is the new node itself, so `node->next = node` - a self-loop. The result is the diagram where `head` reaches 10, then 20, and then 20 points back at itself forever, with the node holding 30 sitting on the heap unreachable and unfreeable. That is two bugs from one ordering mistake: an infinite loop on traversal **and** a leak. The diagram reading 10, 20, 30 in order is what the *correct* version produces, with the assignments swapped - read first (`node->next = prev->next;`), then overwrite (`prev->next = node;`). The diagram showing only 10 and 30 is what you would get if the new node were never linked in at all. The practical danger is that nothing crashes: a traversal from `head` does not segfault, it simply never terminates, so this shows up as a hang."
---

The list contains `10 -> 30`, and `insert_after` is called with `prev` pointing at the node holding **10** and a value of **20**:

```c
void insert_after(Node *prev, int value) {
    Node *node = malloc(sizeof(Node));
    node->data = value;
    prev->next = node;
    node->next = prev->next;
}
```

Which diagram shows what this actually builds?
