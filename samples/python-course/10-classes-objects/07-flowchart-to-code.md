---
id: m10-flowchart-to-code
title: Match a flowchart to its method
kind: multiple_choice
points: 1
tags: [module-10, flowchart]
choices:
  - file: parts/m10-07-code-a.md
    correct: true
  - file: parts/m10-07-code-b.md
  - file: parts/m10-07-code-c.md
feedback:
  general: "The diamond tests balance >= 100: the Yes branch returns True, the No branch returns False. The matching code keeps balance >= 100 and returns True first, reading the value through self.balance."
---

Which method matches this flowchart?

```mermaid
flowchart TD
  A([Start: self.balance]) --> B{balance >= 100?}
  B -->|Yes| C[/Return True/]
  B -->|No| D[/Return False/]
```
