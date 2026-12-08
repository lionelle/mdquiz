---
id: m12-flowchart-binary-search-v2
title: Trace a binary search flowchart
kind: multiple_select
points: 1
tags: [module-12, flowchart]
choices:
  - text: "The flowchart returns 6, the index where 47 appears in the list."
    correct: true
  - text: "This flowchart only produces the correct answer because the list is sorted."
    correct: true
  - text: "If `target` were `999` (larger than every element), the flowchart would return -1."
    correct: true
  - text: "The flowchart compares `target` to every element in the list before it can return an answer."
  - text: "Doubling the length of the list would roughly double the number of times the flowchart loops back to `low > high?`."
feedback:
  general: "Tracing it: mid lands on index 3 (14, which is less than 47, so `low` moves up), then index 5 (33, which is less than 47, so `low` moves up again), then index 6 (47 - a match), returning 6 after only 3 passes through the loop. Because the flowchart discards the half of the range it hasn't yet checked at each step, it only works correctly when the list is already sorted. For target 999, `low` keeps climbing past `high` and the loop exits, returning -1. It never checks every element - that's linear search's approach - and because this is $O(\\log n)$, doubling n only adds about one more pass, not double the passes."
---

The flowchart below performs binary search over a **sorted** list. Trace it for `items = [2, 5, 9, 14, 20, 33, 47, 60]` and `target = 47`, then select **every** true statement.

```mermaid
flowchart TD
  A([Start: sorted list, target]) --> B[low = 0, high = last index]
  B --> C{low > high?}
  C -->|Yes| D[/Return -1/]
  C -->|No| E[mid = middle index between low and high]
  E --> F{list at mid equals target?}
  F -->|Yes| G[/Return mid/]
  F -->|No| H{list at mid less than target?}
  H -->|Yes| I[low = mid + 1] --> C
  H -->|No| J[high = mid - 1] --> C
```
