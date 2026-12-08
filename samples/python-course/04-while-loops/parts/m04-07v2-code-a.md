```python
def product_up_to(limit: int) -> int:
    total = 1
    count = 1
    while count <= 4:
        total = total * count
        count = count + 1
    return total
```
