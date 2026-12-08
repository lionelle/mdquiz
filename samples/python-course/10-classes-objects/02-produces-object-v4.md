---
id: m10-produces-object-v4
title: Evaluate attribute access and a method call
kind: fill_in_blank
points: 1
tags: [module-10, code-output]
blanks:
  a:
    answers: ["Basic"]
    match: exact
  b:
    answers: ["14.99"]
    match: exact
---

Given this class:

```
class Subscription:
    def __init__(self, service: str, plan: str = "Basic") -> None:
        self.service = service
        self.plan = plan
        self.price = 9.99

    def upgrade(self) -> None:
        self.plan = "Premium"
        self.price += 5.00
```

and this object:

```
sub = Subscription("Streamly")
```

- `print(sub.plan)` prints {{a}}
- After calling `sub.upgrade()`, `print(sub.price)` prints {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
