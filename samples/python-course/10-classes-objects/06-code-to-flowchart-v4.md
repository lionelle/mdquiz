---
id: m10-code-to-flowchart-v4
title: Match a method to its flowchart
kind: multiple_choice
points: 1
tags: [module-10, flowchart]
choices:
  - file: parts/m10-06v4-flow-a.md
    correct: true
  - file: parts/m10-06v4-flow-b.md
  - file: parts/m10-06v4-flow-c.md
feedback:
  general: "The method returns \"low stock\" when self.stock is at most 5, and \"in stock\" otherwise. The matching flowchart uses the stock <= 5 test with \"low stock\" on the Yes branch."
---

Which flowchart correctly represents this method?

```python
class Product:
    def __init__(self, stock: int) -> None:
        self.stock = stock

    def stock_status(self) -> str:
        if self.stock <= 5:
            return "low stock"
        return "in stock"
```
