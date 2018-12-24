# Big O

|        | Insert           | Find-Minimum  | Delete-Minimum  | Delete | Lookup |
| ------------- |:-------------:| :------------:|:----------------:|:----------------:|:----------------:|
| Unsorted Array| O(1) | O(1) | O(n) |
| Sorted Array  | O(n) | O(1) | O(1) |
| Balanced Tree | O(log n) | O(1) | O(log n) |
|Heap | O(log(n)) |||O(log(n))| O(n)|
| AVL Tree| O(log n) |||O(log n)| O(log n) |


# Heaps

**Heap is not a BST**

## Min Heap
### Applications

Priority Queue (PQ)
Variants of:

#### Min PQ
- Insert
- Minimum
_ Extract-min
- Decrease-key

Applications: Event-driven simulations

#### Max PQ
- Insert
- Maximum
- Extract-max
- Increase-key

Applications: Schedule jobs on remote computers

## Max Heap
### Applications

# Concept

**BSTs** operate on strings as indivisible objects; these structures are used in most implementations of STL's sets and maps. They always keep elements in a sorted order, so they can efficiently perform operations such as finding a predecessor or reporting elements in order. **Hashing** on the other hand, peeks inside the characters to compute a hash function, and then scatters keys across a big table. Hashtables are fast on average-case, but does not guarantee worst-case performance.