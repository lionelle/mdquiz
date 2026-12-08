---
id: m02-which-frame-diagram-v3
title: Which diagram shows the stack at that moment? - variation 3
kind: multiple_choice
points: 1
tags: [module-02, diagram]
choices:
  - file: parts/m02-09-fr-v3-a.md
  - file: parts/m02-09-fr-v3-b.md
    correct: true
  - file: parts/m02-09-fr-v3-c.md
feedback:
  general: "Two things have to be right: where the variables live, and what they hold. `area` gets its **own frame** pushed on top of `main`'s, holding both parameters and its local `a` - so the diagram that puts everything into a single `main` frame is wrong about the structure. The interesting distinction is between the other two, and it is about **timing**. Execution is paused at the `return`, which means `area` has computed 15 but has not returned yet - so nothing has been assigned to `total`. Its slot exists, because the declaration reserved space on entry to `main`, but the value has not arrived: that is why the correct diagram shows `total` as unset. The diagram showing `total` as 15 is what the stack looks like one step *later*, after the return value has been copied back and `area`'s frame has been popped - at which point the `area` frame it also draws would no longer be there. A return is two separate events, and a diagram has to pick one of them. Note that `w` and `h` are copies: reassigning them inside `area` would leave `width` and `height` untouched."
---

```c
int area(int w, int h) {
    int a = w * h;
    return a;               /* <-- execution is here */
}

int main(void) {
    int width = 5, height = 3;
    int total = area(width, height);
    return 0;
}
```

Which diagram shows the stack at the moment marked, just before `area` returns?
