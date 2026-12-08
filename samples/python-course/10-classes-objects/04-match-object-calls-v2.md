---
id: m10-match-object-calls-v2
title: Match attribute access and method calls to their values
kind: matching
points: 1
tags: [module-10, code-output]
pairs:
  - left: "box.width"
    right: "5.0"
  - left: "box.height"
    right: "2.0"
  - left: "box.area()"
    right: "10.0"
  - left: "box.perimeter()"
    right: "14.0"
distractors: ["7.0", "20.0"]
feedback:
  general: "`box.width` and `box.height` use dot notation to read attributes directly. `box.area()` returns width * height (5.0 * 2.0 = 10.0), and `box.perimeter()` returns 2 * (width + height) (2 * 7.0 = 14.0)."
---

Given this class:

```
class Box:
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
box = Box(5.0, 2.0)
```

Match each expression to the value it evaluates to.
