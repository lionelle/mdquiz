---
id: m08-match-structure-choice-v2
title: Pick the structure for the job - variation 2
kind: matching
points: 1
tags: [module-08, theory]
pairs:
  - left: "Count how many times each distinct word appears in a document"
    right: "Hash table - exact-match lookup on the word, order irrelevant"
  - left: "List every score between 60 and 80"
    right: "Binary search tree - a range query walks an in-order slice"
  - left: "Repeatedly serve whichever request has waited longest"
    right: "Queue - FIFO, $O(1)$ at both ends with a circular buffer"
  - left: "Undo the most recent edit, over and over"
    right: "Stack - LIFO, the last thing pushed is the first popped"
  - left: "Store a fixed 3x3 grid and read any cell instantly"
    right: "Vector or array - address arithmetic gives $O(1)$"
distractors: ["Heap - the maximum is at the root", "Doubly linked list - $O(1)$ removal given a node"]
feedback:
  general: "Every structure here is a trade, and the right question is always which operation dominates. Word counting is pure exact-match lookup done millions of times, with no interest in ordering, which is the hash table's ideal case. The range query is the one that rules a hash table **out**: hashing scatters keys deliberately, so 'everything between 60 and 80' would mean scanning the whole table, whereas a BST keeps neighbors adjacent in its in-order walk and can answer it in time proportional to the number of results. The queue and stack rows are chosen by *access discipline* rather than by cost - both could be built on a vector or a list, and what decides which you want is whether the oldest or the newest item should come out next. The fixed grid needs nothing clever at all: a known size and indexed access is exactly what an array is for. The two unused options are perfectly good structures, just not the best fit for any row here - and noticing that no single structure wins all five is the actual lesson."
---

Match each requirement to the structure that fits it best. Not every option is used.
