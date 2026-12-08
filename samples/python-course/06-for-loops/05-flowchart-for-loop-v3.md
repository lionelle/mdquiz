---
id: m06-flowchart-for-loop-v3
title: Trace a for-loop flowchart
kind: multiple_select
points: 1
tags: [module-06, flowchart]
choices:
  - text: "For start = 2, stop = 9, step = 1, this prints 2, 3, 4, 5, 6, 7, 8."
    correct: true
  - text: "For start = 1, stop = 21, step = 5, this prints 1, 6, 11, 16."
    correct: true
  - text: "For start = 1, stop = 21, step = 5, this prints 1, 6, 11, 16, 21."
  - text: "For start = 7, stop = 7, step = 1, the loop body never executes."
    correct: true
  - text: "For start = 9, stop = 10, step = 1, this prints only 9."
    correct: true
  - text: "The value of `i` can equal `stop` at the moment it is printed."
feedback:
  general: "The diamond re-checks `i < stop` before every print, so `i` only ever gets printed while it is still less than `stop` - it never reaches `stop` itself. That is why start=2, stop=9, step=1 prints 2 through 8 (not 9), and start=1, stop=21, step=5 prints 1, 6, 11, 16 (not 21 - stop is excluded). When start already fails the test, as with start=7, stop=7, step=1 (7 < 7 is false), the body never runs at all."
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
