```python
def fetch(code: int, catalog: dict[int, int]) -> int:
    if code in catalog.values():
        return catalog[code]
    return -1
```
