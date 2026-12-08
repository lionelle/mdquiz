---
id: m09-flowchart-to-code
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-09, flowchart]
choices:
  - file: parts/m09-07-code-a.md
    correct: true
  - file: parts/m09-07-code-b.md
  - file: parts/m09-07-code-c.md
feedback:
  general: "The diamond tests n in table (a key lookup): the Yes branch returns table[n], the No branch returns -1. The matching code keeps n in table and returns table[n] first."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: n, table]) --> B{n in table?}
  B -->|Yes| C[/"Return table[n]"/]
  B -->|No| D[/Return -1/]
```
