---
id: m06-result-of-buggy-add-front-v4
title: What does the buggy add_front actually build? - variation 4
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-12-bug-v4-c.md
  - file: parts/m06-12-bug-v4-b.md
  - file: parts/m06-12-bug-v4-a.md
    correct: true
feedback:
  general: "This version has no ordering mistake - it simply never links the new node to anything. `node->next = NULL;` is written where `node->next = head;` belongs, so the function allocates a node, fills it in, terminates it, and returns it as the new head. The caller dutifully assigns that to its `head`, and the entire previous list is dropped: the node holding 10 is still on the heap, still allocated, with nothing anywhere pointing at it. So the correct diagram is a one-node list holding 20 with `next` as NULL, and 10 stranded beside it - reserved, unreachable and unfreeable, which is the textbook definition of a leak. The self-loop diagram is a different bug, the one you get from `head = node; node->next = head;` in that order. The `20 -> 10` diagram is what the correct version produces. What makes this one hard to notice is that the result is a perfectly valid list: it traverses cleanly, it terminates, it does not crash, and it prints one plausible-looking element. Every element you added before this call is simply gone, and only a length check or `valgrind` would tell you."
---

The list already contains one node holding **10**. This buggy `add_front` is called with 20:

```c
Node *add_front(Node *head, int value) {
    Node *node = malloc(sizeof(Node));
    node->data = value;
    node->next = NULL;
    return node;
}
```

Which diagram shows what this actually builds?
