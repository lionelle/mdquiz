---
id: m04-flowchart-to-code
title: Match a flowchart to its code
kind: multiple_choice
points: 1
tags: [module-04, flowchart]
choices:
  - file: parts/m04-07-code-a.md
    correct: true
  - file: parts/m04-07-code-b.md
  - file: parts/m04-07-code-c.md
feedback:
  general: "The diamond re-checks count <= 5 before every pass, and each pass adds count to total before incrementing count, giving 1 + 2 + 3 + 4 + 5 = 15. The one stopping at count < 5 never adds 5. The one that increments count before adding it to total adds 2 + 3 + 4 + 5 + 6 instead."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start]) --> B[total = 0, count = 1]
  B --> C{count <= 5?}
  C -->|Yes| D[total = total + count]
  D --> E[count = count + 1]
  E --> C
  C -->|No| F[/Return total/]
```
