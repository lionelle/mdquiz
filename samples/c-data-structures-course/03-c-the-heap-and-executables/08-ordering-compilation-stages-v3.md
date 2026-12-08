---
id: m03-ordering-compilation-stages-v3
title: Put the compilation stages in order - variation 3
kind: ordering
points: 1
tags: [module-03, theory]
items:
  - "hello.c - the source you wrote"
  - "hello.s - assembly for this processor"
  - "hello.o - an object file of machine code, with references still unresolved"
  - "hello - the linked executable"
feedback:
  general: "Following the **files** rather than the stage names is often the clearest way to see what a compiler does, because each stage's output is the next stage's input and you can look at every one of them. `hello.c` is your text. The preprocessor runs first, stripping comments, replacing macros and pasting in every `#include` - but its output is not normally written to disk, so the first file you actually see is the assembly. `hello.s` is assembly, human-readable text specific to this processor. `hello.o` is machine code, but not yet runnable: it still contains **unresolved references** to things defined elsewhere, such as `printf`. Only the link stage fixes those up and produces `hello`, which the OS can load and run. Two consequences worth carrying. An object file cannot be run on its own, no matter how complete the code in it looks. And because the `.o` is a real artifact on disk, changing one source file means re-making only that one object before relinking, rather than rebuilding the whole program."
---

Put these files in the order the build produces them, starting from the source you wrote.
