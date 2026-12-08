---
id: m08-flowchart-to-code-v4
title: Match a flowchart to its function (v4)
kind: multiple_choice
points: 1
tags: [module-08, flowchart]
choices:
  - file: parts/m08-07v4-code-a.md
    correct: true
  - file: parts/m08-07v4-code-b.md
  - file: parts/m08-07v4-code-c.md
feedback:
  general: "The diamond tests `level > 1`: the No branch (1 or less) raises `ValueError`, the Yes branch returns `level - 1`. The matching code raises `ValueError` when `level` is 1 or less."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: level]) --> B{level > 1?}
  B -->|No| C[/Raise ValueError/]
  B -->|Yes| D[/Return level - 1/]
```
