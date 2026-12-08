---
id: m07-theory-bst-costs-v2
title: Why a BST search is fast, and when it is not - variation 2
kind: multiple_select
points: 1
tags: [module-07, theory]
choices:
  - text: "A BST's search cost is governed by its **height**, not by its node count directly."
    correct: true
  - text: "Inserting values in random order tends to produce a reasonably balanced tree."
    correct: true
  - text: "Inserting in **descending** order also produces a degenerate chain, just leaning the other way."
    correct: true
  - text: "A tree with $n$ nodes always has height about $\\log_2 n$."
feedback:
  general: "Height is the quantity that matters, and saying so precisely is the point: a search makes one comparison per level, so the cost is the height, and the height is only $\\log_2 n$ **if** the tree is balanced. That is a condition, not a guarantee, and it is not one a plain BST always meets - the height of an $n$-node tree can be anything from $\\log_2 n$ up to $n-1$, and which one you get depends entirely on the order the values arrived in. Descending input is as bad as ascending: 50, 40, 30, 20, 10 sends every value left and produces a chain leaning the other way, with the same $O(n)$ search. Random insertion order is the reassuring case - it gives an expected height of about $1.39 \\log_2 n$, close enough to balanced that a plain BST performs well in practice on unsorted data. The trouble is that real data is very often *already sorted* or nearly so, which is precisely the input that destroys a plain BST, and precisely why self-balancing variants such as AVL and red-black trees exist."
---

Select **every** true statement.
