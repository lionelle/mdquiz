---
id: m08-which-hash-is-better-v3
title: Which hash function is doing its job? - variation 3
kind: multiple_choice
points: 1
tags: [module-08, diagram]
choices:
  - file: parts/m08-08-h-v3-b.md
  - file: parts/m08-08-h-v3-c.md
  - file: parts/m08-08-h-v3-a.md
    correct: true
feedback:
  general: "All three tables hold the same six keys in six buckets, so the load factor is exactly 1.0 in every case - identical, and completely uninformative about which hash is working. The distribution is what matters. The healthy table achieves a **perfect** hash for this key set: six keys, six buckets, one key each, so every lookup hashes once and compares once. That is the best a hash table can do, and it is worth noticing that a load factor of 1.0 is perfectly fine when the spread is this good - the number people quote as a resize threshold is about protecting against *uneven* distribution, not about 1.0 being intrinsically bad. The table with all six keys chained in one bucket is the failure mode: five empty buckets, one six-node list, $O(n)$ lookups. The table with chains of two and three is the mediocre middle - functional, measurably slower, and the shape a partially bad hash produces. The tell is always the same: **long chains beside empty buckets** means the hash is not spreading, whatever the load factor says."
---

Three hash tables hold the same six keys in six buckets, using different hash functions.

Load factor is identical in all three, so ignore it: which hash function is **spreading the keys** best?
