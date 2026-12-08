---
id: m08-code-to-flowchart-v3
title: Match code to its flowchart (v3)
kind: multiple_choice
points: 1
tags: [module-08, flowchart]
choices:
  - file: parts/m08-06v3-flow-a.md
    correct: true
  - file: parts/m08-06v3-flow-b.md
  - file: parts/m08-06v3-flow-c.md
feedback:
  general: "The `except` clause catches `ValueError`, so when the text cannot be parsed it returns \"Not a number\"; otherwise it returns the parsed value. The matching flowchart puts the not-a-number message on the Yes branch (error occurred) and the parsed value on the No branch."
---

Which flowchart correctly represents this function?

```python
def safe_to_int(text: str) -> str:
    try:
        value = int(text)
        return f"Parsed: {value}"
    except ValueError:
        return "Not a number"
```
