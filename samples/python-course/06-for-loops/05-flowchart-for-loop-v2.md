---
id: m06-flowchart-for-loop-v2
title: Trace a for-loop flowchart
kind: multiple_select
points: 1
tags: [module-06, flowchart]
choices:
  - text: "For start = 1, stop = 6, step = 1, this prints 1, 2, 3, 4, 5."
    correct: true
  - text: "For start = 3, stop = 15, step = 3, this prints 3, 6, 9, 12."
    correct: true
  - text: "For start = 3, stop = 15, step = 3, this prints 3, 6, 9, 12, 15."
  - text: "For start = 5, stop = 5, step = 1, the loop body never executes."
    correct: true
  - text: "For start = 4, stop = 5, step = 1, this prints only 4."
    correct: true
  - text: "The value of `i` can equal `stop` at the moment it is printed."
feedback:
  general: "The diamond re-checks `i < stop` before every print, so `i` only ever gets printed while it is still less than `stop` - it never reaches `stop` itself. That is why start=1, stop=6, step=1 prints 1 through 5 (not 6), and start=3, stop=15, step=3 prints 3, 6, 9, 12 (not 15 - stop is excluded). When start already fails the test, as with start=5, stop=5, step=1 (5 < 5 is false), the body never runs at all."
---

The flowchart below describes a `for` loop equivalent to `for i in range(start, stop, step): print(i)` (assume `step` is always positive). Select **every** statement that is true about it.

```mermaid
flowchart TD
  A([Start: start, stop, step]) --> B[i = start]
  B --> C{i < stop?}
  C -->|Yes| D[/Print i/]
  D --> E[i = i + step]
  E --> C
  C -->|No| F([End])
```
