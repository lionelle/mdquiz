---
id: m04-which-sort-is-this
title: Which sort produced this state?
kind: matching
points: 1
tags: [module-04, code-reading]
pairs:
  - left: "10 13 14 | 37 29 22"
    right: "Selection sort - the prefix holds the smallest values, already in final position"
  - left: "10 14 13 22 | 29 37"
    right: "Bubble sort - the largest values have bubbled to the end and are final"
  - left: "10 14 29 37 | 13 22"
    right: "Insertion sort - the prefix is sorted but not yet final; 13 and 22 still have to move into it"
distractors: ["Merge sort - the array is split into sorted halves", "The array is already fully sorted"]
feedback:
  general: "Each of these three sorts leaves a different signature partway through, and the signature is more diagnostic than the values. **Selection** builds a prefix of values that are in their **final** positions - it repeatedly finds the smallest of what remains, so everything to the left of the boundary is finished and everything to the right is untouched. **Bubble** does the mirror image: each pass carries the largest remaining value to the right, so it builds a finished **suffix** while the front stays messy - after two passes exactly the last two values are guaranteed, which is where that bar sits. (22 happens to be in its final place too, but by luck rather than by the algorithm's guarantee, which is why the bar is not drawn past it.) **Insertion** is the one people misread: its prefix is sorted, but *not* final, because values still waiting on the right will be inserted back into it - 13 and 22 both belong inside `10 14 29 37`, so that prefix is going to change. Reading a mid-run array this way is a genuinely useful debugging skill: if you are told a sort is broken, where the array is *tidy* tells you which algorithm you are looking at and which pass went wrong. The two unused options describe things that are not happening here: merge sort would show two independently sorted runs being combined, and none of these arrays is fully sorted."
---

The array `29 10 14 37 13 22` is being sorted. Each row below is a snapshot partway through a **different** algorithm, with `|` marking the boundary between the part that is organized and the part that is not.

Match each snapshot to the sort that produced it. Not every option is used.
