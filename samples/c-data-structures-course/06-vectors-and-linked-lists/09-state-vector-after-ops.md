---
id: m06-state-vector-after-ops
title: Which diagram shows the vector after these operations?
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-09-vec-a.md
    correct: true
  - file: parts/m06-09-vec-b.md
  - file: parts/m06-09-vec-c.md
feedback:
  general: "Track the array through each call. Three pushes give `10 20 30` at indices 0, 1, 2. `vector_remove_at(v, 0)` takes out the **10**, and because a vector is one contiguous block everything after it shifts down one slot - so 20 lands at index 0 and 30 at index 1. That shifting is what makes removal from the front $O(n)$, and it is the whole reason the indices renumber. The final push appends 40 at index 2, giving `20 30 40`. The four-element diagram forgets the removal entirely. The `10 20 40` diagram removes from the **back** instead of index 0 - and notice it has the right length, so counting elements is not enough to rule it out; you have to track which value left and what happened to the indices afterwards."
---

A vector starts empty. This code runs:

```c
vector_push_back(v, 10);
vector_push_back(v, 20);
vector_push_back(v, 30);
vector_remove_at(v, 0);
vector_push_back(v, 40);
```

Which diagram shows the vector's final state?
