---
id: m07-theory-bst-costs-v3
title: Why a BST search is fast, and when it is not - variation 3
kind: multiple_select
points: 1
tags: [module-07, theory]
choices:
  - text: "On a balanced BST, insert and delete are $O(\\log n)$ as well as search."
    correct: true
  - text: "A failed search costs about the same as a successful one at the same depth."
    correct: true
  - text: "A BST keeps its values in sorted order in **memory**, the way a sorted array does."
  - text: "Finding the smallest value means walking left until there is no left child."
    correct: true
feedback:
  general: "Insert and delete both begin with a search - you have to find where the value goes, or where it is - so on a balanced tree they inherit the same $O(\\log n)$ bound, with only constant extra pointer work afterwards (delete is fiddlier because a node with two children has to be replaced by its in-order successor, but that is still one walk down). A failed search is worth understanding: it costs a full path to the point where a NULL child ends it, so looking for something that is not there is no cheaper than finding something that is - which matters if your workload is mostly misses. The smallest value is always found by going left as far as possible, since the invariant says everything smaller is on the left; the largest is the mirror image. The false statement is about **memory**, and the distinction is important. A BST's values are sorted *logically* - an in-order traversal produces them in order - but the nodes themselves are separate `malloc`ed allocations scattered around the heap. A sorted array holds them contiguously, which is what allows binary search by index arithmetic and gives it much better cache behavior. The tree buys cheap insertion by giving that up."
---

Select **every** true statement.
