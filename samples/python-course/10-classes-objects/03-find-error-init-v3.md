---
id: m10-find-error-init-v3
title: Find the error - missing self
kind: multiple_select
points: 1
tags: [module-10, debugging]
choices:
  - text: "Line 2"
  - text: "Line 3"
  - text: "Line 4"
    correct: true
  - text: "Line 6"
  - text: "Line 7"
feedback:
  general: "Line 4 assigns to the local parameter `balance` instead of the object's attribute, so `self.balance` is never created. Line 7 then crashes trying to read `self.balance`, which does not exist. Changing line 4 to `self.balance = balance` fixes it."
---

This program should print `150.0`, but it crashes when run. Select **every** line that must be changed to fix it.

```
1  class BankAccount:
2      def __init__(self, owner: str, balance: float) -> None:
3          self.owner = owner
4          balance = balance
5
6      def deposit(self, amount: float) -> None:
7          self.balance += amount
8
9  acct = BankAccount("Ana", 100.0)
10 acct.deposit(50.0)
11 print(acct.balance)
```
