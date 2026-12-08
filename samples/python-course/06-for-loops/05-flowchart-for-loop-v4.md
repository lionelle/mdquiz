---
id: m06-flowchart-for-loop-v4
title: Trace a for-loop flowchart
kind: multiple_select
points: 1
tags: [module-06, flowchart]
choices:
  - text: "For start = 0, stop = 7, step = 1, this prints 0, 1, 2, 3, 4, 5, 6."
    correct: true
  - text: "For start = 4, stop = 24, step = 4, this prints 4, 8, 12, 16, 20."
    correct: true
  - text: "For start = 4, stop = 24, step = 4, this prints 4, 8, 12, 16, 20, 24."
  - text: "For start = 2, stop = 2, step = 1, the loop body never executes."
    correct: true
  - text: "For start = 6, stop = 7, step = 1, this prints only 6."
    correct: true
  - text: "The value of `i` can equal `stop` at the moment it is printed."
feedback:
  general: "The diamond re-checks `i < stop` before every print, so `i` only ever gets printed while it is still less than `stop` - it never reaches `stop` itself. That is why start=0, stop=7, step=1 prints 0 through 6 (not 7), and start=4, stop=24, step=4 prints 4, 8, 12, 16, 20 (not 24 - stop is excluded). When start already fails the test, as with start=2, stop=2, step=1 (2 < 2 is false), the body never runs at all."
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
