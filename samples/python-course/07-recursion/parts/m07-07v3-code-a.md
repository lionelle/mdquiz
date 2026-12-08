```python
def descend(n: int) -> str:
    if n <= 0:
        return ""
    return str(n) + descend(n - 1)
```
