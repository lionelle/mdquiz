---
id: m09-flowchart-to-code-v4
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-09, flowchart]
choices:
  - file: parts/m09-07v4-code-a.md
    correct: true
  - file: parts/m09-07v4-code-b.md
  - file: parts/m09-07v4-code-c.md
feedback:
  general: "The diamond tests uid in registry (a key lookup): the Yes branch returns registry[uid], the No branch returns -1. The matching code keeps uid in registry and returns registry[uid] first."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: uid, registry]) --> B{uid in registry?}
  B -->|Yes| C[/"Return registry[uid]"/]
  B -->|No| D[/Return -1/]
```
