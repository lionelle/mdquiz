---
id: m08-theory-good-hash-v2
title: What makes a hash function good - variation 2
kind: multiple_select
points: 1
tags: [module-08, theory]
choices:
  - text: "Summing a string's character codes is a poor hash, because every anagram collides."
    correct: true
  - text: "The course's djb2-style hash multiplies a running total by 33 and adds each character."
    correct: true
  - text: "Multiplying by an odd constant on each character makes position matter, so `abc` and `cba` differ."
    correct: true
  - text: "A hash function should produce a different bucket for the same key on each call, to spread load."
feedback:
  general: "Sum-of-characters is the standard example of a hash that looks reasonable and is not: addition is commutative, so `cat`, `act` and `tac` all produce the same number and land in the same bucket. Real key sets are full of anagrams and near-anagrams, so this collapses in exactly the situation you care about. The fix is to make **position** matter, which is what multiplying the running total by a constant on each step achieves: the first character gets multiplied repeatedly and the last barely at all, so reordering the characters changes the result. That is the shape of the djb2-style hash this course uses, running `hash = hash * 33 + c` over the string. The odd multiplier matters too - an even one would keep pushing zeros into the low bits, and it is the low bits that `% num_buckets` looks at when the table size is a power of two. The false statement is the fatal one: a hash **must** be deterministic. A key that hashed to bucket 7 on insert has to hash to bucket 7 on lookup, or the item is unfindable and the table is broken."
---

Select **every** true statement.
