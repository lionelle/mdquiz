---
id: m04-theory-stability-v2
title: Stability and in-place sorting - variation 2
kind: multiple_select
points: 1
tags: [module-04, theory]
choices:
  - text: "Stability only matters when the array contains duplicate keys."
    correct: true
  - text: "Selection sort is unstable because it moves an element a long distance in a single swap."
    correct: true
  - text: "An unstable sort produces an incorrectly sorted array."
  - text: "All three quadratic sorts in this module are in-place."
    correct: true
  - text: "Making a sort stable always makes it slower by at least a factor of $n$."
feedback:
  general: "Stability is entirely about ties, so on an array of distinct values every sort behaves identically in this respect and the property is invisible - it only becomes observable when two records compare equal. Selection sort loses it for a specific, mechanical reason: it swaps a far-away minimum into place, and that long-distance swap can lift one element clean over an equal one, reversing their original order. Bubble and insertion avoid this because they only ever exchange *strictly* out-of-order neighbors. All three are in-place, meaning they need no meaningful extra memory beyond the array itself. The two false statements matter. An unstable sort is still **correct** - the array comes out properly ordered - it simply makes no promise about which of two equal records comes first, which is why the failure only shows up when you sort by one field after another and find the earlier ordering scrambled. And stability is not something you pay for by the factor of $n$: insertion and bubble are stable already, at no cost, and merge sort is stable too. It is a property of how the algorithm moves things, not a feature bolted on afterwards."
---

Select **every** true statement.
