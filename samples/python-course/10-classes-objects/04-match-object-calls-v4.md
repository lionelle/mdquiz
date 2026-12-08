---
id: m10-match-object-calls-v4
title: Match attribute access and method calls to their values
kind: matching
points: 1
tags: [module-10, code-output]
pairs:
  - left: "mat.length"
    right: "2.5"
  - left: "mat.width"
    right: "8.0"
  - left: "mat.area()"
    right: "20.0"
  - left: "mat.perimeter()"
    right: "21.0"
distractors: ["10.5", "40.0"]
feedback:
  general: "`mat.length` and `mat.width` use dot notation to read attributes directly. `mat.area()` returns length * width (2.5 * 8.0 = 20.0), and `mat.perimeter()` returns 2 * (length + width) (2 * 10.5 = 21.0)."
---

Given this class:

```
class Mat:
    def __init__(self, length: float, width: float) -> None:
        self.length = length
        self.width = width

    def area(self) -> float:
        return self.length * self.width

    def perimeter(self) -> float:
        return 2 * (self.length + self.width)
```

and this object:

```
mat = Mat(2.5, 8.0)
```

Match each expression to the value it evaluates to.
