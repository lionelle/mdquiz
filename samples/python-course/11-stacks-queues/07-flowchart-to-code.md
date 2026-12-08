---
id: m11-flowchart-to-code
title: Match a flowchart to its function
kind: multiple_choice
points: 1
tags: [module-11, flowchart]
choices:
  - file: parts/m11-07-code-a.md
    correct: true
  - file: parts/m11-07-code-b.md
  - file: parts/m11-07-code-c.md
feedback:
  general: "The diamond tests whether `start` equals `end`, returning `True` only on that branch and `False` otherwise. The matching code uses that exact test and returns `True` on it."
---

Which function matches this flowchart?

```mermaid
flowchart TD
  A([Start: start, end]) --> B{start == end?}
  B -->|Yes| C[/Return True/]
  B -->|No| D[/Return False/]
```
