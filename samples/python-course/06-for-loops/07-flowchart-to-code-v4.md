---
id: m06-flowchart-to-code-v4
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-06, flowchart]
choices:
  - file: parts/m06-07v4-code-a.md
    correct: true
  - file: parts/m06-07v4-code-b.md
  - file: parts/m06-07v4-code-c.md
feedback:
  general: "The flowchart starts `j` at 0 and keeps printing while `j < len(data)`, which visits every index from 0 up to (but not including) the length of the list - exactly the indices that exist. The matching code uses `range(len(data))`. The one using `range(1, len(data))` skips index 0. The one using `range(len(data) + 1)` tries to print one index past the end of the list."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: data]) --> B[j = 0]
  B --> C{"j < len(data)?"}
  C -->|Yes| D[/Print the element at index j/]
  D --> E[j = j + 1]
  E --> C
  C -->|No| F([End])
```
