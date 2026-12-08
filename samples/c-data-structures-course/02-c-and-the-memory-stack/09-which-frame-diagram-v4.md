---
id: m02-which-frame-diagram-v4
title: Which diagram shows the stack at that moment? - variation 4
kind: multiple_choice
points: 1
tags: [module-02, diagram]
choices:
  - file: parts/m02-09-fr-v4-a.md
  - file: parts/m02-09-fr-v4-b.md
  - file: parts/m02-09-fr-v4-c.md
    correct: true
feedback:
  general: "Recursion is not a special mechanism - it is the ordinary stack, used repeatedly. `countdown(2)` calls `countdown(1)`, which calls `countdown(0)`, and **none of them has returned yet** at the moment marked. So there are three `countdown` frames stacked on top of `main`, each with its own `n`: 0 at the top, then 1, then 2 underneath. The diagram showing a single frame is the most common wrong picture, and it is worth naming what it assumes - that a recursive call reuses the same storage. It does not. Each call pushes a fresh frame, which is exactly why every level can hold a different `n` without the levels interfering, and exactly why deep recursion runs out of stack. The diagram with three frames all reading `n = 0` gets the structure right and the data wrong: it treats `n` as though there were one shared variable that the calls kept updating, when in fact each frame captured its own copy on the way in. `main`'s `r` has no value yet - the innermost call is only just about to return, and the three returns still have to unwind before anything is assigned."
---

```c
int countdown(int n) {
    if (n == 0) {
        return 0;           /* <-- execution is here */
    }
    return countdown(n - 1);
}

int main(void) {
    int r = countdown(2);
    return 0;
}
```

Which diagram shows the stack at the moment marked, when the innermost call is about to return?
