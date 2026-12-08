---
id: m03-ordering-compilation-stages
title: Put the compilation stages in order
kind: ordering
points: 1
tags: [module-03, theory]
items:
  - "Preprocess: strip comments, paste in #include files, expand #define macros"
  - "Compile: translate the expanded C into assembly for this processor"
  - "Assemble: turn the assembly into an object file of machine code"
  - "Link: resolve references between objects and libraries into an executable"
feedback:
  general: "Four stages, and each `gcc` option stops after one of them: `-E` after preprocessing, `-S` after compilation, `-c` after assembly, and no option at all runs the lot and links. The order matters because each stage consumes what the last produced - the compiler never sees your `#include` lines, only the text the preprocessor pasted in, and the linker never sees C at all, only object files. That is also why an error's stage tells you where to look: 'undefined reference to main' comes from the **linker**, so the code compiled fine and the problem is a missing definition rather than a syntax error. And it is why object files enable partial rebuilds: change one source file and only that file needs re-assembling before the link."
---

Put the four stages of compiling a C program into the order they run.
