---
id: m01-theory-c-vs-python-v2
title: C compared to the language you already know - variation 2
kind: multiple_select
points: 1
tags: [module-01, theory]
choices:
  - text: "Indentation decides which statements belong to a loop body, exactly as it does in Python."
  - text: "`#include <stdio.h>` is handled by the preprocessor, before compilation proper begins."
    correct: true
  - text: "A C program can be run straight from its source file, without a separate compile step."
  - text: "The compiler will not stop you writing `int x = 3.9;` - it converts the value and `x` ends up as `3`."
    correct: true
  - text: "A simple statement ends with a semicolon, and leaving one off is a compile error rather than a style warning."
    correct: true
feedback:
  general: "Three of these are the habits you have to unlearn. C does not care about indentation at all - **braces** decide what belongs to a loop or an `if`, and you could write the whole program on one line. Indent anyway, for the humans. And there is no way to run C source directly the way `python hello.py` runs Python: the source has to be compiled into an executable first (`gcc -Wall hello.c -o hello`), and it is that executable you run. The three true statements: `#include` is a **preprocessor** directive, resolved by pasting the header's contents in before the compiler proper ever sees your file. Assigning `3.9` to an `int` is a silent narrowing conversion - the fractional part is discarded, giving `3`, and `-Wall` does not warn about it, which is exactly why it bites people. And the semicolon is a real terminator in C's grammar, not punctuation the compiler can guess at, so omitting one is an error."
---

Select **every** statement that is true of C.
