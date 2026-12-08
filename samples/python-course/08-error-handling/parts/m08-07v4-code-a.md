```python
def decrement(level: int) -> int:
    if level <= 1:
        raise ValueError("level too low")
    return level - 1
```
