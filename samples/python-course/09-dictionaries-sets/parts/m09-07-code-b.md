```python
def lookup(n: int, table: dict[int, int]) -> int:
    if n in table:
        return -1
    return table[n]
```
