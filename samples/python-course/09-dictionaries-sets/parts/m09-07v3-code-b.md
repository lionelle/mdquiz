```python
def fetch(code: int, catalog: dict[int, int]) -> int:
    if code in catalog:
        return -1
    return catalog[code]
```
