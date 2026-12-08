---
id: m06-state-vector-after-ops-v3
title: Which diagram shows the vector after these operations? - variation 3
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-09-vec-v3-b.md
  - file: parts/m06-09-vec-v3-c.md
  - file: parts/m06-09-vec-v3-a.md
    correct: true
feedback:
  general: "Track the array through each call, and note that the removal happens **in the middle** of the sequence rather than at the end - which is what makes this one worth tracing rather than guessing. Two pushes give `7 8`. `vector_remove_at(v, 0)` takes out the 7, and everything after it shifts down, so 8 moves from index 1 to index 0 and the vector is just `8`. Then the two remaining pushes append 9 and 10 at indices 1 and 2, giving `8 9 10`. The four-element diagram is what you get if you skip the removal. The `7 9 10` diagram is the one to look at carefully: it has the right length and the right two final values, and it is what you would produce by removing from the **back** instead of index 0 - the 8 would go and the 7 would stay. Getting this right means being clear that `remove_at(v, 0)` names a *position*, not a value, and that everything after that position renumbers."
---

A vector starts empty. This code runs:

```c
vector_push_back(v, 7);
vector_push_back(v, 8);
vector_remove_at(v, 0);
vector_push_back(v, 9);
vector_push_back(v, 10);
```

Which diagram shows the vector's final state?
