---
id: m08-which-hash-is-better-v2
title: Which hash function is doing its job? - variation 2
kind: multiple_choice
points: 1
tags: [module-08, diagram]
choices:
  - file: parts/m08-08-h-v2-a.md
    correct: true
  - file: parts/m08-08-h-v2-b.md
  - file: parts/m08-08-h-v2-c.md
feedback:
  general: "All three tables hold the same six keys in the same eight buckets, so the load factor is identical at 0.75 - which is exactly why load factor alone tells you nothing about whether a hash is any good. What differs is the **distribution**. The healthy table puts each key in its own bucket, so every lookup hashes once and compares once: the $O(1)$ average case. The table with all six keys in a single chain is the disaster - lookup means hashing, landing in one bucket, then walking a six-node linked list, which is $O(n)$ with the memory overhead of a hash table and none of the speed. The table with two chains of three is the interesting middle case, and it is worth naming rather than dismissing: it is three times better than the single chain and three times worse than the spread, so it is not *correct* or *incorrect* but simply mediocre. That is what a partially bad hash looks like in practice - not total collapse, just chains that are longer than they should be. The tell is always the same: **a table is unhealthy when the chains are long and the array is mostly empty**, regardless of how full it is overall."
---

Three hash tables hold the same six keys in eight buckets, using different hash functions.

Which one is behaving the way a hash table should?
