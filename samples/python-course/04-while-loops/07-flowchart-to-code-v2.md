---
id: m04-flowchart-to-code-v2
title: Match a flowchart to its code
kind: multiple_choice
points: 1
tags: [module-04, flowchart]
choices:
  - file: parts/m04-07v2-code-a.md
    correct: true
  - file: parts/m04-07v2-code-b.md
  - file: parts/m04-07v2-code-c.md
feedback:
  general: "The diamond re-checks count <= 4 before every pass, and each pass multiplies total by count before incrementing count, giving 1 x 2 x 3 x 4 = 24. The one stopping at count < 4 never multiplies by 4. The one that increments count before multiplying it into total multiplies by 2 x 3 x 4 x 5 instead."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start]) --> B[total = 1, count = 1]
  B --> C{count <= 4?}
  C -->|Yes| D[total = total * count]
  D --> E[count = count + 1]
  E --> C
  C -->|No| F[/Return total/]
```
