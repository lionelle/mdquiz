---
id: m02-produces-memory-sizes-table-v3
title: Complete the stack allocation table - variation 3
kind: fill_in_blank
points: 1
tags: [module-02, theory]
blanks:
  a:
    answers: ["8"]
    match: exact
  b:
    answers: ["24"]
    match: exact
  c:
    answers: ["14"]
    match: exact
  d:
    answers: ["1"]
    match: exact
  e:
    answers: ["96"]
    match: exact
  f:
    answers: ["8"]
    match: exact
feedback:
  general: "A declaration reserves space according to its type, and an array multiplies that by its length. On a typical 64-bit system a `char` is 8 bits (1 byte), a `short` 16 bits (2), an `int` 32 bits (4), and both `long` and `double` are 64 bits (8). So `double average` is 8, `char letter` is 1, and `long counter` is 8. The arrays: `int grid[6]` is 6 x 4 = 24, `short flags[7]` is 7 x 2 = 14, and `double history[12]` is 12 x 8 = 96. That last one is the one to notice. Ninety-six bytes is a perfectly ordinary local array, but the same reasoning says `double big[1000000]` would ask the stack for eight megabytes - more than the stack usually has - and the program would crash on entry to the function rather than at any line you could point at. Large arrays belong on the **heap**, which is exactly where Module 03 goes next."
---

Each declaration below reserves space on the stack. Fill in how many **bytes** each one takes on a typical 64-bit system.

Recall that a `char` is 8 bits, a `short` 16, an `int` 32, and a `long` and a `double` are 64 bits each. Eight bits make one byte.

| Declaration | Bytes reserved |
| :-- | :-- |
| `double average;` | {{a}} |
| `int grid[6];` | {{b}} |
| `short flags[7];` | {{c}} |
| `char letter;` | {{d}} |
| `double history[12];` | {{e}} |
| `long counter;` | {{f}} |
