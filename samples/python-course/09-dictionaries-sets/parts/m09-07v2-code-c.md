```python
def find(key: int, mapping: dict[int, int]) -> int:
    if key in mapping.values():
        return mapping[key]
    return -1
```
