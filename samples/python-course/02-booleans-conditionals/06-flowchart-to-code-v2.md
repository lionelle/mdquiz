---
id: m02-flowchart-to-code-v2
title: Match flowchart to its code v2
kind: multiple_choice
points: 1
tags: [module-02, flowchart]
choices:
  - file: parts/m02-06v2-code-a.md
    correct: true
  - file: parts/m02-06v2-code-b.md
  - file: parts/m02-06v2-code-c.md
feedback:
  general: "The diamond tests y > 0: the Yes branch prints positive, the No branch prints non-positive. The matching code keeps y > 0 and prints positive in the if-branch."
---

Which code matches this flowchart?

```mermaid
flowchart TD
  A([Start]) --> B[y = 8]
  B --> C{y > 0?}
  C -->|Yes| D[/Print positive/]
  C -->|No| E[/Print non-positive/]
```
