```python
class Account:
    def __init__(self, balance: float) -> None:
        self.balance = balance

    def is_wealthy(self) -> bool:
        if self.balance >= 100:
            return True
        return False
```
