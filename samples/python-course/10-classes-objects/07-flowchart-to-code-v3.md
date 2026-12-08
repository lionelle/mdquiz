---
id: m10-flowchart-to-code-v3
title: Match a flowchart to its method
kind: multiple_choice
points: 1
tags: [module-10, flowchart]
choices:
  - file: parts/m10-07v3-code-a.md
    correct: true
  - file: parts/m10-07v3-code-b.md
  - file: parts/m10-07v3-code-c.md
feedback:
  general: "The diamond tests score >= 60: the Yes branch returns True, the No branch returns False. The matching code keeps score >= 60 and returns True first, reading the value through self.score."
---

Which method matches this flowchart?

```mermaid
flowchart TD
  A([Start: self.score]) --> B{score >= 60?}
  B -->|Yes| C[/Return True/]
  B -->|No| D[/Return False/]
```
