---
id: m10-produces-object
title: Evaluate attribute access and a method call
kind: fill_in_blank
points: 1
tags: [module-10, code-output]
blanks:
  a:
    answers: ["M"]
    match: exact
  b:
    answers: ["4.5"]
    match: exact
---

Given this class:

```
class Coffee:
    def __init__(self, name: str, size: str = "M") -> None:
        self.name = name
        self.size = size
        self.price = 3.50

    def upsize(self) -> None:
        self.size = "L"
        self.price += 1.00
```

and this object:

```
drink = Coffee("Latte")
```

- `print(drink.size)` prints {{a}}
- After calling `drink.upsize()`, `print(drink.price)` prints {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
