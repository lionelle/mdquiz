---
id: m03-theory-headers-and-objects-v3
title: Header files, object files and linking - variation 3
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "Compiling with `-c` produces an object file without attempting to link."
    correct: true
  - text: "Machine code produced for x86 will run unchanged on an ARM processor."
  - text: "A `.c` file that includes a header still needs the matching `.o` linked in to get the actual code."
    correct: true
  - text: "Splitting a program across several `.c` files can shorten rebuilds, because only changed files are recompiled."
    correct: true
  - text: "Because the linker runs last, a syntax error in one file is reported by the linker."
feedback:
  general: "The separation between declaration and definition is what multi-file C is built on, and the `.o` you still have to link in after including the header is where students most often get stuck. Including `stats.h` tells the compiler that `mean()` exists and what it looks like, which is enough to compile a call to it - but the header contains no code, so the actual body has to arrive at link time from `stats.o`. Forget it on the command line and you get 'undefined reference to mean', with a program that compiled without a single complaint. `-c` is the option that stops after assembly and leaves you that `.o`, and having those objects on disk is exactly what makes partial rebuilds possible: touch one file, recompile one file, relink. The two false statements are about where things happen. Machine code is generated for a **specific instruction set**, so an x86 binary is meaningless to an ARM processor - the same C source recompiles fine, but the compiled output does not travel. And a syntax error is caught by the **compiler**, long before the linker is invoked; the linker never sees C source at all, only object files. Matching the error to its stage is the quickest way to know whether you are looking for a typo or a missing file."
---

Select **every** true statement.
