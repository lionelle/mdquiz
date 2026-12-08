---
id: m10-produces-object-v3
title: Evaluate attribute access and a method call
kind: fill_in_blank
points: 1
tags: [module-10, code-output]
blanks:
  a:
    answers: ["General"]
    match: exact
  b:
    answers: ["37.0"]
    match: exact
---

Given this class:

```
class Ticket:
    def __init__(self, event: str, seat: str = "General") -> None:
        self.event = event
        self.seat = seat
        self.price = 12.00

    def upgrade(self) -> None:
        self.seat = "VIP"
        self.price += 25.00
```

and this object:

```
admission = Ticket("Concert")
```

- `print(admission.seat)` prints {{a}}
- After calling `admission.upgrade()`, `print(admission.price)` prints {{b}}

> Enter each answer exactly as shown - **no spaces** before or after, and **capitalization matters**.
