---
id: m02-flowchart-to-code
title: Match flowchart to its code
kind: multiple_choice
points: 1
tags: [module-02, flowchart]
choices:
  - file: parts/m02-06-code-a.md
    correct: true
  - file: parts/m02-06-code-b.md
  - file: parts/m02-06-code-c.md
feedback:
  general: "The diamond tests x > 0: the Yes branch prints positive, the No branch prints non-positive. The matching code keeps x > 0 and prints positive in the if-branch."
---

Which code matches this flowchart?

```mermaid
flowchart TD
  A([Start]) --> B[x = -5]
  B --> C{x > 0?}
  C -->|Yes| D[/Print positive/]
  C -->|No| E[/Print non-positive/]
```
