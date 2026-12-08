---
id: m09-diagram-fib-tree-v2
title: Read the recursion tree for fib(5) - variation 2
kind: multiple_select
points: 1
tags: [module-09, diagram]
choices:
  - text: "The leaves are all `fib(1)` and `fib(0)`, and the answer is essentially the number of `fib(1)` leaves."
    correct: true
  - text: "The two subtrees under `fib(5)` are different sizes, because `fib(3)` is a smaller problem than `fib(4)`."
    correct: true
  - text: "Adding 1 to $n$ roughly **multiplies** the number of nodes, rather than adding to it."
    correct: true
  - text: "The tree would be the same size if the recursion were `fib(n-1) + fib(n-1)`."
  - text: "Caching would remove the repeated subtrees but leave the depth unchanged."
    correct: true
feedback:
  general: "The leaf observation is the neatest thing about this tree: every branch bottoms out at `fib(1)` or `fib(0)`, contributing 1 or 0, so the recursion is doing nothing but adding up a pile of 1s - and the answer, 5, is exactly the number of `fib(1)` leaves. All that structure produces no arithmetic you could not have done by counting. The lopsidedness matters too: the `fib(n-2)` branch bottoms out one level sooner than the `fib(n-1)` branch, so the tree is not a full binary tree and its node count grows like $\\varphi^n \\approx 1.618^n$ rather than $2^n$ - which is why $O(2^n)$ is a valid but loose bound. If the recurrence really were `fib(n-1) + fib(n-1)` the tree would be perfectly balanced and genuinely $2^n$, so the false statement is off by a real factor. Caching collapses the repeated subtrees into single lookups but does not shorten the longest path, so the depth stays $n$ and the stack space stays $O(n)$ - memoization fixes the time, not the depth."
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
