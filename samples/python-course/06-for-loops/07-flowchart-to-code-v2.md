---
id: m06-flowchart-to-code-v2
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-06, flowchart]
choices:
  - file: parts/m06-07v2-code-a.md
    correct: true
  - file: parts/m06-07v2-code-b.md
  - file: parts/m06-07v2-code-c.md
feedback:
  general: "The flowchart starts `idx` at 0 and keeps printing while `idx < len(items)`, which visits every index from 0 up to (but not including) the length of the list - exactly the indices that exist. The matching code uses `range(len(items))`. The one using `range(1, len(items))` skips index 0. The one using `range(len(items) + 1)` tries to print one index past the end of the list."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: items]) --> B[idx = 0]
  B --> C{"idx < len(items)?"}
  C -->|Yes| D[/Print the element at index idx/]
  D --> E[idx = idx + 1]
  E --> C
  C -->|No| F([End])
```
