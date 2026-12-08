```python
def countdown(n: int) -> str:
    if n <= 0:
        return ""
    return str(n) + countdown(n - 1)
```
