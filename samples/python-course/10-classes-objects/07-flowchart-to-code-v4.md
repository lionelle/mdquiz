---
id: m10-flowchart-to-code-v4
title: Match a flowchart to its method
kind: multiple_choice
points: 1
tags: [module-10, flowchart]
choices:
  - file: parts/m10-07v4-code-a.md
    correct: true
  - file: parts/m10-07v4-code-b.md
  - file: parts/m10-07v4-code-c.md
feedback:
  general: "The diamond tests stock <= 0: the Yes branch returns True, the No branch returns False. The matching code keeps stock <= 0 and returns True first, reading the value through self.stock."
---

Which method matches this flowchart?

```mermaid
flowchart TD
  A([Start: self.stock]) --> B{stock <= 0?}
  B -->|Yes| C[/Return True/]
  B -->|No| D[/Return False/]
```
