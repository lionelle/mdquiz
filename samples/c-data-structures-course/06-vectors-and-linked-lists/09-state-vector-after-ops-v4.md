---
id: m06-state-vector-after-ops-v4
title: Which diagram shows the vector after these operations? - variation 4
kind: multiple_choice
points: 1
tags: [module-06, diagram]
choices:
  - file: parts/m06-09-vec-v4-a.md
    correct: true
  - file: parts/m06-09-vec-v4-b.md
  - file: parts/m06-09-vec-v4-c.md
feedback:
  general: "Track the array through each call. Three pushes give `100 200 300` at indices 0, 1 and 2. `vector_remove_at(v, 2)` removes the **last** element, 300 - and this is the one case where nothing shifts, because there is nothing after it. The vector becomes `100 200`, and the final push appends 400 at index 2, giving `100 200 400`. That no-shift detail is worth noticing: removal from a vector is $O(n)$ *in general*, but removing from the **back** specifically is $O(1)$, which is exactly why a vector makes a good stack and a poor queue. The `200 300 400` diagram is what you get by removing index 0 rather than index 2 - a plausible slip if you read `remove_at(v, 2)` as 'remove the value 2' or lose track of zero-based indexing. The four-element diagram forgets the removal. With three elements, index 2 is the last valid index; `remove_at(v, 3)` would be out of bounds, and a vector implementation has to check for that rather than trust the caller."
---

A vector starts empty. This code runs:

```c
vector_push_back(v, 100);
vector_push_back(v, 200);
vector_push_back(v, 300);
vector_remove_at(v, 2);
vector_push_back(v, 400);
```

Which diagram shows the vector's final state?
