```python
def countdown(n: int) -> str:
    if n <= 1:
        return ""
    return str(n) + countdown(n - 1)
```
