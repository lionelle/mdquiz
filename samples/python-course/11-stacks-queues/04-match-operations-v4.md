---
id: m11-match-operations-v4
title: Match operations to their meaning
kind: matching
points: 1
tags: [module-11, vocabulary]
pairs:
  - left: "list.append(item)"
    right: "Acts as push(item) when a Python list is used as a stack"
  - left: "list.pop()"
    right: "Acts as pop() when a Python list is used as a stack; removes and returns the last item"
  - left: "list.pop(0)"
    right: "Acts as dequeue() when a Python list is used as a queue; removes and returns the first item"
  - left: "list.insert(0, item)"
    right: "Adds item to the front of a Python list, shifting every other item over"
  - left: "len(a_list)"
    right: "Returns the number of items currently in the list"
distractors: ["Removes and returns a randomly chosen item from the list", "Sorts the list in place from smallest to largest"]
feedback:
  general: "Python's `list` can model a stack directly with `append()`/`pop()` — both O(1) since they only touch the end. Using it as a queue with `pop(0)` or `insert(0, item)` works, but both are O(n): every remaining item has to shift over one position."
---

Match each Python `list` operation to what it does.
