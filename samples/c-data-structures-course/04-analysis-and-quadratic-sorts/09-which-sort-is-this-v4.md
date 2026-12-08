---
id: m04-which-sort-is-this-v4
title: Which sort produced this state? - variation 4
kind: matching
points: 1
tags: [module-04, code-reading]
pairs:
  - left: "9 17 24 | 61 38 53"
    right: "Selection sort - the prefix holds the smallest values, already in final position"
  - left: "24 9 38 17 | 53 61"
    right: "Bubble sort - the largest values have bubbled to the end and are final"
  - left: "9 24 53 61 | 38 17"
    right: "Insertion sort - the prefix is sorted but not yet final; 38 and 17 still have to move into it"
distractors: ["Merge sort - the array is split into sorted halves", "The array is already fully sorted"]
feedback:
  general: "Each of these three sorts leaves a different signature partway through, and the signature is more diagnostic than the values. **Selection** builds a prefix of values in their **final** positions - it repeatedly takes the smallest of what remains, so everything left of the boundary is finished and everything right of it is untouched. **Bubble** does the mirror image, building a finished **suffix**: each pass carries the largest remaining value right, so after two passes the last two are guaranteed. Notice how unsorted the bubble snapshot's front is - `24 9 38 17` - which is the clearest sign that bubble sort makes no promises at all about the region it has not finished. **Insertion** is the one people misread: its prefix is sorted, but *not* final, because values still waiting on the right will be inserted back into it. Here 17 belongs second in `9 24 53 61`, so three elements will shift to make room. The reliable test is to ask whether anything remaining on the right is smaller than something in the prefix - if so, the prefix cannot be final, so it is insertion rather than selection. The two unused options describe things that are not happening: merge sort would show two independently sorted runs about to be combined, and none of these arrays is fully sorted."
---

The array `61 24 53 9 38 17` is being sorted. Each row below is a snapshot partway through a **different** algorithm, with `|` marking the boundary between the part that is organized and the part that is not.

Match each snapshot to the sort that produced it. Not every option is used.
