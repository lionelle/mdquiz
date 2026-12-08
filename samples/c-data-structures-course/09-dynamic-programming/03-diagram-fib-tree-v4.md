---
id: m09-diagram-fib-tree-v4
title: Read the recursion tree for fib(5) - variation 4
kind: multiple_select
points: 1
tags: [module-09, diagram]
choices:
  - text: "Because the tree has exponentially many nodes, the recursion also uses exponential stack space."
  - text: "The deepest path in this tree is the one that keeps taking the $n-1$ branch."
    correct: true
  - text: "`fib(2)` appears three times, and each occurrence rebuilds the same two children."
    correct: true
  - text: "Only one root-to-leaf path is on the call stack at any moment, so stack space is $O(n)$."
    correct: true
  - text: "Removing the repetition changes the runtime from exponential to linear."
    correct: true
feedback:
  general: "Exponentially many nodes does **not** mean exponential stack space - that is the important false one, and separating time from space is the point of this variation. The tree describes **every call that will ever be made**, spread over the whole run - it is not a snapshot of memory. At any single moment the recursion has descended one path and only that path's frames are on the stack, so stack usage is the tree's **depth**, which is $n$, not its node count, which is exponential. That is why plain recursive `fib(50)` does not crash with a stack overflow; it simply never finishes. The deepest path is the one that always takes the $n-1$ branch, since $n-2$ bottoms out sooner - which is also why the tree is lopsided and its true growth rate is $\\varphi^n$ rather than $2^n$. The repetition is visible directly: `fib(2)` occurs three times and each occurrence rebuilds the same two leaf children from scratch, having learned nothing from the previous two. Caching those results collapses every repeat to a lookup and turns exponential time into linear."
---

```dot
digraph fib {
  node [shape=circle, fontname="Helvetica", fixedsize=true, width=0.55];
  edge [arrowsize=0.6];
  f5 [label="fib(5)"];
  a4 [label="fib(4)"]; a3 [label="fib(3)"];
  b3 [label="fib(3)"]; b2 [label="fib(2)"];
  c2 [label="fib(2)"]; c1 [label="fib(1)"];
  d2 [label="fib(2)"]; d1 [label="fib(1)"];
  e1 [label="fib(1)"]; e0 [label="fib(0)"];
  g1 [label="fib(1)"]; g0 [label="fib(0)"];
  h1 [label="fib(1)"]; h0 [label="fib(0)"];
  f5 -> a4; f5 -> a3;
  a4 -> b3; a4 -> b2;
  a3 -> c2; a3 -> c1;
  b3 -> d2; b3 -> d1;
  b2 -> e1; b2 -> e0;
  c2 -> g1; c2 -> g0;
  d2 -> h1; d2 -> h0;
}
```

Select **every** true statement.
