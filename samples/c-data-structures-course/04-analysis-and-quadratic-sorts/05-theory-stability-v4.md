---
id: m04-theory-stability-v4
title: Stability and in-place sorting - variation 4
kind: multiple_select
points: 1
tags: [module-04, theory]
choices:
  - text: "A sort that copies the array into a second array of the same size is not in-place."
    correct: true
  - text: "Selection sort makes $O(n)$ swaps, far fewer than bubble sort typically does."
    correct: true
  - text: "Whether a sort is stable can be worked out by reading the algorithm, without running it."
    correct: true
  - text: "Because selection sort makes fewer swaps, it is stable."
  - text: "Insertion sort needs a second array to hold the sorted portion."
feedback:
  general: "Selection sort's one genuine advantage is the swap count: one swap per pass, so $O(n)$ swaps in total, while bubble sort may swap on nearly every comparison and is $O(n^2)$ in swaps as well as comparisons. If a swap is expensive - large records being moved rather than integers - that can matter more than the comparison count they share. But fewer swaps is exactly *why* it is unstable, not evidence that it is stable: each of those few swaps moves an element a long way, and a long move is what jumps one equal value over another. That is the trap in concluding that fewer swaps must mean stability, and it is a real inference people make. Stability is a property you can determine by reading the code, because it follows from whether the algorithm ever exchanges elements that compare equal - you do not need a test case, though one is a good check. In-place means no meaningful extra memory beyond the array, so a sort that allocates a second full-size array is not in-place (merge sort, in Module 05, is the example). Insertion sort does **not** need one: its sorted portion is a prefix of the same array, built by shifting elements right within it, which is precisely what makes it in-place."
---

Select **every** true statement.
