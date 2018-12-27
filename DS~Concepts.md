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

# Weighted Graph 

## Minimum spanning Trees (MST)

A spanning tree of a graph G = (V,E) is a subset of edges from E forming a tree connecting all vertices of V . For edge-weighted graphs, we are particularly interested in the minimum spanning tree—the spanning tree whose sum of edge weights is as small as possible. Minimum spanning trees are the answer whenever we need to connect a set of points (representing cities, homes, junctions, or other locations) by the smallest amount of roadway, wire, or pipe. A minimum spanning tree minimizes the total length over all possible spanning trees. 

2 algorithms help to find a MST

### Prim's algorithm

```
Prim-MST(G)
Select an arbitrary vertex s to start the tree from. 
While (there are still nontree vertices)
 Select the edge of minimum weight between a tree and nontree vertex 
 Add the selected edge and vertex to the tree Tprim.
```
### Kruskal's algorithm

Kruskal’s algorithm is an alternate approach to finding minimum spanning trees that proves more efficient on sparse graphs. Like Prim’s, Kruskal’s algorithm is greedy. 

Unlike Prim’s, it does not start with a particular vertex.

Kruskal’s algorithm builds up connected components of vertices, culminating in the minimum spanning tree. Initially, each vertex forms its own separate component in the tree-to-be. The algorithm repeatedly considers the lightest remaining edge and tests whether its two endpoints lie within the same connected component. If so, this edge will be discarded, because adding it would create a cycle in the tree- to-be. If the endpoints are in different components, we insert the edge and merge the two components into one. Since each connected component is always a tree, we need never explicitly test for cycles.

```
Kruskal-MST(G)
Put the edges in a priority queue ordered by weight. count = 0
while (count < n − 1) do
  get next edge (v,w)
  if (component (v) ̸= component(w))
    add to Tkruskal
    merge component(v) and component(w)
```

## Variations of MST

This minimum spanning tree algorithm has several interesting properties that help solve several closely related problems:

* **Maximum Spanning Trees** – Suppose an evil telephone company is contracted to connect a bunch of houses together; they will be paid a price proportional to the amount of wire they install. Naturally, they will build the most expensive spanning tree possible. The maximum spanning tree of any graph can be found by simply negating the weights of all edges and running Prim’s algorithm. The most negative tree in the negated graph is the maximum spanning tree in the original.
Most graph algorithms do not adapt so easily to negative numbers. Indeed, shortest path algorithms have trouble with negative numbers, and certainly do not generate the longest possible path using this technique.

* **Minimum Product Spanning Trees** – Suppose we seek the spanning tree that minimizes the product of edge weights, assuming all edge weights are positive. Since lg(a · b) = lg(a) + lg(b), the minimum spanning tree on a graph whose edge weights are replaced with their logarithms gives the minimum product spanning tree on the original graph.

* **Minimum Bottleneck Spanning Tree** – Sometimes we seek a spanning tree that minimizes the maximum edge weight over all such trees. In fact, every minimum spanning tree has this property. The proof follows directly from the correctness of Kruskal’s algorithm.
Such bottleneck spanning trees have interesting applications when the edge weights are interpreted as costs, capacities, or strengths. A less efficient but conceptually simpler way to solve such problems might be to delete all “heavy” edges from the graph and ask whether the result is still connected. These kind of tests can be done with simple BFS/DFS.
The minimum spanning tree of a graph is unique if all m edge weights in the graph are distinct. Otherwise the order in which Prim’s/Kruskal’s algorithm breaks ties determines which minimum spanning tree is returned.

There are two important variants of a minimum spanning tree that are not solvable with these techniques.

* **Steiner Tree** – Suppose we want to wire a bunch of houses together, but have the freedom to add extra intermediate vertices to serve as a shared junction. This problem is known as a minimum Steiner tree, and is discussed in the catalog in Section 16.10.

* **Low-degree Spanning Tree** – Alternately, what if we want to find the mini- mum spanning tree where the highest degree node in the tree is small? The lowest max-degree tree possible would be a simple path, and have n − 2 nodes of degree 2 with two endpoints of degree 1. A path that visits each vertex once is called a Hamiltonian path, and is discussed in the catalog in Section 16.5.