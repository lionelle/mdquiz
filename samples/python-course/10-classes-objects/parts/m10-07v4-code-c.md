```python
class Inventory:
    def __init__(self, stock: int) -> None:
        self.stock = stock

    def is_out_of_stock(self) -> bool:
        if self.stock <= 0:
            return False
        return True
```
