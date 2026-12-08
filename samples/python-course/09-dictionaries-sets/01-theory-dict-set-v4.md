---
id: m09-theory-dict-set-v4
title: Dictionaries and sets (concepts)
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "The keys of a dictionary must be unique - a dictionary literal with a repeated key keeps only the last value written for that key."
    correct: true
  - text: "The keys of a dictionary must be immutable, so a dictionary cannot be used as a key."
    correct: true
  - text: "A dictionary's values can be any type, including a set."
    correct: true
  - text: "Like a list, a dictionary can be sliced with `d[0:2]` to get its first two entries."
  - text: "A set automatically drops duplicate elements, so `{\"x\", \"x\", \"y\", \"z\", \"z\"}` has three elements."
    correct: true
feedback:
  general: "A dictionary is not a sequence, so it cannot be sliced - `d[0:2]` is an error. Its keys must be unique and immutable (so a mutable dictionary cannot itself be used as a key), but its values can be any type, including a set. A set also keeps only unique elements."
---

Select **all** statements that are true about Python dictionaries and sets.
