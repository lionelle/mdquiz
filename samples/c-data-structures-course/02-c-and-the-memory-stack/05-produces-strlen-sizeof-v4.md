---
id: m02-produces-strlen-sizeof-v4
title: strlen against sizeof on a character array - variation 4
kind: fill_in_blank
points: 1
tags: [module-02, code-output]
blanks:
  a:
    answers: ["4"]
    match: exact
  b:
    answers: ["5"]
    match: exact
  c:
    answers: ["1"]
    match: exact
  d:
    answers: ["5"]
    match: exact
feedback:
  general: "The two functions answer different questions. `strlen` walks the array counting characters until it meets the null terminator `\\0`; `sizeof` reports how much memory was set aside, which was fixed at declaration and never changes. `\"code\"` is four characters plus the terminator, so it needs exactly 5 slots and the array was declared with exactly **5** - a snug fit with no spare room at all, which is why `strlen` gives 4 and `sizeof` gives 5. That one-byte difference is the terminator, and it is the reason a `char[5]` holds a 4-character string rather than a 5-character one. Writing `\\0` into index 1 moves the terminator right after the `c`, so `strlen` reports 1 while `sizeof` is still 5. Note that a string of length 1 is not an empty string: `o`, `d`, `e` are still in memory, unreachable. And because this array has no slack, there is nowhere to append anything - writing a longer string into it would run off the end, which C will let you do without a word of complaint."
---

```c
#include <stdio.h>
#include <string.h>

int main(void) {
    char a[5] = "code";
    printf("%zu %zu\n", strlen(a), sizeof(a));
    a[1] = '\0';
    printf("%zu %zu\n", strlen(a), sizeof(a));
    return 0;
}
```

The first line printed is {{a}} {{b}}

The second line printed is {{c}} {{d}}
