```python
def apply_bonus(score: int) -> int:
    if score >= 100:
        raise ValueError("score too high")
    return score + 5
```
