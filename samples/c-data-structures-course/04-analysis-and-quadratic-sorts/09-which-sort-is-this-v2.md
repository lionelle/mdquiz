---
id: m04-which-sort-is-this-v2
title: Which sort produced this state? - variation 2
kind: matching
points: 1
tags: [module-04, code-reading]
pairs:
  - left: "7 12 19 | 45 26 38"
    right: "Selection sort - the prefix holds the smallest values, already in final position"
  - left: "12 7 26 19 | 38 45"
    right: "Bubble sort - the largest values have bubbled to the end and are final"
  - left: "7 12 38 45 | 26 19"
    right: "Insertion sort - the prefix is sorted but not yet final; 26 and 19 still have to move into it"
distractors: ["Merge sort - the array is split into sorted halves", "The array is already fully sorted"]
feedback:
  general: "Each of these three sorts leaves a different signature partway through, and the signature is more diagnostic than the values. **Selection** builds a prefix of values that are in their **final** positions - it repeatedly finds the smallest of what remains, so everything left of the boundary is finished and everything right of it is untouched. **Bubble** does the mirror image: each pass carries the largest remaining value to the right, so it builds a finished **suffix** while the front stays messy - after two passes exactly the last two values are guaranteed, which is where that bar sits, and `12 7 26 19` in front is visibly still unsorted. **Insertion** is the one people misread: its prefix is sorted, but *not* final, because values still waiting on the right will be inserted back into it - 26 and 19 both belong inside `7 12 38 45`, so that prefix is going to change. Reading a mid-run array this way is a genuinely useful debugging skill: if you are told a sort is broken, where the array is *tidy* tells you which algorithm you are looking at and which pass went wrong. The two unused options describe things that are not happening here: merge sort would show two independently sorted runs about to be combined, and none of these arrays is fully sorted."
---

The array `45 12 38 7 26 19` is being sorted. Each row below is a snapshot partway through a **different** algorithm, with `|` marking the boundary between the part that is organized and the part that is not.

Match each snapshot to the sort that produced it. Not every option is used.
