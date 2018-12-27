# Substring check

Give a text string and a pattern string, check if pattern exists in text or not
* [KMP](https://www.geeksforgeeks.org/kmp-algorithm-for-pattern-searching/)
* [Rabin-karp](https://www.geeksforgeeks.org/rabin-karp-algorithm-for-pattern-searching/)
* [Naive algorithm](https://www.geeksforgeeks.org/naive-algorithm-for-pattern-searching/)
* [Finite Automata](https://www.geeksforgeeks.org/pattern-searching-set-5-efficient-constructtion-of-finite-automata/)
* [Suffix Tree](https://www.geeksforgeeks.org/suffix-tree-application-1-substring-check/)

# AVL

Self-balancing tree based on a **balancing factor (BF)**

# Priority Queues

## Dijkstra’s Algorithm

Finds the minimum-weight path between a pair of vertices in a weighted directed graph. Uses a priority-queue in place of regular queue in a BFS.

### Applications

* Dining philosophers problem: resource contention, deadlock, semaphores

# Knapsacks problem

The goal is pick the most important items summing to a certain value. It is meant to solve resolve allocation within financial constraints.
**0/1 knapsack problem** is the most common formulation.

## Applications

* Does every item have same cost/value or the same size?
Sort by cost and take the cheapest elements first.

* Does each item have the same "price per pound"?
Ignore the price and try to minimize the amount of empty space left in knapsack

* Are all sizes relatively small integers?
* Multiple knapsacks?
Problem is similar to **bin-packing/cutting-stock** algorithm.

# Graphs

## BFS
* Returns the shortest path
* Does not consider path weight

## DFS
* Returns a path
* Does not guarantee shortest path
* Does not consider path weight

**Note:** Adjacency lists are the right data structure for most applications of graphs.