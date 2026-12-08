---
id: m05-flowchart-to-code-v4
title: Match a flowchart to its function - v4
kind: multiple_choice
points: 1
tags: [module-05, flowchart]
choices:
  - file: parts/m05-07v4-code-a.md
    correct: true
  - file: parts/m05-07v4-code-b.md
  - file: parts/m05-07v4-code-c.md
feedback:
  general: "The diamond tests `len(tokens) == 0`: the Yes branch returns \"no tokens\", the No branch returns \"has tokens\". The matching code keeps `len(tokens) == 0` and returns \"no tokens\" first."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: tokens]) --> B{"len(tokens) == 0?"}
  B -->|Yes| C[/Return no tokens/]
  B -->|No| D[/Return has tokens/]
```
