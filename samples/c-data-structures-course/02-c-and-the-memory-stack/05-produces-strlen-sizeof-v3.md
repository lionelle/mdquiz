---
id: m02-produces-strlen-sizeof-v3
title: strlen against sizeof on a character array - variation 3
kind: fill_in_blank
points: 1
tags: [module-02, code-output]
blanks:
  a:
    answers: ["7"]
    match: exact
  b:
    answers: ["10"]
    match: exact
  c:
    answers: ["4"]
    match: exact
  d:
    answers: ["10"]
    match: exact
feedback:
  general: "The two functions answer different questions. `strlen` walks the array counting characters until it meets the null terminator `\\0`; `sizeof` reports how much memory was set aside, which was fixed at declaration and never changes. `\"compile\"` is seven characters plus the terminator, so it needs 8 slots - the array was declared with **10**, leaving two spare bytes, so `sizeof` reports 10 while `strlen` reports 7. Writing `\\0` into index 4 moves the terminator, so `strlen` now stops after `comp` and reports 4, while `sizeof` is unchanged at 10. Worth noticing how differently the two cost: `sizeof` is resolved by the **compiler** and costs nothing at run time, whereas `strlen` has to walk the string every single time you call it. That is why putting `strlen(s)` in a loop condition quietly turns an $O(n)$ loop into an $O(n^2)$ one - a mistake you will meet again in Module 04."
---

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char a[10] = "compile";
    printf("%zu %zu\n", strlen(a), sizeof(a));
    a[4] = '\0';
    printf("%zu %zu\n", strlen(a), sizeof(a));
    return 0;
}
```

The first line printed is {{a}} {{b}}

The second line printed is {{c}} {{d}}
