---
id: m05-diagram-merge-recursion-v3
title: Read the merge sort recursion tree - variation 3
kind: multiple_select
points: 1
tags: [module-05, diagram]
choices:
  - text: "The splitting step is where merge sort does its real work."
  - text: "Sorting happens on the way back **up** the tree, as pieces are merged."
    correct: true
  - text: "The bottom row, where each piece holds one element, is already sorted by definition."
    correct: true
  - text: "For an array of $n$ elements the tree has about $\\log_2 n + 1$ rows of boxes."
    correct: true
  - text: "A piece of size 1 still requires one comparison to confirm it is sorted."
feedback:
  general: "The direction of travel is the thing to get right. Going **down**, merge sort does almost nothing - it computes a midpoint and calls itself twice. All the intelligence is in the **combine** step, so the array actually becomes sorted on the way back up, as pairs of sorted runs are merged into longer sorted runs. That is why the splitting step is **not** where merge sort does its real work, and it is exactly the opposite of quick sort, which does its work partitioning on the way down and nothing on the way back. The recursion bottoms out at single elements because a single element cannot be out of order with itself - no comparison is needed to establish that, so a piece of size 1 does not cost one either. Counting rows: each row halves the size, so you need $\\log_2 n$ halvings to get from $n$ down to 1, and the number of *rows of boxes* is one more than that because the starting row is not itself a halving. For the 8 elements drawn here: 3 halvings, 4 rows. Being able to move between 'levels of recursion' and 'rows in the picture' without an off-by-one is most of what this diagram is for."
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
