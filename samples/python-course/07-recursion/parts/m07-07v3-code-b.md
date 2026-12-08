```python
def descend(n: int) -> str:
    if n <= 1:
        return ""
    return str(n) + descend(n - 1)
```
