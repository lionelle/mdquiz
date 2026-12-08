```python
def sum_down_to_one(limit: int) -> int:
    total = 0
    count = 5
    while count >= 1:
        total = total + count
        count = count - 1
    return total
```
