---
id: m12-theory-efficiency
title: Efficiency & Big-O (concepts)
kind: multiple_select
points: 1
tags: [module-12, theory]
choices:
  - text: "Big-O notation measures the number of computational steps an algorithm takes, assuming each step takes roughly the same amount of time."
    correct: true
  - text: "Wall-clock time is a better way to compare two algorithms than counting computational steps, since it reflects what a user actually experiences."
  - text: "Binary search requires the input list to already be sorted; it does not work correctly on an unsorted list."
    correct: true
  - text: "Knowing the exact values of the constants used in the formal definition of big-O is, by itself, enough to classify an algorithm's runtime family."
  - text: "Big-O notation describes how an algorithm's runtime grows as the input size $n$ gets large, not the exact runtime for one specific input."
    correct: true
feedback:
  general: "We measure runtime as an abstract count of computational steps (assumed roughly equal) rather than wall-clock time, since wall-clock time depends on hardware and coding style we don't control. Binary search only works on sorted input - that's what lets it safely discard half the remaining elements at each step. Big-O describes the growth family as $n$ gets large; the specific constants in its formal definition aren't, on their own, enough to classify that family."
---

Select **all** statements that are true about algorithmic efficiency and Big-O notation.
