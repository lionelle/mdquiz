---
id: m10-find-error-init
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
  general: "Line 4 assigns to the local parameter `age` instead of the object's attribute, so `self.age` is never created. Line 7 then crashes trying to read `self.age`, which does not exist. Changing line 4 to `self.age = age` fixes it."
---

This program should print `4`, but it crashes when run. Select **every** line that must be changed to fix it.

```
1  class Dog:
2      def __init__(self, name: str, age: int) -> None:
3          self.name = name
4          age = age
5
6      def birthday(self) -> None:
7          self.age += 1
8
9  fido = Dog("Fido", 3)
10 fido.birthday()
11 print(fido.age)
```
