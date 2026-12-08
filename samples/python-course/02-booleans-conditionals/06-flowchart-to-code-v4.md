---
id: m02-flowchart-to-code-v4
title: Match flowchart to its code v4
kind: multiple_choice
points: 1
tags: [module-02, flowchart]
choices:
  - file: parts/m02-06v4-code-a.md
    correct: true
  - file: parts/m02-06v4-code-b.md
  - file: parts/m02-06v4-code-c.md
feedback:
  general: "The diamond tests n == 0: the Yes branch prints zero, the No branch prints nonzero. The matching code keeps n == 0 and prints zero in the if-branch."
---

Which code matches this flowchart?

```mermaid
flowchart TD
  A([Start]) --> B[n = 0]
  B --> C{n == 0?}
  C -->|Yes| D[/Print zero/]
  C -->|No| E[/Print nonzero/]
```
