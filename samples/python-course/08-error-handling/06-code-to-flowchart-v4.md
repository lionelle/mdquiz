---
id: m08-code-to-flowchart-v4
title: Match code to its flowchart (v4)
kind: multiple_choice
points: 1
tags: [module-08, flowchart]
choices:
  - file: parts/m08-06v4-flow-a.md
    correct: true
  - file: parts/m08-06v4-flow-b.md
  - file: parts/m08-06v4-flow-c.md
feedback:
  general: "The `except` clause catches `KeyError`, so when `item` is not a key in `prices` it returns \"Item not found\"; otherwise it returns the price. The matching flowchart puts the not-found message on the Yes branch (error occurred) and the price on the No branch."
---

Which flowchart correctly represents this function?

```python
def safe_get(prices: dict, item: str) -> str:
    try:
        value = prices[item]
        return f"Price: {value}"
    except KeyError:
        return "Item not found"
```
