```python
def count_up(n: int) -> str:
    if n <= 1:
        return ""
    return count_up(n - 1) + str(n)
```
