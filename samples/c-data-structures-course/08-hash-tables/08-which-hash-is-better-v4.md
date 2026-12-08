---
id: m08-which-hash-is-better-v4
title: Which hash function is doing the worst job? - variation 4
kind: multiple_choice
points: 1
tags: [module-08, diagram]
choices:
  - file: parts/m08-08-h-v4-b.md
  - file: parts/m08-08-h-v4-c.md
  - file: parts/m08-08-h-v4-a.md
    correct: true
feedback:
  general: "Read the question carefully - this one asks for the **worst** table, not the best. All three hold the same five keys in eight buckets, a load factor of 0.625 in every case, so once again the load factor is identical and tells you nothing. The worst is the table that funnels all five keys into a single bucket: seven buckets sit empty while every lookup hashes, lands in bucket 2, and then walks a five-node linked list. That is $O(n)$ - the hash table has degenerated into a linked list with an unused array bolted on, which is strictly worse than just using a list. The best of the three spreads all five keys into separate buckets, so every lookup is one hash and one comparison. The remaining table, with chains of two and three, sits between them: slower than the spread, considerably better than the single chain. It is worth being able to rank these rather than only spotting the extremes, because a real hash rarely fails completely - it usually just clusters, and the symptom is a handful of long chains beside a lot of empty space."
---

Three hash tables hold the same five keys in eight buckets, using different hash functions.

Which one is behaving **worst**?
