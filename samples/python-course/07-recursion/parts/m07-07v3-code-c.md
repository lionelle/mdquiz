```python
def descend(n: int) -> str:
    if n <= 0:
        return ""
    return descend(n - 1) + str(n)
```
