---
id: m09-theory-dict-set-v3
title: Dictionaries and sets (concepts)
kind: multiple_select
points: 1
tags: [module-09, theory]
choices:
  - text: "The keys of a dictionary must be unique - storing a new value at an existing key replaces the old value rather than adding a second entry."
    correct: true
  - text: "The keys of a dictionary must be immutable, so a set cannot be used as a key."
    correct: true
  - text: "A dictionary's values can be any type, including a tuple."
    correct: true
  - text: "Like a dictionary, a set preserves the order in which elements were added."
  - text: "A set automatically drops duplicate elements, so `{2, 2, 5, 5, 5}` has two elements."
    correct: true
feedback:
  general: "A set has no guaranteed order - unlike a dictionary, which preserves insertion order, iterating a set can produce its elements in any order. A dictionary's keys must be unique and immutable (so a mutable set cannot be used as a key), but its values can be any type, including a tuple. A set also keeps only unique elements."
---

Select **all** statements that are true about Python dictionaries and sets.
