```python
class Exam:
    def __init__(self, score: float) -> None:
        self.score = score

    def is_passing(self) -> bool:
        if self.score >= 60:
            return False
        return True
```
