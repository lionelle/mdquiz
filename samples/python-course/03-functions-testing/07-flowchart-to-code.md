---
id: m03-flowchart-to-code
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-03, flowchart]
choices:
  - file: parts/m03-07-code-a.md
    correct: true
  - file: parts/m03-07-code-b.md
  - file: parts/m03-07-code-c.md
feedback:
  general: "The diamond tests n > 0: the Yes branch returns positive, the No branch returns not positive. The matching code keeps n > 0 and returns positive first."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: n]) --> B{n > 0?}
  B -->|Yes| C[/Return positive/]
  B -->|No| D[/Return not positive/]
```
