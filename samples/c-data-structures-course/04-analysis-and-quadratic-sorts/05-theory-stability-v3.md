---
id: m04-theory-stability-v3
title: Stability and in-place sorting - variation 3
kind: multiple_select
points: 1
tags: [module-04, theory]
choices:
  - text: "An in-place sort uses no meaningful extra memory beyond the array itself."
    correct: true
  - text: "Sorting employees by name and then by department keeps the names alphabetical within each department only if the second sort is stable."
    correct: true
  - text: "Bubble sort becomes unstable if it swaps neighbors whenever `arr[j] >= arr[j+1]`."
    correct: true
  - text: "Insertion sort is not stable."
  - text: "Every in-place sort is unstable, because it has nowhere to record the original order."
feedback:
  general: "The two-pass sorting example is the clearest reason anyone cares about stability. Sort by name, then sort by department: if the department sort is stable, records that share a department keep the name order the first pass gave them, and you get exactly what you wanted. If it is not, that ordering is scrambled and the first sort was wasted. The `>=` comparison is the mechanism, and it is worth dwelling on because it is a one-character bug: bubble sort is stable precisely because it swaps only when the left element is **strictly** greater. Change `>` to `>=` and it starts exchanging *equal* neighbors, which reverses their relative order for no benefit whatsoever - the array still comes out sorted, so nothing looks wrong, and stability is silently gone. The two false statements: insertion sort **is** stable, for the same reason bubble sort is - it shifts elements along only while they are strictly greater than the value being inserted, so an equal value stops the shift and the newcomer settles after it. And in-place and stable are independent properties: bubble and insertion are both, selection is in-place but not stable, so no rule connects them."
---

Select **every** true statement.
