---
id: m03-ordering-compilation-stages-v2
title: Put the compilation stages in order - variation 2
kind: ordering
points: 1
tags: [module-03, theory]
items:
  - "Preprocess with `gcc -E`, expanding every #include and #define"
  - "Compile with `gcc -S`, producing assembly for this processor"
  - "Assemble with `gcc -c`, producing an object file"
  - "Link with plain `gcc`, resolving references into an executable"
feedback:
  general: "Each `gcc` option stops the build after one stage, and the options run in the same order the stages do: `-E` after preprocessing, `-S` after compilation, `-c` after assembly, and no stage option at all runs the lot and links. That is a useful thing to know rather than a piece of trivia - when something goes wrong you can stop the build one stage earlier and look at what that stage produced. `gcc -E hello.c` is how you see what your macros actually expanded to, which settles most `#define` arguments in seconds. The order matters because each stage consumes what the last produced: the compiler never sees your `#include` lines, only the text the preprocessor pasted in, and the linker never sees C at all, only object files. That is also why an error's stage tells you where to look - 'undefined reference to main' comes from the **linker**, so the code compiled fine and the problem is a missing definition rather than a syntax error."
---

Put the four stages of compiling a C program into the order they run.
