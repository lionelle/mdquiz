---
id: m03-ordering-compilation-stages-v4
title: Put the compilation stages in order - variation 4
kind: ordering
points: 1
tags: [module-03, theory]
items:
  - "Takes hello.c and produces expanded source, with headers pasted in and macros replaced"
  - "Takes the expanded source and produces assembly text for this processor"
  - "Takes the assembly text and produces object bytes of machine code"
  - "Takes object files plus libraries and produces the finished executable"
feedback:
  general: "Described by what they consume, the four stages chain together with no gaps: each one's output is the next one's input, which is what fixes the order. The preprocessor is purely textual - it does not understand C, it pastes and substitutes - so the compiler proper never sees an `#include` line, only the many thousands of lines that line expanded into. The compiler translates that C into assembly, which is still text and still readable. The assembler turns it into machine-code bytes. And the linker is the only stage that looks at more than one file at a time: it takes every object plus the libraries and resolves the references each object left dangling. Knowing which stage consumes what is the fastest way to place an error. A missing semicolon is a **compiler** error, because the compiler is the first stage that parses C. 'undefined reference to printf' is a **linker** error, because only the linker tries to find where `printf` actually lives - the code compiled perfectly well, and the problem is a missing library rather than bad syntax."
---

Put the four stages of compiling a C program into the order they run.
