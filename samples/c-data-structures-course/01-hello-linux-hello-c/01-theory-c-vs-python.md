---
id: m01-theory-c-vs-python
title: C compared to the language you already know
kind: multiple_select
points: 1
tags: [module-01, theory]
choices:
  - text: "You do not write a call to `main()` to get the program started - execution begins there automatically - whereas a Python script that defines a `main()` has to call it itself."
    correct: true
  - text: "A variable's type is fixed at the point it is declared and cannot change for the rest of that variable's life."
    correct: true
  - text: "`main()` returns `0` to signal that the program finished successfully."
    correct: true
  - text: "`printf` is part of the core C language, so it works without including anything."
  - text: "Two functions in a C program may share a name as long as their parameter lists differ."
feedback:
  general: "C assumes `main` is the entry point and will refuse to link a program without one. Python makes no such assumption - it needs no `main` at all, and a script that chooses to define one has to call it itself, which is the `if __name__ == '__main__':` line you have seen at the bottom of Python files. Types are fixed at declaration - that is what \"strongly typed\" buys you here. And `main` returns an `int` by convention: `0` for success, non-zero for a failure. The two false statements: C's core language is deliberately small and printing lives in a library, so `printf` needs `#include <stdio.h>`; and C has no function overloading at all - a function name must be unique across every file in the program, regardless of its parameters."
---

Select **every** statement that is true of C.
