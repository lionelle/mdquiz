---
id: m08-flowchart-to-code-v2
title: Match a flowchart to its function (v2)
kind: multiple_choice
points: 1
tags: [module-08, flowchart]
choices:
  - file: parts/m08-07v2-code-a.md
    correct: true
  - file: parts/m08-07v2-code-b.md
  - file: parts/m08-07v2-code-c.md
feedback:
  general: "The diamond tests `amount >= 0`: the No branch (negative) raises `ValueError`, the Yes branch (zero or more) returns `amount * 3`. The matching code raises `ValueError` only when `amount` is negative."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: amount]) --> B{amount >= 0?}
  B -->|No| C[/Raise ValueError/]
  B -->|Yes| D[/Return amount * 3/]
```
