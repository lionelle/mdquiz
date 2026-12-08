---
id: m02-produces-memory-sizes-table-v2
title: Complete the stack allocation table - variation 2
kind: fill_in_blank
points: 1
tags: [module-02, theory]
blanks:
  a:
    answers: ["1"]
    match: exact
  b:
    answers: ["8"]
    match: exact
  c:
    answers: ["4"]
    match: exact
  d:
    answers: ["24"]
    match: exact
  e:
    answers: ["40"]
    match: exact
  f:
    answers: ["20"]
    match: exact
feedback:
  general: "A declaration reserves space according to its type, and an array multiplies that by its length. On a typical 64-bit system a `char` is 8 bits (1 byte), a `short` 16 bits (2), an `int` 32 bits (4), and both `long` and `double` are 64 bits (8). So `char initial` is 1 and `int count` is 4. The arrays are just repetition: `short year[4]` is 4 x 2 = 8, `long ids[3]` is 3 x 8 = 24, `double temps[5]` is 5 x 8 = 40, and `char name[20]` is 20 x 1 = 20. Two things to carry forward. An array is one **contiguous** block, not four separate variables, which is exactly why indexing is fast - the address of element `i` is a fixed offset from the start, computable with a multiply and an add. And `char name[20]` holds at most a **19**-character string, because one of those 20 bytes has to be the null terminator."
---

Each declaration below reserves space on the stack. Fill in how many **bytes** each one takes on a typical 64-bit system.

Recall that a `char` is 8 bits, a `short` 16, an `int` 32, and a `long` and a `double` are 64 bits each. Eight bits make one byte.

| Declaration | Bytes reserved |
| :-- | :-- |
| `char initial;` | {{a}} |
| `short year[4];` | {{b}} |
| `int count;` | {{c}} |
| `long ids[3];` | {{d}} |
| `double temps[5];` | {{e}} |
| `char name[20];` | {{f}} |
