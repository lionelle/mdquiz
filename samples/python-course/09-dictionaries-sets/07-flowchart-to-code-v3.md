---
id: m09-flowchart-to-code-v3
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-09, flowchart]
choices:
  - file: parts/m09-07v3-code-a.md
    correct: true
  - file: parts/m09-07v3-code-b.md
  - file: parts/m09-07v3-code-c.md
feedback:
  general: "The diamond tests code in catalog (a key lookup): the Yes branch returns catalog[code], the No branch returns -1. The matching code keeps code in catalog and returns catalog[code] first."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: code, catalog]) --> B{code in catalog?}
  B -->|Yes| C[/"Return catalog[code]"/]
  B -->|No| D[/Return -1/]
```
