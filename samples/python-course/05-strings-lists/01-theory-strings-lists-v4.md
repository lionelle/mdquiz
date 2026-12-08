---
id: m05-theory-strings-lists-v4
title: Strings, lists, and mutability (concepts) - v4
kind: multiple_select
points: 1
tags: [module-05, theory]
choices:
  - text: "A string's contents cannot be changed after creation - any transformation creates a brand new string."
    correct: true
  - text: "Tuples cannot be modified after creation, unlike lists."
    correct: true
  - text: "In Python, string and list indices start counting from 0."
    correct: true
  - text: "Passing a list to a new variable name, like `b = a`, gives you a separate list unaffected by changes to `a`."
  - text: "The `insert` method places a new item at a specific position in a list."
    correct: true
  - text: "Selecting a range of items from a list, like `numbers[1:3]`, is called indexing."
feedback:
  general: "`b = a` makes `b` an alias for the same list object as `a`, so changes through either name affect both - to get a separate list you must call the `copy` method. Selecting a range of items with a colon, like `numbers[1:3]`, is called slicing, not indexing. Everything else listed is true: strings are immutable, tuples cannot be modified while lists can, string/list indices start at 0, and `insert` places a new item at a given position."
---

Select **all** statements that are true about Python strings and lists.
