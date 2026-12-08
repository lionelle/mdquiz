---
id: m10-produces-object-v2
title: Evaluate attribute access and a method call
kind: fill_in_blank
points: 1
tags: [module-10, code-output]
blanks:
  a:
    answers: ["S"]
    match: exact
  b:
    answers: ["10.5"]
    match: exact
---

Given this class:

```
class Pizza:
    def __init__(self, topping: str, size: str = "S") -> None:
        self.topping = topping
        self.size = size
        self.price = 8.00

    def upsize(self) -> None:
        self.size = "L"
        self.price += 2.50
```

and this object:

```
pie = Pizza("Pepperoni")
```

- `print(pie.size)` prints {{a}}
- After calling `pie.upsize()`, `print(pie.price)` prints {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
