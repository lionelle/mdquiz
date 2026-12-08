---
id: m02-find-error-missing-address
title: Find the error - a function that changes nothing
kind: multiple_select
points: 1
tags: [module-02, debugging]
choices:
  - text: "Line 3"
    correct: true
  - text: "Line 4"
    correct: true
  - text: "Line 9"
    correct: true
  - text: "Line 10"
  - text: "Line 11"
feedback:
  general: "Nothing here is a typo - the program does exactly what it says, which is the problem. `add_tax` is handed a *copy* of `price`, multiplies the copy, and then its frame is popped, so `main`'s `price` never changes. Fixing it means changing three lines together, which is why all three are marked: line 3 must take a pointer (`void add_tax(double *price)`), line 4 must work through it (`*price = *price * 1.08;`), and line 9 must pass the address (`add_tax(&price);`). Change only one or two and it will not compile. Line 10 and line 11 are correct as written. An alternative fix is to *return* the new value and assign it - often the better design, and worth noticing that the pointer version is a choice rather than a requirement."
---

This program should print `108.00`, but it prints `100.00`.

Select **every** line that must be changed to fix it, using the pointer approach.

```c
 1  #include <stdio.h>
 2
 3  void add_tax(double price) {
 4      price = price * 1.08;
 5  }
 6
 7  int main(void) {
 8      double price = 100.0;
 9      add_tax(price);
10      printf("%.2f\n", price);
11      return 0;
12  }
```
