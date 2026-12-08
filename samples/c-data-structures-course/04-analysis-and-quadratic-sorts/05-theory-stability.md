---
id: m04-theory-stability
title: Stability and in-place sorting
kind: multiple_select
points: 1
tags: [module-04, theory]
choices:
  - text: "A **stable** sort leaves equal values in their original relative order."
    correct: true
  - text: "Insertion sort is stable."
    correct: true
  - text: "Bubble sort is stable."
    correct: true
  - text: "Selection sort is **not** stable."
    correct: true
  - text: "A sort that is in-place must also be stable."
feedback:
  general: "Stability is about ties. If two records compare equal, a stable sort guarantees the one that started earlier still comes first - which matters the moment you sort by one field and then another, for instance sorting employees by name and then by department and expecting the names to stay alphabetical within each department. Bubble and insertion both achieve this by only ever swapping *strictly* out-of-order neighbors, so equal values are never exchanged. Selection sort breaks it: it swaps a far-away small element into place, and that long-distance swap can jump one equal value over another. In-place means using no meaningful extra memory beyond the array itself - all three quadratic sorts are in-place - and it is an entirely separate property from stability, so being in-place does not make a sort stable."
---

Select **every** true statement.
