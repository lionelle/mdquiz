---
id: m08-theory-hashing-v3
title: What a hash table trades away - variation 3
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "Because hashing is $O(1)$, a hash table is the right choice for every lookup problem."
  - text: "A lookup that lands in an empty bucket fails in one step, without any key comparison."
    correct: true
  - text: "The bucket index is normally computed as the hash value modulo the number of buckets."
    correct: true
  - text: "A hash table needs an equality test on keys as well as a hash function."
    correct: true
  - text: "Hashing the key gives you the value directly, with no comparison needed."
feedback:
  general: "The mechanism is worth stating precisely, because two of these statements turn on it. Hashing a key gives you a **bucket index**, not the value - `index = hash(key) % num_buckets` - and landing in a bucket only narrows the search to the keys that share it. You then have to compare full keys down the chain to find the one you want, which is why a hash table needs **both** a hash function and an equality test, and why hashing a key does not hand you the value with no comparison at all. The empty-bucket case is the one exception and the best possible outcome: no chain means the key is definitely absent, established in a single step with no comparisons at all. Reaching for a hash table on every lookup problem is the over-generalization to resist. $O(1)$ is an **average** that assumes a good hash and a controlled load factor, it says nothing about the constant factor, and it only applies to exact-match lookup. If you need sorted iteration, range queries, or a guaranteed worst case, a balanced BST is the better structure even though its lookup is $O(\\log n)$ on paper."
---

Select **every** true statement.
