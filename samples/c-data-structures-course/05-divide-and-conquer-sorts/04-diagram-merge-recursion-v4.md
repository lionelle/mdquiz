---
id: m05-diagram-merge-recursion-v4
title: Read the merge sort recursion tree - variation 4
kind: multiple_select
points: 1
tags: [module-05, diagram]
choices:
  - text: "The number of pieces doubles at each level while their size halves, so the total stays $n$."
    correct: true
  - text: "This tree has the same shape whether the input is sorted, reversed or random."
    correct: true
  - text: "Because there are 15 boxes in total, the algorithm does 15 merges' worth of work."
  - text: "Quick sort's tree takes on roughly this **shape** only when the pivots split their pieces close to evenly."
    correct: true
  - text: "Making the pieces smaller before stopping would reduce the total work."
feedback:
  general: "The doubling and the halving cancel, which is the single most important thing this picture shows: two pieces of $n/2$, four of $n/4$, eight of $n/8$ - every level totals $n$ elements, so every level costs $O(n)$ to merge. The shape is fixed because merge sort splits **positionally**, at the midpoint, never looking at the values; that is precisely why it has no bad case. Quick sort produces a tree of exactly this shape *when it is lucky* - a pivot that lands mid-piece splits the work in half, which is the balanced case that gives $O(n \\log n)$. When pivots land at an end the tree instead becomes a long thin chain of depth $n$, and that is the $O(n^2)$ case. Same algorithmic family, and the difference is entirely in whether the tree comes out bushy or stringy. The two false statements: counting boxes is not counting work, because the boxes are different sizes - the correct sum is $n$ per **level**, not one unit per box. (There are 15 boxes here, $1 + 2 + 4 + 8$, and they represent very different amounts of merging.) And stopping later does not save anything; in practice real implementations stop *earlier*, switching to insertion sort on small pieces, because recursion overhead outweighs the benefit once the pieces are tiny."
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
