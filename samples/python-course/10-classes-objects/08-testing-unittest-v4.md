---
id: m10-testing-unittest-v4
title: Testing a class with unittest
kind: multiple_select
points: 1
tags: [module-10, testing]
choices:
  - text: 'Because `volume()` returns a float, `assertAlmostEqual` is the right choice - floating-point results can differ by a tiny rounding amount.'
    correct: true
  - text: 'The test class must inherit from `unittest.TestCase` to use assertion methods like `assertEqual`.'
    correct: true
  - text: '`assertEqual(actual, expected)` fails the test when `actual` is not equal to `expected`.'
    correct: true
  - text: 'For the float returned by `volume()`, `assertEqual` is a safer choice than `assertAlmostEqual`.'
  - text: '`assertAlmostEqual` is meant for comparing two strings.'
feedback:
  general: 'Use `assertAlmostEqual` for floating-point results (rounding can make an exact `assertEqual` fail) and `assertEqual` for exact values such as ints and strings. A test class inherits from `unittest.TestCase` to get the assertion methods, and `assertEqual(actual, expected)` fails when the two differ.'
---

You are writing a `unittest` test for this class:

```python
class Cone:
    def __init__(self, radius: float, height: float) -> None:
        self.radius = radius
        self.height = height

    def volume(self) -> float:
        return (1 / 3) * 3.14159 * self.radius ** 2 * self.height
```

Select **every** true statement about testing it with `unittest`.
