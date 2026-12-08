---
id: m05-flowchart-to-code
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-05, flowchart]
choices:
  - file: parts/m05-07-code-a.md
    correct: true
  - file: parts/m05-07-code-b.md
  - file: parts/m05-07-code-c.md
feedback:
  general: "The diamond tests `len(items) >= 2`: the Yes branch returns \"multiple\", the No branch returns \"single or empty\". The matching code keeps `len(items) >= 2` and returns \"multiple\" first."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: items]) --> B{"len(items) >= 2?"}
  B -->|Yes| C[/Return multiple/]
  B -->|No| D[/Return single or empty/]
```
