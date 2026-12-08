---
id: m09-diagram-fib-tree-v3
title: Read the recursion tree for fib(5) - variation 3
kind: multiple_select
points: 1
tags: [module-09, diagram]
choices:
  - text: "There are only 6 **distinct** subproblems here - `fib(0)` through `fib(5)` - yet the tree has far more nodes than that."
    correct: true
  - text: "With memoization, the first `fib(3)` computes a subtree and the second is a single cache read."
    correct: true
  - text: "The tree has $n^2$ nodes."
  - text: "Tabulation would compute the same six values without building any tree at all."
    correct: true
  - text: "The repeated subtrees are identical in shape as well as in value."
    correct: true
feedback:
  general: "The gap between **6 distinct subproblems** and a tree of fifteen nodes is the entire diagnosis, and stating it that way makes the fix obvious: there is nothing to compute that has not already been computed, so all the work beyond the first six evaluations is pure repetition. Memoization exploits this directly - the first `fib(3)` expands into a subtree, and the second finds the answer waiting in the cache and returns in one step, which is why the two repeated subtrees vanish. They are identical in shape as well as value, which is what makes the caching sound: `fib(3)` depends only on its argument, so the same input always yields the same result and there is no context to get wrong. Tabulation reaches the same six values from the other end, filling a table forwards with a loop and never building a tree at all. The false statement is worth being precise about: the node count grows like $\\varphi^n \\approx 1.618^n$, which is exponential, not $n^2$. A quadratic tree would be perfectly manageable at $n = 50$; this one is not."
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
