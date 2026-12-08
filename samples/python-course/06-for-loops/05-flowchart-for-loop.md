---
id: m06-flowchart-for-loop
title: Trace a for-loop flowchart
kind: multiple_select
points: 1
tags: [module-06, flowchart]
choices:
  - text: "For start = 0, stop = 5, step = 1, this prints 0, 1, 2, 3, 4."
    correct: true
  - text: "For start = 2, stop = 10, step = 2, this prints 2, 4, 6, 8."
    correct: true
  - text: "For start = 2, stop = 10, step = 2, this prints 2, 4, 6, 8, 10."
  - text: "For start = 3, stop = 3, step = 1, the loop body never executes."
    correct: true
  - text: "For start = 0, stop = 1, step = 1, this prints only 0."
    correct: true
  - text: "The value of `i` can equal `stop` at the moment it is printed."
feedback:
  general: "The diamond re-checks `i < stop` before every print, so `i` only ever gets printed while it is still less than `stop` - it never reaches `stop` itself. That is why start=0, stop=5, step=1 prints 0 through 4 (not 5), and start=2, stop=10, step=2 prints 2, 4, 6, 8 (not 10 - stop is excluded). When start already fails the test, as with start=3, stop=3, step=1 (3 < 3 is false), the body never runs at all."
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
