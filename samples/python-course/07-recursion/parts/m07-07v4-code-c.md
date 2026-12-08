```python
def ascend(n: int) -> str:
    if n <= 0:
        return ""
    return str(n) + ascend(n - 1)
```
