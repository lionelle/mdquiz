---
id: m08-flowchart-to-code
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-08, flowchart]
choices:
  - file: parts/m08-07-code-a.md
    correct: true
  - file: parts/m08-07-code-b.md
  - file: parts/m08-07-code-c.md
feedback:
  general: "The diamond tests `count > 0`: the No branch (0 or negative) raises `ValueError`, the Yes branch returns `count * 2`. The matching code raises `ValueError` on `count <= 0`."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: count]) --> B{count > 0?}
  B -->|No| C[/Raise ValueError/]
  B -->|Yes| D[/Return count * 2/]
```
