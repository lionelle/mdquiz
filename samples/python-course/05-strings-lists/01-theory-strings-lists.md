---
id: m05-theory-strings-lists
title: Strings, lists, and mutability (concepts)
kind: multiple_select
points: 1
tags: [module-05, theory]
choices:
  - text: "Strings are immutable: any operation that appears to change a string actually builds a brand new string."
    correct: true
  - text: "Lists are mutable, but tuples are not."
    correct: true
  - text: "The first character of a string is at index 0."
    correct: true
  - text: "Assigning a list to a new variable (`b = a`) makes an independent copy of the list."
  - text: "The `append` method adds an item to the end of a list."
    correct: true
  - text: "Accessing a single character out of a string is called slicing."
feedback:
  general: "`b = a` makes `b` an alias for the same list object as `a` - to get an independent copy you must call the `copy` method. Accessing a single character is called indexing; slicing extracts a range of characters. Everything else listed is true: strings are immutable, lists are mutable, tuples are immutable, string indices start at 0, and `append` adds to the end of a list."
---

Select **all** statements that are true about Python strings and lists.
