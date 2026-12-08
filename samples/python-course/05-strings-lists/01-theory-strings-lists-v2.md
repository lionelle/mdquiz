---
id: m05-theory-strings-lists-v2
title: Strings, lists, and mutability (concepts) - v2
kind: multiple_select
points: 1
tags: [module-05, theory]
choices:
  - text: "Once created, a string cannot be changed in place - methods like `upper` return a brand new string."
    correct: true
  - text: "Tuples are immutable, but lists are mutable."
    correct: true
  - text: "The last character of a string can be accessed with index `-1`."
    correct: true
  - text: "Copying a list with `new_list = old_list` creates a completely separate list in memory."
  - text: "The `extend` method adds each item of another list to the end of a list."
    correct: true
  - text: "Extracting a range of characters from a string, like `word[1:4]`, is called indexing."
feedback:
  general: "`new_list = old_list` makes `new_list` an alias for the same list object - to get an independent copy you must call the `copy` method. Extracting a range of characters with a colon, like `word[1:4]`, is called slicing, not indexing. Everything else listed is true: strings are immutable so `upper` builds a new string, tuples are immutable while lists are mutable, negative index `-1` reaches the last character, and `extend` appends every item of another list."
---

Select **all** statements that are true about Python strings and lists.
