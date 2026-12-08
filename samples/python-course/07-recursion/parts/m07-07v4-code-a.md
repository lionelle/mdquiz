```python
def ascend(n: int) -> str:
    if n <= 0:
        return ""
    return ascend(n - 1) + str(n)
```
