---
id: m04-flowchart-to-code-v3
title: Match a flowchart to its code
kind: multiple_choice
points: 1
tags: [module-04, flowchart]
choices:
  - file: parts/m04-07v3-code-a.md
    correct: true
  - file: parts/m04-07v3-code-b.md
  - file: parts/m04-07v3-code-c.md
feedback:
  general: "The diamond re-checks count >= 1 before every pass, and each pass adds count to total before decrementing count, giving 5 + 4 + 3 + 2 + 1 = 15. The one stopping at count > 1 never adds 1. The one that decrements count before adding it to total adds 4 + 3 + 2 + 1 + 0 instead."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start]) --> B[total = 0, count = 5]
  B --> C{count >= 1?}
  C -->|Yes| D[total = total + count]
  D --> E[count = count - 1]
  E --> C
  C -->|No| F[/Return total/]
```
