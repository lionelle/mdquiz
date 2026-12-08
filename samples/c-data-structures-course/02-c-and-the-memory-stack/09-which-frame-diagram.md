---
id: m02-which-frame-diagram
title: Which diagram shows the stack at that moment?
kind: multiple_choice
points: 1
tags: [module-02, diagram]
choices:
  - file: parts/m02-09-fr-a.md
    correct: true
  - file: parts/m02-09-fr-b.md
  - file: parts/m02-09-fr-c.md
feedback:
  general: "Two things have to be right: where the variables live, and what they hold. `double_it` gets its **own frame** pushed on top of `main`'s, holding its parameter `n` and its local `result` - so the diagram that puts everything into a single frame is wrong about the structure. C passes by value, so `n` is a *copy* of `value`: doubling `n` inside the function has no effect on `main`'s `value`, which is still 10 at this moment. That makes the diagram showing `main`'s `value` as 20 wrong about the data, and it is the more instructive error - it is what you would draw if you believed the parameter and the argument were the same variable. `main`'s `value` only becomes 20 later, when the returned 20 is assigned to it, and by then `double_it`'s frame has already been popped."
---

```c
int double_it(int n) {
    int result = n * 2;
    return result;          /* <-- execution is here */
}

int main(void) {
    int value = 10;
    value = double_it(value);
    return 0;
}
```

Which diagram shows the stack at the moment marked, just before `double_it` returns?
