---
id: m03-flowchart-to-code-v4
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-03, flowchart]
choices:
  - file: parts/m03-07v4-code-a.md
    correct: true
  - file: parts/m03-07v4-code-b.md
  - file: parts/m03-07v4-code-c.md
feedback:
  general: "The diamond tests score < 60: the Yes branch returns fail, the No branch returns pass. The matching code keeps score < 60 and returns fail first."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: score]) --> B{score < 60?}
  B -->|Yes| C[/Return fail/]
  B -->|No| D[/Return pass/]
```
