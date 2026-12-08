---
id: m08-code-to-flowchart-v2
title: Match code to its flowchart (v2)
kind: multiple_choice
points: 1
tags: [module-08, flowchart]
choices:
  - file: parts/m08-06v2-flow-a.md
    correct: true
  - file: parts/m08-06v2-flow-b.md
  - file: parts/m08-06v2-flow-c.md
feedback:
  general: "The `except` clause catches `IndexError`, so when the list is empty it returns \"List is empty\"; otherwise it returns the first item. The matching flowchart puts the empty-list message on the Yes branch (error occurred) and the first item on the No branch."
---

Which flowchart correctly represents this function?

```python
def safe_first(items: list) -> str:
    try:
        value = items[0]
        return f"First: {value}"
    except IndexError:
        return "List is empty"
```
