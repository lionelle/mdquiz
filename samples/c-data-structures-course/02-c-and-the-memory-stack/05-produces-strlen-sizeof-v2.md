---
id: m02-produces-strlen-sizeof-v2
title: strlen against sizeof on a character array - variation 2
kind: fill_in_blank
points: 1
tags: [module-02, code-output]
blanks:
  a:
    answers: ["6"]
    match: exact
  b:
    answers: ["8"]
    match: exact
  c:
    answers: ["3"]
    match: exact
  d:
    answers: ["8"]
    match: exact
feedback:
  general: "The two functions answer different questions. `strlen` walks the array counting characters until it meets the null terminator `\\0`; `sizeof` reports how much memory was set aside, which was fixed at declaration and never changes. `\"sunset\"` is six characters plus the terminator, so it needs 7 slots - but the array was declared with **8**, so there is one spare byte and `sizeof` reports 8 while `strlen` reports 6. That gap between the two numbers is the normal state of affairs for a buffer, and noticing it is the point: an array's size is a promise about capacity, not a statement about content. Writing `\\0` into index 3 does not shrink the array - the eight bytes are still there and `sizeof` is still 8 - but it moves the terminator, so `strlen` now stops after `sun` and reports 3. The characters `s`, `e`, `t` are still sitting in memory; nothing can see them any more."
---

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char a[8] = "sunset";
    printf("%zu %zu\n", strlen(a), sizeof(a));
    a[3] = '\0';
    printf("%zu %zu\n", strlen(a), sizeof(a));
    return 0;
}
```

The first line printed is {{a}} {{b}}

The second line printed is {{c}} {{d}}
