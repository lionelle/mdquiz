---
id: m05-flowchart-to-code-v3
title: Match a flowchart to its function - v3
kind: multiple_choice
points: 1
tags: [module-05, flowchart]
choices:
  - file: parts/m05-07v3-code-a.md
    correct: true
  - file: parts/m05-07v3-code-b.md
  - file: parts/m05-07v3-code-c.md
feedback:
  general: "The diamond tests `len(data) <= 1`: the Yes branch returns \"trivial\", the No branch returns \"nontrivial\". The matching code keeps `len(data) <= 1` and returns \"trivial\" first."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: data]) --> B{"len(data) <= 1?"}
  B -->|Yes| C[/Return trivial/]
  B -->|No| D[/Return nontrivial/]
```
