---
id: m08-theory-good-hash
title: What makes a hash function good
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "It should spread keys evenly across all buckets."
    correct: true
  - text: "Keys that differ only slightly should land in unrelated buckets."
    correct: true
  - text: "It must return the same bucket every time for the same key."
    correct: true
  - text: "It should be cheap to compute, since it runs on every lookup."
    correct: true
  - text: "It should place similar keys in nearby buckets so related data stays together."
feedback:
  general: "A hash function has one job: turn a key into a well-distributed index, quickly and repeatably. Determinism is non-negotiable - a key that hashed to bucket 7 on insert must hash to bucket 7 on lookup, or the item is simply lost. Even spread is what keeps chains short and lookups $O(1)$. Speed matters because the hash runs on every single operation, so an expensive hash can cost more than the collisions it avoids. The false statement inverts the goal: clustering similar keys is exactly what you do **not** want, because real data is full of near-identical keys - `user001`, `user002`, `user003` - and a hash that keeps them together piles them into one bucket. This is the flaw in the sum-of-characters hash, which sends every anagram to the same place."
---

Select **every** property a good hash function should have.
