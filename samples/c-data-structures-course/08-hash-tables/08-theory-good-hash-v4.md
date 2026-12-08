---
id: m08-theory-good-hash-v4
title: What makes a hash function good - variation 4
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "It should place similar keys in nearby buckets so related data stays together."
  - text: "Changing one character of a key should change the bucket unpredictably."
    correct: true
  - text: "It must be **deterministic**: the same key always produces the same bucket."
    correct: true
  - text: "The result has to be reduced modulo the bucket count before it can index the array."
    correct: true
  - text: "It should be cheap, since it runs on every insert, lookup and delete."
    correct: true
feedback:
  general: "A hash function has one job: turn a key into a well-distributed index, quickly and repeatably. Determinism is non-negotiable - a key that hashed to bucket 7 on insert must hash to bucket 7 on lookup, or the item is simply lost - and it is the only property that affects **correctness** rather than speed. The rest are about performance. A small change in the key producing an unrelated bucket is what keeps `user001` and `user002` apart, and real key sets are full of such near-duplicates. The modulo step is what turns a large hash value into a legal array index, and it is also why resizing forces a full rehash: change `num_buckets` and every key's index moves. Cheapness matters because the hash is on the critical path of every single operation. The false statement inverts the goal, and it is worth being explicit about why: **clustering is the enemy**. Putting similar keys in nearby buckets sounds tidy and is precisely the behavior that piles sequential or anagram-heavy data into a handful of long chains - the failure mode of the sum-of-characters hash."
---

Select **every** true statement about hash functions and how a table uses them.
