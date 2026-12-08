---
id: m06-flowchart-to-code-v3
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-06, flowchart]
choices:
  - file: parts/m06-07v3-code-a.md
    correct: true
  - file: parts/m06-07v3-code-b.md
  - file: parts/m06-07v3-code-c.md
feedback:
  general: "The flowchart starts `pos` at 0 and keeps printing while `pos < len(values)`, which visits every index from 0 up to (but not including) the length of the list - exactly the indices that exist. The matching code uses `range(len(values))`. The one using `range(1, len(values))` skips index 0. The one using `range(len(values) + 1)` tries to print one index past the end of the list."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: values]) --> B[pos = 0]
  B --> C{"pos < len(values)?"}
  C -->|Yes| D[/Print the element at index pos/]
  D --> E[pos = pos + 1]
  E --> C
  C -->|No| F([End])
```
