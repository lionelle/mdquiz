---
id: m11-match-operations-v3
title: Match operations to their meaning
kind: matching
points: 1
tags: [module-11, vocabulary]
pairs:
  - left: "stack overflow"
    right: "Attempting to push onto a stack that is already full"
  - left: "stack underflow"
    right: "Attempting to pop from a stack that is empty"
  - left: "queue overflow"
    right: "Attempting to enqueue onto a queue that is already full"
  - left: "queue underflow"
    right: "Attempting to dequeue from a queue that is empty"
  - left: "circular buffer"
    right: "A fixed-size array whose start/end indices wrap around using modulo arithmetic"
distractors: ["A stack that automatically grows to hold more items", "A queue that discards its oldest item once it is full"]
feedback:
  general: "Overflow means trying to add to a structure that has no room left; underflow means trying to remove from a structure that has nothing in it. A circular buffer is one way to implement a fixed-size queue efficiently: instead of shifting items over, `start` and `end` wrap around the array using `%` (modulo) so the same slots are reused."
---

Match each term to its meaning.
