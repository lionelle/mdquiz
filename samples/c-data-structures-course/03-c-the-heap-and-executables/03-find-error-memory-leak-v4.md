---
id: m03-find-error-memory-leak-v4
title: Find the error - the pointer that gets lost - variation 4
kind: multiple_select
points: 1
tags: [module-03, debugging]
choices:
  - text: "The block is reused on each pass, so only one block ends up leaked."
  - text: "`line` going out of scope at the end of each pass releases its block."
  - text: "This program leaks 1000 separate blocks."
    correct: true
  - text: "Adding `free(line);` at the end of the loop body fixes it."
    correct: true
  - text: "The leak grows with the loop count, so a longer-running version would eventually exhaust memory."
    correct: true
feedback:
  general: "The `malloc` is *inside* the loop, so it runs 1000 times and reserves 1000 separate 256-byte blocks - roughly a quarter of a megabyte. Each pass overwrites `line` with a fresh address, abandoning the previous one exactly as an ordinary reassignment would, so every block but the last becomes unreachable the moment the next pass begins, and the last one is abandoned when the loop ends. The fix is a single `free(line);` as the final statement of the loop body, which pairs each allocation with its release on the same pass. The two false statements are the two hopeful ones. Nothing is reused: `malloc` hands back a *new* block each call and has no idea the previous one is finished with. And `line` going out of scope destroys the **pointer**, not the block - which is the whole problem, since the pointer was the only way to reach it. This shape is worth recognizing because it scales badly in the way that matters: a loop that runs 1000 times leaks a little and still finishes, while the same code in a server handling requests forever will consume all available memory and be killed. Note the program itself reports nothing wrong - correct output, exit status 0."
---

```c
 1  #include <stdio.h>
 2  #include <stdlib.h>
 3
 4  int main(void) {
 5      for (int i = 0; i < 1000; i++) {
 6          char *line = malloc(256);
 7          line[0] = (char)('a' + i % 26);
 8          printf("%c", line[0]);
 9      }
10      printf("\n");
11      return 0;
12  }
```

Select **every** true statement about this program.
