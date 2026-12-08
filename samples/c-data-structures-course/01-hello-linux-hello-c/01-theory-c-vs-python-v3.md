---
id: m01-theory-c-vs-python-v3
title: C compared to the language you already know - variation 3
kind: multiple_select
points: 1
tags: [module-01, theory]
choices:
  - text: "C strings are a built-in type with a length you can read directly off the value."
  - text: "Dividing two `int` values discards the fractional part, so `7 / 2` evaluates to `3`."
    correct: true
  - text: "`printf` checks at run time that its arguments match its format string, and reports a mismatch."
  - text: "A function must be declared before it is used - either defined earlier in the file, or introduced by a prototype."
    correct: true
  - text: "`gcc -Wall hello.c -o hello` produces a file named `hello`, which you then run with `./hello`."
    correct: true
feedback:
  general: "Integer division is one of the most common sources of a wrong answer in this course: both operands are `int`, so the result is an `int`, and `7 / 2` is `3` rather than `3.5`. Nothing is rounded - the fraction is simply dropped. Declaration order is real too: the compiler reads your file top to bottom, and on a current gcc calling a function it has not seen yet is a hard **error** (`implicit declaration of function`), not a warning. That is why prototypes and header files exist. And `-o hello` is what names the output; without it you get `a.out`. The two false statements are both Python habits. A C string is not a type at all - it is a `char` array ending in a `\\0`, with no length stored anywhere, which is why you call `strlen` and why it has to walk the whole string to answer. And `printf` is an ordinary function receiving a variable argument list: it **believes** the format string. Passing an `int` where `%s` was promised is undefined behavior, typically a crash. `-Wall` catches many of these at compile time, which is the only reason they are survivable."
---

Select **every** statement that is true of C.
