---
id: m02-produces-memory-sizes-table
title: Complete the stack allocation table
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
    answers: ["4"]
    match: exact
  d:
    answers: ["8"]
    match: exact
  e:
    answers: ["8"]
    match: exact
  f:
    answers: ["40"]
    match: exact
feedback:
  general: "A declaration reserves space according to its type, and the compiler has to know the type in order to know how much - that is the practical reason C makes you declare it. On a typical 64-bit system a `char` is 8 bits (1 byte), a `short` 16 bits (2), an `int` 32 bits (4), and both `long` and `double` are 64 bits (8). An array multiplies: `int scores[10]` is ten ints back to back, 10 x 4 = 40 bytes in one contiguous block, which is exactly why indexing is fast - the address of element `i` is a fixed offset from the start."
---

Each declaration below reserves space on the stack. Fill in how many **bytes** each one takes on a typical 64-bit system.

Recall from Module 01 that a `char` is 8 bits, a `short` 16, an `int` 32, and a `long` and a `double` are 64 bits each. Eight bits make one byte.

| Declaration | Bytes reserved |
| :-- | :-- |
| `char grade;` | {{a}} |
| `short year;` | {{b}} |
| `int count;` | {{c}} |
| `long total;` | {{d}} |
| `double average;` | {{e}} |
| `int scores[10];` | {{f}} |
