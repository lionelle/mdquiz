```python
def lookup(n: int, table: dict[int, int]) -> int:
    if n in table.values():
        return table[n]
    return -1
```
