---
id: m08-which-hash-is-better
title: Which hash function is doing its job?
kind: multiple_choice
points: 1
tags: [module-08, diagram]
choices:
  - file: parts/m08-08-h-a.md
    correct: true
  - file: parts/m08-08-h-b.md
feedback:
  general: "Both tables hold the same six keys in the same eight buckets, so the load factor is identical at 0.75 - which is exactly why load factor alone does not tell you whether a hash is any good. What differs is the **distribution**. The healthy table spreads the keys across six different buckets, so almost every lookup hashes once and compares once: that is the $O(1)$ average case. The other funnels all six into bucket 2, producing a single chain six nodes long while seven buckets sit empty. Lookup there means hashing, landing in bucket 2, and then walking a linked list - $O(n)$, with the memory overhead of a hash table and none of the speed. That single-chain table is what a hash like sum-of-characters produces on similar keys, and it is the failure mode worth recognizing by sight: **a table is unhealthy when the chains are long and the array is mostly empty**, regardless of how full it is overall."
---

Two hash tables hold the same six keys in eight buckets, using different hash functions.

Which one is behaving the way a hash table should?
