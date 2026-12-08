---
id: m08-theory-good-hash-v3
title: What makes a hash function good - variation 3
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "An expensive hash can cost more than the collisions it saves you from."
    correct: true
  - text: "Hashing `user001`, `user002` and `user003` to three unrelated buckets is the desired behavior."
    correct: true
  - text: "A hash function that always returns 0 is still **correct**, just catastrophically slow."
    correct: true
  - text: "A good hash function guarantees that no two keys ever collide."
  - text: "The hash value itself is the bucket index, so no further arithmetic is needed."
feedback:
  general: "The always-returns-0 hash is the one worth sitting with, because it separates correctness from performance cleanly. A hash that always returns 0 satisfies every *requirement*: it is deterministic, so a key always lands where it was put, and lookups still find everything by walking the chain. The table works perfectly and is $O(n)$ for everything - a linked list wearing a hash table's costume. That is why 'the tests pass' tells you nothing about whether a hash is any good. Spreading near-identical keys apart is exactly what you want, since real key sets are full of them, and this is precisely where sum-of-characters fails. Cost matters because the hash runs on every insert and every lookup, so a cryptographically strong hash is usually the wrong tool for a lookup table. The two false statements: collisions are **unavoidable** by the pigeonhole principle, since there are more possible keys than buckets - a good hash makes them rare and evenly spread, not impossible. And the hash value is typically a large integer that must be reduced with `% num_buckets` before it names a bucket at all."
---

Select **every** true statement.
