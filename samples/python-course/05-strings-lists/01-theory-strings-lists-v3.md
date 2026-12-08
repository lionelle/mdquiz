---
id: m05-theory-strings-lists-v3
title: Strings, lists, and mutability (concepts) - v3
kind: multiple_select
points: 1
tags: [module-05, theory]
choices:
  - text: "Strings cannot be modified after they are created; operations like concatenation always produce a new string object."
    correct: true
  - text: "Lists can be modified in place, but strings cannot."
    correct: true
  - text: "Indexing a string with `0` accesses its first character."
    correct: true
  - text: "If `y = x` and `x` is a list, modifying `y` will NOT affect `x`."
  - text: "The `pop` method removes and returns the last item of a list by default."
    correct: true
  - text: "Accessing a single character of a string by its position, like `word[2]`, is called slicing."
feedback:
  general: "When `y = x` and `x` is a list, `y` is just another name for the same list object, so modifying `y` also changes what `x` sees - to avoid that you must make an independent copy. Accessing a single character by position, like `word[2]`, is called indexing; slicing extracts a range of characters. Everything else listed is true: strings are immutable so concatenation always builds a new object, lists are mutable, string indices start at 0, and `pop` removes and returns the last item by default."
---

Select **all** statements that are true about Python strings and lists.
