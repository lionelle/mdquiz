---
id: m09-diagram-fib-tree
title: Read the recursion tree for fib(5)
kind: multiple_select
points: 1
tags: [module-09, diagram]
choices:
  - text: "`fib(3)` appears twice, and `fib(2)` three times - the same work repeated."
    correct: true
  - text: "Memoization would compute each distinct value once and read the rest from a cache."
    correct: true
  - text: "Only one root-to-leaf path is on the call stack at a time, so the recursion uses $O(n)$ stack space even though it makes exponentially many calls."
    correct: true
  - text: "Removing the repetition changes the runtime from exponential to linear."
    correct: true
  - text: "The tree has $n^2$ nodes."
feedback:
  general: "The repetition is visible in the picture, and it is the whole diagnosis: `fib(3)` is computed from scratch twice and `fib(2)` three times, and every one of those recomputes everything beneath it. Memoization keeps a cache so the second `fib(3)` is a lookup rather than a subtree, collapsing the tree to a single path plus cache hits and turning $O(2^n)$ into $O(n)$. The space observation is worth separating from the time one: however many calls the tree contains, only one root-to-leaf path is on the stack at any moment, so stack usage is $O(n)$, not exponential. The node count is **not** $n^2$ - it grows like $2^n$, which is why `fib(50)` by plain recursion is hopeless while `fib(50)` by either DP method is instant."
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
