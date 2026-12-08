---
id: m10-match-object-calls-v3
title: Match attribute access and method calls to their values
kind: matching
points: 1
tags: [module-10, code-output]
pairs:
  - left: "tile.base"
    right: "6.0"
  - left: "tile.height"
    right: "1.5"
  - left: "tile.area()"
    right: "9.0"
  - left: "tile.perimeter()"
    right: "15.0"
distractors: ["7.5", "18.0"]
feedback:
  general: "`tile.base` and `tile.height` use dot notation to read attributes directly. `tile.area()` returns base * height (6.0 * 1.5 = 9.0), and `tile.perimeter()` returns 2 * (base + height) (2 * 7.5 = 15.0)."
---

Given this class:

```
class Tile:
    def __init__(self, base: float, height: float) -> None:
        self.base = base
        self.height = height

    def area(self) -> float:
        return self.base * self.height

    def perimeter(self) -> float:
        return 2 * (self.base + self.height)
```

and this object:

```
tile = Tile(6.0, 1.5)
```

Match each expression to the value it evaluates to.
