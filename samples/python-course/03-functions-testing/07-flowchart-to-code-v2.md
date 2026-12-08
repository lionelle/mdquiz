---
id: m03-flowchart-to-code-v2
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-03, flowchart]
choices:
  - file: parts/m03-07v2-code-a.md
    correct: true
  - file: parts/m03-07v2-code-b.md
  - file: parts/m03-07v2-code-c.md
feedback:
  general: "The diamond tests age >= 18: the Yes branch returns adult, the No branch returns minor. The matching code keeps age >= 18 and returns adult first."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: age]) --> B{age >= 18?}
  B -->|Yes| C[/Return adult/]
  B -->|No| D[/Return minor/]
```
