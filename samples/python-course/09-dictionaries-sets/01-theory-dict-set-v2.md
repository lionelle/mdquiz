---
id: m09-theory-dict-set-v2
title: Dictionaries and sets (concepts)
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "The keys of a dictionary must be unique - assigning to an existing key overwrites its value rather than creating a duplicate entry."
    correct: true
  - text: "The keys of a dictionary must be immutable, so a tuple can be used as a key but a list cannot."
    correct: true
  - text: "A dictionary's values can be any type, including another dictionary."
    correct: true
  - text: "Like a list, a set has a first element that can be accessed with `s[0]`."
  - text: "A set automatically drops duplicate elements, so `{4, 4, 4, 9}` has two elements."
    correct: true
feedback:
  general: "A set is not a sequence, so it has no index and no first element - `s[0]` is an error. A dictionary's keys must be unique and immutable (a tuple works, a list does not), but its values can be any type, including another dictionary. A set also keeps only unique elements and has no order or index of its own."
---

Select **all** statements that are true about Python dictionaries and sets.
