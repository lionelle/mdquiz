---
id: m09-theory-dict-set
title: Dictionaries and sets (concepts)
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "The keys of a dictionary must be unique - no two entries can share the same key."
    correct: true
  - text: "The keys of a dictionary must be immutable, so a list cannot be used as a key."
    correct: true
  - text: "A dictionary's values can be any type, including a list."
    correct: true
  - text: "Like a list, a dictionary has a first element that can be accessed with `d[0]`."
  - text: "A set automatically drops duplicate elements, so `{1, 2, 2, 3}` has three elements."
    correct: true
feedback:
  general: "A dictionary is not a sequence, so it has no index and no first element - `d[0]` is an error unless `0` happens to be a key. Its keys must be unique and immutable, but its values can be any type. A set also keeps only unique elements and has no order or index of its own."
---

Select **all** statements that are true about Python dictionaries and sets.
