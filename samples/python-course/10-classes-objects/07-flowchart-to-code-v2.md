---
id: m10-flowchart-to-code-v2
title: Match a flowchart to its method
kind: multiple_choice
points: 1
tags: [module-10, flowchart]
choices:
  - file: parts/m10-07v2-code-a.md
    correct: true
  - file: parts/m10-07v2-code-b.md
  - file: parts/m10-07v2-code-c.md
feedback:
  general: "The diamond tests age >= 18: the Yes branch returns True, the No branch returns False. The matching code keeps age >= 18 and returns True first, reading the value through self.age."
---

Which method matches this flowchart?

```mermaid
flowchart TD
  A([Start: self.age]) --> B{age >= 18?}
  B -->|Yes| C[/Return True/]
  B -->|No| D[/Return False/]
```
