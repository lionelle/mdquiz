---
id: m04-which-sort-is-this-v3
title: Which sort produced this state? - variation 3
kind: matching
points: 1
tags: [module-04, code-reading]
pairs:
  - left: "8 15 27 | 50 33 41"
    right: "Selection sort - the prefix holds the smallest values, already in final position"
  - left: "8 27 15 33 | 41 50"
    right: "Bubble sort - the largest values have bubbled to the end and are final"
  - left: "8 27 33 50 | 15 41"
    right: "Insertion sort - the prefix is sorted but not yet final; 15 and 41 still have to move into it"
distractors: ["Merge sort - the array is split into sorted halves", "The array is already fully sorted"]
feedback:
  general: "Each of these three sorts leaves a different signature partway through, and the signature is more diagnostic than the values. **Selection** builds a prefix of values in their **final** positions - it repeatedly takes the smallest of what remains, so everything left of the boundary is finished. **Bubble** does the mirror image, building a finished **suffix**: each pass carries the largest remaining value right, so after two passes the last two are guaranteed while `8 27 15 33` in front is still unsorted. **Insertion** is the one people misread - its prefix is sorted but *not* final, because values still on the right get inserted back into it. Here 15 belongs at the very front of `8 27 33 50`, which will push three elements along. That is the tell worth learning: if the prefix is sorted but the smallest remaining value on the right is smaller than something already in the prefix, it cannot be selection sort. All three snapshots start with 8 - the smallest value - so the first element tells you nothing, and it is the *rest* of the structure that identifies the algorithm. The two unused options describe things that are not happening: merge sort would show two independently sorted runs about to be combined, and none of these arrays is fully sorted."
---

The array `33 8 27 50 15 41` is being sorted. Each row below is a snapshot partway through a **different** algorithm, with `|` marking the boundary between the part that is organized and the part that is not.

Match each snapshot to the sort that produced it. Not every option is used.
