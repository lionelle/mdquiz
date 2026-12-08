---
id: m08-theory-hashing-v4
title: What a hash table trades away - variation 4
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "With chaining, the load factor can exceed 1 without breaking anything."
    correct: true
  - text: "A hash table's worst-case lookup is $O(n)$, which happens when every key collides."
    correct: true
  - text: "Collisions are avoidable if you choose a good enough hash function."
  - text: "Two different keys hashing to the same bucket is a **collision**; the same key hashing to two buckets is a **bug**."
    correct: true
  - text: "Iterating a hash table yields the keys in the order they were inserted."
feedback:
  general: "Collisions are not a defect to be engineered away - they are a mathematical certainty, and the idea that a good enough hash function avoids them is the one to reject firmly. There are vastly more possible keys than buckets, so by the pigeonhole principle some keys must share a bucket no matter how clever the hash is. A good hash makes collisions **rare and evenly spread**; it cannot make them impossible. What a hash *must* do is be deterministic: the same key hashing to two different buckets is not a collision but an outright bug, and the item becomes unfindable. The load factor exceeding 1 is fine with chaining, since a bucket holds a list of any length - it just means the average chain is longer than one and lookups are slowing down, which is why implementations resize before it gets there. (Open addressing is different: it stores at most one item per slot, so a load factor of 1 means completely full.) And insertion order is not preserved: hashing scatters keys by design, so iteration comes out in bucket order, which is effectively arbitrary."
---

Select **every** true statement.
