---
id: m09-find-error-lookup
title: Find the error - wrong lookup key
kind: multiple_select
points: 1
tags: [module-09, debugging]
choices:
  - text: "Line 1"
  - text: "Line 2"
  - text: "Line 4"
    correct: true
  - text: "Line 5"
  - text: "Line 7"
feedback:
  general: "`cart[value]` raises a `NameError` because `value` was never defined. Iterating with `for item in cart` walks over the dictionary's keys, so `item` is the name to use for the lookup - line 4 should read `cart[item]`."
---

This program should print `3`, but it crashes. Select **every** line that must be changed to fix it.

```
1  def total_price(cart: dict[str, int]) -> int:
2      total = 0
3      for item in cart:
4          total = total + cart[value]
5      return total
6
7  print(total_price({"pen": 2, "pencil": 1}))
```
