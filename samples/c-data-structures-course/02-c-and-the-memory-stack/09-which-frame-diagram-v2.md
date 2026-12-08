---
id: m02-which-frame-diagram-v2
title: Which diagram shows the stack at that moment? - variation 2
kind: multiple_choice
points: 1
tags: [module-02, diagram]
choices:
  - file: parts/m02-09-fr-v2-a.md
  - file: parts/m02-09-fr-v2-b.md
    correct: true
  - file: parts/m02-09-fr-v2-c.md
feedback:
  general: "Two things have to be right: where the variables live, and what they hold. `triple` gets its **own frame** pushed on top of `main`'s, holding its parameter `n` and its local `result` - so the diagram that puts everything in one frame is wrong about the structure. C passes by value, so `n` is a *copy* of `value`: tripling it inside the function has no effect on `main`'s `value`, which is still 4 at this moment. That makes the diagram showing `n` as 12 and `value` as 12 wrong about the data, and it is the more instructive error - it is what you would draw if you believed the parameter and the argument were the same variable. The correct picture has `n` at 4 and `result` at 12 in `triple`'s frame, with `value` still 4 below. `main`'s `value` only becomes 12 later, when the returned value is assigned to it, and by then `triple`'s frame has already been popped."
---

```c
int triple(int n) {
    int result = n * 3;
    return result;          /* <-- execution is here */
}

int main(void) {
    int value = 4;
    value = triple(value);
    return 0;
}
```

Which diagram shows the stack at the moment marked, just before `triple` returns?
