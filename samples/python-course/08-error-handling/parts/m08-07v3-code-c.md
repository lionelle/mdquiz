```python
def apply_bonus(score: int) -> int:
    if score >= 100:
        raise TypeError("score too high")
    return score + 5
```
