---
id: m10-find-error-init-v2
title: Find the error - missing self
kind: multiple_select
points: 1
tags: [module-10, debugging]
choices:
  - text: "Line 2"
  - text: "Line 3"
  - text: "Line 4"
    correct: true
  - text: "Line 6"
  - text: "Line 7"
feedback:
  general: "Line 4 assigns to the local parameter `mileage` instead of the object's attribute, so `self.mileage` is never created. Line 7 then crashes trying to read `self.mileage`, which does not exist. Changing line 4 to `self.mileage = mileage` fixes it."
---

This program should print `150`, but it crashes when run. Select **every** line that must be changed to fix it.

```
1  class Car:
2      def __init__(self, model: str, mileage: int) -> None:
3          self.model = model
4          mileage = mileage
5
6      def drive(self, miles: int) -> None:
7          self.mileage += miles
8
9  civic = Car("Civic", 100)
10 civic.drive(50)
11 print(civic.mileage)
```
