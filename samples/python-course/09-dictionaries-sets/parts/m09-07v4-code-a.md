```python
def resolve(uid: int, registry: dict[int, int]) -> int:
    if uid in registry:
        return registry[uid]
    return -1
```
