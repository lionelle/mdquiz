---
id: m03-theory-headers-and-objects-v2
title: Header files, object files and linking - variation 2
kind: multiple_select
points: 1
tags: [module-03, theory]
choices:
  - text: "A header should contain the function *definitions*, so every file that includes it gets the code."
  - text: "`#include \"myheader.h\"` searches the current directory first, while `#include <stdio.h>` searches the system directories."
    correct: true
  - text: "An include guard stops a header being pasted in twice within the same translation unit."
    correct: true
  - text: "'undefined reference to `foo`' is a linker error, meaning `foo` was declared but never defined."
    correct: true
  - text: "The preprocessor understands C syntax, which is how it knows where a macro may safely be substituted."
feedback:
  general: "The quote-versus-angle-bracket distinction is small but practical: `\"...\"` looks in your project first and then falls back to the system paths, while `<...>` goes straight to the system paths. Use quotes for your own headers and angle brackets for the standard library. Include guards matter because `#include` is a *textual paste* - if two headers both include a third, its contents arrive twice and every type definition is a duplicate. The `#ifndef`/`#define`/`#endif` wrapper makes the second paste empty. And 'undefined reference' is the classic **linker** message: the compiler was happy because a prototype promised the function existed, and only at link time did anyone go looking for the body and fail to find it - usually a `.c` file left off the command line. The two false statements are worth separating. A header holds **declarations**, not definitions: put a function body in a header and every file that includes it defines the same symbol, so the linker sees duplicates and refuses. And the preprocessor understands **no C at all** - it is pure text substitution, which is exactly why an unparenthesised macro like `#define HALF(x) x / 2` expands into something that reassociates and gives the wrong answer."
---

Select **every** true statement.
