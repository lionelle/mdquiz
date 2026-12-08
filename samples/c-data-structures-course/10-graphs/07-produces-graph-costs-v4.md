---
id: m10-produces-graph-costs-v4
title: Space for a graph, two ways - variation 4
kind: fill_in_blank
points: 1
tags: [module-10, theory]
blanks:
  a:
    answers: ["10000"]
    match: exact
  b:
    answers: ["9900"]
    match: exact
  c:
    answers: ["matrix"]
    match: exact
feedback:
  general: "This graph is **dense**, and the numbers come out very differently from the usual sparse example. A matrix needs $100^2 = 10000$ cells. A list stores $100 + 2 \\times 4900 = 9900$ entries - almost exactly the same count, because with 4900 of a possible 4950 edges the graph is 99% complete and the list is recording nearly every pair anyway. Now compare what those counts *cost*. A matrix cell can be a single byte, or one bit with a bitset. A list entry is a heap-allocated node holding a vertex id **and** a next pointer - 16 bytes on this platform, plus allocator overhead. So the list's 9900 entries occupy well over a hundred kilobytes while the matrix's 10000 cells fit in ten, and the list is comfortably the larger structure despite having fewer items. That is the case where the matrix wins outright, and it also wins on speed here: edge lookup is $O(1)$ against walking a 98-element chain. 'Use a list' is a good default, not a rule - the right answer depends on density."
---

A graph has 100 vertices and 4900 undirected edges (out of a possible 4950).

- An adjacency **matrix** needs how many cells? {{a}}
- An adjacency **list** stores how many entries in total, counting each undirected edge once per endpoint plus one head pointer per vertex? {{b}}
- Which representation gives $O(1)$ checking of whether a specific edge exists? {{c}}

> Enter numbers with no commas, and the last answer as a single lowercase word.
