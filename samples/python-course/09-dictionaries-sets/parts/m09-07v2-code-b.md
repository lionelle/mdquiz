```python
def find(key: int, mapping: dict[int, int]) -> int:
    if key in mapping:
        return -1
    return mapping[key]
```
