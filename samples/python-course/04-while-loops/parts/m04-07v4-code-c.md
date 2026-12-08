```python
def sum_of_odds(limit: int) -> int:
    total = 0
    count = 1
    while count <= 9:
        count = count + 2
        total = total + count
    return total
```
