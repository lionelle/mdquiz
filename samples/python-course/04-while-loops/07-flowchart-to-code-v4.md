---
id: m04-flowchart-to-code-v4
title: Match a flowchart to its code
kind: multiple_choice
points: 1
tags: [module-04, flowchart]
choices:
  - file: parts/m04-07v4-code-a.md
    correct: true
  - file: parts/m04-07v4-code-b.md
  - file: parts/m04-07v4-code-c.md
feedback:
  general: "The diamond re-checks count <= 9 before every pass, and each pass adds count to total before advancing count by 2, giving 1 + 3 + 5 + 7 + 9 = 25. The one stopping at count < 9 never adds 9. The one that advances count before adding it to total adds 3 + 5 + 7 + 9 + 11 instead."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start]) --> B[total = 0, count = 1]
  B --> C{count <= 9?}
  C -->|Yes| D[total = total + count]
  D --> E[count = count + 2]
  E --> C
  C -->|No| F[/Return total/]
```
