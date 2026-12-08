---
id: m09-flowchart-to-code-v2
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-09, flowchart]
choices:
  - file: parts/m09-07v2-code-a.md
    correct: true
  - file: parts/m09-07v2-code-b.md
  - file: parts/m09-07v2-code-c.md
feedback:
  general: "The diamond tests key in mapping (a key lookup): the Yes branch returns mapping[key], the No branch returns -1. The matching code keeps key in mapping and returns mapping[key] first."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: key, mapping]) --> B{key in mapping?}
  B -->|Yes| C[/"Return mapping[key]"/]
  B -->|No| D[/Return -1/]
```
