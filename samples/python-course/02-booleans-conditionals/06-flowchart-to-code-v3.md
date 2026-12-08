---
id: m02-flowchart-to-code-v3
title: Match flowchart to its code v3
kind: multiple_choice
points: 1
tags: [module-02, flowchart]
choices:
  - file: parts/m02-06v3-code-a.md
    correct: true
  - file: parts/m02-06v3-code-b.md
  - file: parts/m02-06v3-code-c.md
feedback:
  general: "The diamond tests w < 0: the Yes branch prints negative, the No branch prints non-negative. The matching code keeps w < 0 and prints negative in the if-branch."
---

Which code matches this flowchart?

```mermaid
flowchart TD
  A([Start]) --> B[w = 4]
  B --> C{w < 0?}
  C -->|Yes| D[/Print negative/]
  C -->|No| E[/Print non-negative/]
```
