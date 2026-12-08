---
id: m06-flowchart-to-code
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-06, flowchart]
choices:
  - file: parts/m06-07-code-a.md
    correct: true
  - file: parts/m06-07-code-b.md
  - file: parts/m06-07-code-c.md
feedback:
  general: "The flowchart starts `i` at 0 and keeps printing while `i < len(my_list)`, which visits every index from 0 up to (but not including) the length of the list - exactly the indices that exist. The matching code uses `range(len(my_list))`. The one using `range(1, len(my_list))` skips index 0. The one using `range(len(my_list) + 1)` tries to print one index past the end of the list."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: my_list]) --> B[i = 0]
  B --> C{"i < len(my_list)?"}
  C -->|Yes| D[/Print the element at index i/]
  D --> E[i = i + 1]
  E --> C
  C -->|No| F([End])
```
