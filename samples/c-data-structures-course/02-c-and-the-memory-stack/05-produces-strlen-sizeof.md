---
id: m02-produces-strlen-sizeof
title: strlen against sizeof on a character array
kind: fill_in_blank
points: 1
tags: [module-02, code-output]
blanks:
  a:
    answers: ["6"]
    match: exact
  b:
    answers: ["7"]
    match: exact
  c:
    answers: ["3"]
    match: exact
  d:
    answers: ["7"]
    match: exact
feedback:
  general: "The two functions answer different questions. `strlen` walks the array counting characters until it meets the null terminator `\\0`; `sizeof` reports how much memory was set aside, which was fixed at declaration and never changes. `\"island\"` is six characters plus the terminator, so the array needs 7 slots and `strlen` reports 6. Writing `\\0` into index 3 does not shrink the array - the seven bytes are still there and `sizeof` is still 7 - but it moves the terminator, so `strlen` now stops after `isl` and reports 3. The characters `a`, `n`, `d` are still sitting in memory; nothing can see them any more."
---

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char a[7] = "island";
    printf("%zu %zu\n", strlen(a), sizeof(a));
    a[3] = '\0';
    printf("%zu %zu\n", strlen(a), sizeof(a));
    return 0;
}
```

The first line printed is {{a}} {{b}}

The second line printed is {{c}} {{d}}
