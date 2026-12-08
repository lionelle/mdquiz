```python
def ascend(n: int) -> str:
    if n <= 1:
        return ""
    return ascend(n - 1) + str(n)
```
