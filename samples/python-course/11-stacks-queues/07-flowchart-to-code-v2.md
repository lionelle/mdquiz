---
id: m11-flowchart-to-code-v2
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-11, flowchart]
choices:
  - file: parts/m11-07v2-code-a.md
    correct: true
  - file: parts/m11-07v2-code-b.md
  - file: parts/m11-07v2-code-c.md
feedback:
  general: "The diamond tests whether `count` equals `0`, returning `True` only on that branch and `False` otherwise. The matching code uses that exact test and returns `True` on it."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: count]) --> B{count == 0?}
  B -->|Yes| C[/Return True/]
  B -->|No| D[/Return False/]
```
