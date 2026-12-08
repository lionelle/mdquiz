```python
def countdown(n: int) -> str:
    if n <= 0:
        return ""
    return countdown(n - 1) + str(n)
```
