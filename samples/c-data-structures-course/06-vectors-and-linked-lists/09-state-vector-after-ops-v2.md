---
id: m06-state-vector-after-ops-v2
title: Which diagram shows the vector after these operations? - variation 2
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-09-vec-v2-a.md
  - file: parts/m06-09-vec-v2-b.md
    correct: true
  - file: parts/m06-09-vec-v2-c.md
feedback:
  general: "Track the array through each call. Four pushes give `5 15 25 35` at indices 0 to 3. `vector_remove_at(v, 1)` takes out the **15**, and because a vector is one contiguous block everything after it shifts down one slot - so 25 lands at index 1 and 35 at index 2, leaving `5 25 35`. That shifting is what makes removal from anywhere but the very end $O(n)$, and it is the whole reason the indices renumber. The four-element diagram forgets the removal entirely. The `5 15 25` diagram removes from the **back** instead of index 1 - and notice it has the same length as the correct answer, so counting elements is not enough to rule it out. You have to track *which value* left and what happened to the indices afterwards. A linked list would behave differently here in one specific way: removing a middle node moves no data at all, only relinking pointers - but finding index 1 would mean walking to it, so neither structure makes this operation free."
---

A vector starts empty. This code runs:

```c
vector_push_back(v, 5);
vector_push_back(v, 15);
vector_push_back(v, 25);
vector_push_back(v, 35);
vector_remove_at(v, 1);
```

Which diagram shows the vector's final state?
