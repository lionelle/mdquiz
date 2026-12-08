---
id: m02-find-error-missing-address-v3
title: Find the error - a function that changes nothing - variation 3
kind: multiple_select
points: 1
tags: [module-02, debugging]
choices:
  - text: "Line 6"
    correct: true
  - text: "Line 10"
  - text: "Line 12"
  - text: "Line 5"
    correct: true
  - text: "Line 11"
    correct: true
feedback:
  general: "Nothing here is a typo - the program does exactly what it says, which is the problem. `halve` is handed a *copy* of `amount`, divides the copy by two, and then its frame is popped, so `main`'s `amount` never changes. Fixing it means changing three lines together, which is why all three are marked: line 5 must take a pointer (`void halve(double *amount)`), line 6 must work through it (`*amount = *amount / 2.0;`), and line 11 must pass the address (`halve(&amount);`). Change only one or two and it will not compile. Line 10 declares `main`'s own `amount` and line 12 prints it; both are correct as written. Note that the two variables named `amount` are genuinely different variables that merely share a name - the one in `halve` lives in `halve`'s frame and disappears with it. Reusing the name is legal and common, and it is part of why this bug reads as though it should work."
---

This program should print `25.00`, but it prints `50.00`.

Select **every** line that must be changed to fix it, using the pointer approach.

```c
 1  #include <stdio.h>
 2
 3  /* halve(amount) should divide the caller's amount by two,
 4     so that main prints 25.00 rather than 50.00. */
 5  void halve(double amount) {
 6      amount = amount / 2.0;
 7  }
 8
 9  int main(void) {
10      double amount = 50.0;
11      halve(amount);
12      printf("%.2f\n", amount);
13      return 0;
14  }
```
