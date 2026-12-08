---
id: m08-flowchart-to-code-v3
title: Match a flowchart to its function (v3)
kind: multiple_choice
points: 1
tags: [module-08, flowchart]
choices:
  - file: parts/m08-07v3-code-a.md
    correct: true
  - file: parts/m08-07v3-code-b.md
  - file: parts/m08-07v3-code-c.md
feedback:
  general: "The diamond tests `score < 100`: the No branch (100 or more) raises `ValueError`, the Yes branch returns `score + 5`. The matching code raises `ValueError` when `score` is 100 or more."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: score]) --> B{score < 100?}
  B -->|No| C[/Raise ValueError/]
  B -->|Yes| D[/Return score + 5/]
```
