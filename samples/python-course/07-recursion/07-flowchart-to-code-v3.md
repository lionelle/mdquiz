---
id: m07-flowchart-to-code-v3
title: Match a flowchart to its recursive function
kind: multiple_choice
points: 1
tags: [module-07, flowchart]
choices:
  - file: parts/m07-07v3-code-a.md
    correct: true
  - file: parts/m07-07v3-code-b.md
  - file: parts/m07-07v3-code-c.md
feedback:
  general: "The base case (`n <= 0`) returns the empty string; the recursive step returns `str(n)` **before** the recursive call. The matching code follows that order. The one stopping one step too early (`n <= 1`) drops the last value, and the one reversing the concatenation order returns the digits in the opposite order (a different string)."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A(["Start: n"]) --> B{"n <= 0?"}
  B -->|Yes| C[/"Return empty string"/]
  B -->|No| D[/"Return str(n) + descend(n - 1)"/]
```
