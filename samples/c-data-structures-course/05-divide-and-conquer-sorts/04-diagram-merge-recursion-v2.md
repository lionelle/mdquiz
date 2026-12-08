---
id: m05-diagram-merge-recursion-v2
title: Read the merge sort recursion tree - variation 2
kind: multiple_select
points: 1
tags: [module-05, diagram]
choices:
  - text: "The tree gets deeper if the input arrives in a worse order."
  - text: "Doubling the input from 8 to 16 elements adds exactly one level to the tree."
    correct: true
  - text: "Every level of this tree does 16 elements' worth of merging, however many pieces it is cut into."
    correct: true
  - text: "Drawn all the way down to single elements, this tree would end in 16 leaves - one per element."
    correct: true
  - text: "Each level does half as much work as the level above it, since the pieces are half the size."
feedback:
  general: "This is the whole $O(n \\log n)$ argument in one picture, and the two directions are worth reading separately. **Across** any level: one merge of 16, or two merges of 8, or four of 4 - always 16 elements in total, so the work per level is $O(n)$ no matter how finely it has been cut. That is why a level does **not** do half the work of the level above it, and that is the most common misreading: the pieces do halve, but there are twice as many of them, so the two effects cancel exactly. **Down** the tree: each step halves the size, so you reach single elements after $\\log_2 16 = 4$ halvings. Multiply $O(n)$ per level by $\\log n$ levels and you have $O(n \\log n)$. Doubling $n$ adds precisely one level, which is what makes the growth so gentle - going from 16 to 32 elements adds one more pass over the data, not double the work. Carried all the way down to single elements the tree would end in $n$ leaves, one per element - though the picture here stops at pieces of size 2, so it shows only 8. And the tree does not get deeper on worse input, for the reason that defines merge sort: the splitting is **positional**, always down the middle, and never looks at the values, so the tree has exactly the same shape for sorted, reversed and random input. That is why merge sort has no bad case."
---

```dot
digraph merge {
  node [shape=box, fontname="Helvetica", style=filled, fillcolor="#eef0ff"];
  edge [arrowsize=0.7];
  a [label="16 elements"];
  b1 [label="8"]; b2 [label="8"];
  c1 [label="4"]; c2 [label="4"]; c3 [label="4"]; c4 [label="4"];
  d1 [label="2"]; d2 [label="2"]; d3 [label="2"]; d4 [label="2"];
  d5 [label="2"]; d6 [label="2"]; d7 [label="2"]; d8 [label="2"];
  a -> b1; a -> b2;
  b1 -> c1; b1 -> c2; b2 -> c3; b2 -> c4;
  c1 -> d1; c1 -> d2; c2 -> d3; c2 -> d4;
  c3 -> d5; c3 -> d6; c4 -> d7; c4 -> d8;
}
```

The diagram shows merge sort splitting an array of 16 elements, drawn down to pieces of size 2. Select **every** true statement.
