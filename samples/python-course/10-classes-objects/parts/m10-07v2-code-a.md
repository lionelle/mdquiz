```python
class Person:
    def __init__(self, age: int) -> None:
        self.age = age

    def is_adult(self) -> bool:
        if self.age >= 18:
            return True
        return False
```
