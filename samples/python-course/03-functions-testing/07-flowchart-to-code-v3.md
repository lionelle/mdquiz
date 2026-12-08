---
id: m03-flowchart-to-code-v3
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-03, flowchart]
choices:
  - file: parts/m03-07v3-code-a.md
    correct: true
  - file: parts/m03-07v3-code-b.md
  - file: parts/m03-07v3-code-c.md
feedback:
  general: "The diamond tests temp <= 0: the Yes branch returns freezing, the No branch returns not freezing. The matching code keeps temp <= 0 and returns freezing first."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: temp]) --> B{temp <= 0?}
  B -->|Yes| C[/Return freezing/]
  B -->|No| D[/Return not freezing/]
```
