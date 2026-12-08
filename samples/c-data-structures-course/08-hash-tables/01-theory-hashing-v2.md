---
id: m08-theory-hashing-v2
title: What a hash table trades away - variation 2
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "Finding the minimum key in a hash table requires examining every entry."
    correct: true
  - text: "A hash table can answer 'is this exact key present?' quickly, but not 'what keys fall between 10 and 20?'"
    correct: true
  - text: "Two keys landing in the same bucket means one of them will be overwritten."
  - text: "The hash function must be run on lookup as well as on insert."
    correct: true
  - text: "A hash table with $n$ items always uses exactly $n$ buckets."
feedback:
  general: "Everything a hash table is bad at follows from one design decision: it deliberately **scatters** keys, so any question that depends on order is unanswerable without a full scan. Finding the minimum, listing keys in order, or asking for a range are all $O(n)$ operations on a hash table and $O(\\log n)$ or better on a BST - which is exactly the trade you are making when you choose one. The hash must run on lookup too, and on the same key it must produce the same bucket, or the item could never be found again. The two false statements are worth separating. A collision does **not** overwrite anything: chaining hangs both keys in the same bucket and the lookup compares full keys down the chain, so a collision costs time and never correctness. And the bucket count is independent of the item count - that ratio is the **load factor**, deliberately kept below 1 by resizing, so a table holding 6 items might have 8 or 16 buckets. With chaining it can even exceed 1, since a bucket can hold any number of keys."
---

Select **every** true statement.
