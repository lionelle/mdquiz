---
id: m10-theory-graph-applications-v3
title: Modeling problems as graphs - variation 3
kind: multiple_select
points: 1
tags: [module-10, theory]
choices:
  - text: "A maze can be modeled with cells as vertices and open passages as edges, making 'is there a way out?' a reachability question."
    correct: true
  - text: "Course prerequisites form a **directed** graph, and it had better be acyclic."
    correct: true
  - text: "The same real-world problem can often be modeled as a graph in more than one way."
    correct: true
  - text: "Once you have a graph, every question about it can be answered by BFS."
  - text: "Adding weights to a graph changes which traversal algorithms will terminate."
feedback:
  general: "The maze example is the classic demonstration that modeling turns a problem into a *known* problem: once cells are vertices and passages are edges, 'can I get out?' is reachability and BFS answers it, giving the shortest route as a bonus. Prerequisites are the standard directed example, and the acyclicity matters practically - a cycle in a prerequisite graph means a set of courses none of which can ever be taken first, which is a genuine scheduling bug that a cycle-detection pass will find. That more than one model is possible is worth stating: a maze could equally use *junctions* as vertices and corridors as weighted edges, which gives a smaller graph and turns the question into a shortest-path problem instead. Neither model is wrong; they suit different questions. The two false statements: BFS answers reachability and unweighted shortest paths, and nothing else - it will not find cycles, order prerequisites or compute cheapest routes on a weighted graph. And weights have no effect on termination at all: what makes a traversal terminate is the `visited` marking, and BFS and DFS ignore weights entirely, which is precisely why Dijkstra exists."
---

Select **every** true statement.
