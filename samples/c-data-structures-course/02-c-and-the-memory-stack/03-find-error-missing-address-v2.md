---
id: m02-find-error-missing-address-v2
title: Find the error - a function that changes nothing - variation 2
kind: multiple_select
points: 1
tags: [module-02, debugging]
choices:
  - text: "Line 9"
  - text: "Line 4"
    correct: true
  - text: "Line 11"
  - text: "Line 5"
    correct: true
  - text: "Line 10"
    correct: true
feedback:
  general: "Nothing here is a typo - the program does exactly what it says, which is the problem. `bonus` is handed a *copy* of `score`, adds 5 to the copy, and then its frame is popped, so `main`'s `score` never changes. Fixing it means changing three lines together, which is why all three are marked: line 4 must take a pointer (`void bonus(int *score)`), line 5 must work through it (`*score = *score + 5;`), and line 10 must pass the address (`bonus(&score);`). Change only one or two and it will not compile - which is a small mercy, because the compiler catches a half-done fix even though it never catches the original bug. Line 9 declares `main`'s own `score` and line 11 prints it; both are correct as written. An alternative fix is to *return* the new value and assign it (`score = bonus(score);`), often the better design, and worth noticing that the pointer version is a choice rather than a requirement."
---

This program should print `85`, but it prints `80`.

Select **every** line that must be changed to fix it, using the pointer approach.

```c
 1  #include <stdio.h>
 2
 3  /* Should raise the score by 5 points. */
 4  void bonus(int score) {
 5      score = score + 5;
 6  }
 7
 8  int main(void) {
 9      int score = 80;
10      bonus(score);
11      printf("%d\n", score);
12      return 0;
13  }
```
