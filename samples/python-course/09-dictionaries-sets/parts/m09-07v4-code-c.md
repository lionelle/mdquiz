```python
def resolve(uid: int, registry: dict[int, int]) -> int:
    if uid in registry.values():
        return registry[uid]
    return -1
```
