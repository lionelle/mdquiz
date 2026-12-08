---
id: m02-produces-memory-sizes-table-v4
title: Complete the stack allocation table - variation 4
kind: fill_in_blank
points: 1
tags: [module-02, theory]
blanks:
  a:
    answers: ["1"]
    match: exact
  b:
    answers: ["2"]
    match: exact
  c:
    answers: ["8"]
    match: exact
  d:
    answers: ["8"]
    match: exact
  e:
    answers: ["24"]
    match: exact
  f:
    answers: ["20"]
    match: exact
feedback:
  general: "A declaration reserves space according to its type, and an array multiplies that by its length: `char c` is 1, `short s` is 2, `int values[6]` is 6 x 4 = 24, and `char buffer[20]` is 20 x 1 = 20. The two pointers are the interesting rows. **Every pointer is 8 bytes on a 64-bit system, whatever it points at** - `int *p` and `double *q` are both 8, and a `char *` would be 8 as well. A pointer stores an *address*, and an address is the same size regardless of what is parked at it, so there is no such thing as a \"small\" pointer to a small type. This trips people up in two places. First, `sizeof(p)` is 8 while `sizeof(*p)` is 4 - the pointer and the thing it points at are different sizes and different questions. Second, once an array is passed into a function the parameter is a pointer, so `sizeof` there gives 8 rather than 24, which is why every array function has to be told its length separately."
---

Each declaration below reserves space on the stack. Fill in how many **bytes** each one takes on a typical 64-bit system.

Recall that a `char` is 8 bits, a `short` 16, an `int` 32, and a `long` and a `double` are 64 bits each. Eight bits make one byte. A **pointer** holds a memory address, and on a 64-bit system an address is 64 bits wide.

| Declaration | Bytes reserved |
| :-- | :-- |
| `char c;` | {{a}} |
| `short s;` | {{b}} |
| `int *p;` | {{c}} |
| `double *q;` | {{d}} |
| `int values[6];` | {{e}} |
| `char buffer[20];` | {{f}} |
