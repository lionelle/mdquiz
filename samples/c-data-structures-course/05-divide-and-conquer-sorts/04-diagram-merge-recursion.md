---
id: m05-diagram-merge-recursion
title: Read the merge sort recursion tree
kind: multiple_select
points: 1
tags: [module-05, diagram]
choices:
  - text: "Each level of the tree does $O(n)$ work in total, however many pieces that level is split into."
    correct: true
  - text: "The array is halved $\\log_2 n$ times before the pieces are single elements."
    correct: true
  - text: "Multiplying the work per level by the number of levels gives $O(n \\log n)$."
    correct: true
  - text: "The bottom level, where every piece holds a single element, is already sorted by definition."
    correct: true
  - text: "The tree gets deeper if the input is in a worse order."
feedback:
  general: "The recursion tree is the cleanest derivation of merge sort's runtime. Reading across any level: at the top one merge handles $n$ elements, at the next two merges handle $n/2$ each, then four handle $n/4$ - always $n$ elements in total per level, so $O(n)$ work per level regardless of how finely it has been cut. Reading down: each step halves the size, so you reach pieces of size 1 after $\\log_2 n$ halvings - for $n = 8$ that is 3 halvings, drawn here as 4 rows of boxes, since the starting row is not a halving. Multiply the two and you have $O(n \\log n)$. A single element cannot be out of order with itself, which is why the recursion bottoms out there. The false statement is the important one: the splitting is positional, always down the middle, and takes no account of the values - so the tree has exactly the same shape for sorted, reversed and random input. That is precisely why merge sort has no bad case, and where it differs from quick sort, whose partition *does* depend on the values."
---

```dot
digraph merge {
  node [shape=box, fontname="Helvetica", style=filled, fillcolor="#eef0ff"];
  edge [arrowsize=0.7];
  a [label="8 elements"];
  b1 [label="4"]; b2 [label="4"];
  c1 [label="2"]; c2 [label="2"]; c3 [label="2"]; c4 [label="2"];
  d1 [label="1"]; d2 [label="1"]; d3 [label="1"]; d4 [label="1"];
  d5 [label="1"]; d6 [label="1"]; d7 [label="1"]; d8 [label="1"];
  a -> b1; a -> b2;
  b1 -> c1; b1 -> c2; b2 -> c3; b2 -> c4;
  c1 -> d1; c1 -> d2; c2 -> d3; c2 -> d4;
  c3 -> d5; c3 -> d6; c4 -> d7; c4 -> d8;
}
```

The diagram shows merge sort splitting an array of 8 elements. Select **every** true statement.
