---
id: m05-flowchart-to-code-v2
title: Match a flowchart to its function - v2
kind: multiple_choice
points: 1
tags: [module-05, flowchart]
choices:
  - file: parts/m05-07v2-code-a.md
    correct: true
  - file: parts/m05-07v2-code-b.md
  - file: parts/m05-07v2-code-c.md
feedback:
  general: "The diamond tests `len(letters) > 3`: the Yes branch returns \"long word\", the No branch returns \"short word\". The matching code keeps `len(letters) > 3` and returns \"long word\" first."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: letters]) --> B{"len(letters) > 3?"}
  B -->|Yes| C[/Return long word/]
  B -->|No| D[/Return short word/]
```
