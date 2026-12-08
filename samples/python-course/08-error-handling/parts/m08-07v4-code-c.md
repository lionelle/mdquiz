```python
def decrement(level: int) -> int:
    if level <= 1:
        raise TypeError("level too low")
    return level - 1
```
