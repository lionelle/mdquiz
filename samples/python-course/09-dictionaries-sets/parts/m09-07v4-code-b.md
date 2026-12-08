```python
def resolve(uid: int, registry: dict[int, int]) -> int:
    if uid in registry:
        return -1
    return registry[uid]
```
