```python
def count_up(n: int) -> str:
    if n <= 0:
        return ""
    return str(n) + count_up(n - 1)
```
