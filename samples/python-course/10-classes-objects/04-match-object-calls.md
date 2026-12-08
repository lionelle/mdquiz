---
id: m10-match-object-calls
title: Match attribute access and method calls to their values
kind: matching
points: 1
tags: [module-10, code-output]
pairs:
  - left: "rect.width"
    right: "3.0"
  - left: "rect.height"
    right: "4.0"
  - left: "rect.area()"
    right: "12.0"
  - left: "rect.perimeter()"
    right: "14.0"
distractors: ["7.0", "24.0"]
feedback:
  general: "`rect.width` and `rect.height` use dot notation to read attributes directly. `rect.area()` returns width * height (3.0 * 4.0 = 12.0), and `rect.perimeter()` returns 2 * (width + height) (2 * 7.0 = 14.0)."
---

Given this class:

```
class Rectangle:
    def __init__(self, width: float, height: float) -> None:
        self.width = width
        self.height = height

    def area(self) -> float:
        return self.width * self.height

    def perimeter(self) -> float:
        return 2 * (self.width + self.height)
```

and this object:

```
rect = Rectangle(3.0, 4.0)
```

Match each expression to the value it evaluates to.
