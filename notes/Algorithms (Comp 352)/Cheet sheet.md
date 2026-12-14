![[Pasted image 20261030221910.png]]

>***O(1) < O(logn) < O(root(n)​) < O(n) < O(nlogn) < O(n2) < O(n3) < O(2^n) < O(4^n) < O(n!) < O(n^n)***

#Complexity 
![[Pasted image 20261030164404.png]]

**SEQUENCE**
![[Pasted image 20261030164325.png]]

**TREES**
![[Pasted image 20261007105304.png]]



# COMP 352 Time Complexity Cheat Sheet

Worst-case running times unless noted. n = number of items (or vertices), m = number of edges, h = tree height, N = hash table capacity, λ = n/N (load factor), am. = amortized, exp. = expected.

## 1. Asymptotic Analysis

**Growth rates, slowest to fastest:** O(1) < O(log n) < O(√n) < O(n) < O(n log n) < O(n²) < O(n³) < O(2ⁿ) < O(n!) < O(nⁿ)

**Definitions**

- f(n) ∈ O(g(n)): f(n) ≤ c·g(n) for all n ≥ n₀ (upper bound)
- f(n) ∈ Ω(g(n)): f(n) ≥ c·g(n) for all n ≥ n₀ (lower bound)
- f(n) ∈ Θ(g(n)): in both O(g(n)) and Ω(g(n)) (tight bound)
- c and n₀ can be picked freely as long as the inequality holds, so there is no single right pair

**Rules:** drop constants and lower-order terms. Sequential blocks add (keep the largest). Nested blocks multiply.

|   |   |
|---|---|
|Code pattern|Time|
|Single loop from 1 to n|O(n)|
|Two nested loops, both 1 to n|O(n²)|
|Inner loop runs 1 to i (triangle)|Θ(n²), since 1 + 2 + ... + n = n(n + 1)/2|
|Loop variable doubles or halves each pass|O(log n)|
|Loop of n with an inner loop that doubles or halves|O(n log n)|
|Loop of n calling an O(1) operation|O(n)|
|Loop of n calling an O(log n) operation|O(n log n)|
|Loop of n calling an O(n) operation|O(n²)|

**Math reminders**

- 1 + 2 + ... + n = n(n + 1)/2 = Θ(n²)
- 1 + 2 + 4 + ... + 2ᵏ = 2ᵏ⁺¹ − 1, so doubling sums to Θ(n) (why array doubling is O(1) amortized)
- 1 + 1/2 + 1/3 + ... + 1/n = Θ(log n)
- log₂ n is the number of times n can be halved, and 2^(log₂ n) = n
- log(n!) = Θ(n log n)
- log n grows slower than any polynomial, and any polynomial grows slower than 2ⁿ

## 2. Recursion

|   |   |   |   |
|---|---|---|---|
|Pattern|Example|Time|Stack space|
|Linear, input shrinks by 1|factorial, recursive array sum|O(n)|O(n)|
|Linear, input halves (splitting rule)|power(x, n) with one call on n/2|O(log n)|O(log n)|
|Tail recursion|accumulator version of factorial|O(n)|O(n), or O(1) if tail calls are optimized|
|Binary, input shrinks by 1 or 2|naive Fibonacci|O(2ⁿ)|O(n)|
|Binary, input halves|binarySum|O(n)|O(log n)|
|Multiple recursion over a set|all permutations of n items|O(n!)|O(n)|

Each call allocates a stack frame (parameters and locals) that is freed on return, so stack space equals the maximum recursion depth.

|   |   |   |
|---|---|---|
|Recurrence|Result|Seen in|
|T(n) = T(n − 1) + O(1)|O(n)|factorial|
|T(n) = T(n/2) + O(1)|O(log n)|splitting rule|
|T(n) = 2T(n/2) + O(1)|O(n)|binarySum|
|T(n) = 2T(n/2) + O(n)|O(n log n)|merge sort, balanced quick sort|
|T(n) = T(n − 1) + O(n)|O(n²)|quick sort worst case|
|T(n) = T(n − 1) + T(n − 2) + O(1)|O(2ⁿ)|naive Fibonacci|

## 3. Stacks, Queues, and Deques

|   |   |   |   |
|---|---|---|---|
|ADT|Operations|Array-based|Linked-list-based|
|Stack|push, pop, top, size, isEmpty|O(1) (push is O(1) am., O(n) on a resize)|O(1) with the top at the head of a singly linked list|
|Queue|enqueue, dequeue, front, size, isEmpty|O(1) with a circular array (enqueue am.)|O(1) with a singly linked list: enqueue at the tail, dequeue at the head|
|Deque|addFirst, addLast, removeFirst, removeLast, getFirst, getLast, size, isEmpty|O(1) with a circular array (adds am.)|O(1) with a doubly linked list; removeLast is O(n) on a singly linked list|

- Space is O(n) for all three.
- Resizing by doubling gives O(1) amortized per operation (O(n) total for n operations). Growing by a fixed amount c gives O(n) amortized per operation (O(n²) total).
- Amortized cost means the average cost per operation over a worst-case sequence of operations.
- Singly linked list ends: insert or remove at the head is O(1); insert at the tail is O(1) only with a tail pointer; remove at the tail is O(n).
- A stack with its top at the tail of a singly linked list has an O(n) pop.

## 4. ArrayLists, NodeLists, Positions, and Iterators

|   |   |   |   |
|---|---|---|---|
|Operation|ArrayList (array)|Singly linked list (head only)|Doubly linked list (NodeList)|
|get(i), set(i, e)|O(1)|O(n)|O(n)|
|Search for a value|O(n)|O(n)|O(n)|
|Add at the front|O(n)|O(1)|O(1)|
|Add at the end|O(1) am.|O(n) (O(1) with a tail pointer)|O(1)|
|add(i, e) or remove(i) in the middle|O(n)|O(n)|O(n)|
|Remove first|O(n)|O(1)|O(1)|
|Remove last|O(1)|O(n), even with a tail pointer|O(1)|
|first(), next(p)|n/a|O(1)|O(1)|
|last()|n/a|O(1) with a tail pointer|O(1)|
|prev(p)|n/a|O(n)|O(1)|
|addAfter(p, e) given a Position|n/a|O(1)|O(1)|
|addBefore(p, e), remove(p) given a Position|n/a|O(n)|O(1)|
|size(), isEmpty()|O(1)|O(1)|O(1)|

- Sequence (NodeList plus ArrayList semantics): atIndex(i) and indexOf(p) are O(n) on a linked implementation.
- Iterator: hasNext() and next() are O(1) each, so a full traversal is O(n).
- A for loop that calls get(i) on a linked list is O(n²). Use an iterator instead (O(n)).
- ArrayList add(i, e) and remove(i) shift the elements after index i, so they cost O(n − i).

## 5. Trees

|   |   |
|---|---|
|Operation|Time|
|root(), parent(p), isRoot(p), isInternal(p), isExternal(p), numChildren(p)|O(1)|
|children(p)|O(number of children of p)|
|left(p), right(p), sibling(p) (binary trees)|O(1)|
|size(), isEmpty()|O(1)|
|depth(p) by walking parent links|O(depth(p) + 1), up to O(n)|
|Calling depth(p) separately on every node|O(n·h), up to O(n²); one traversal that passes the depth down is O(n)|
|Height of the tree (recursive)|O(n)|
|Preorder, postorder, inorder traversal|O(n) each|
|Space (linked structure)|O(n)|

- Array representation of a binary tree: node i has left child 2i + 1, right child 2i + 2, and parent ⌊(i − 1)/2⌋. All O(1), but it wastes space if the tree is unbalanced.
- Proper binary tree: number of external nodes = internal nodes + 1.
- Height h (counted in edges): h + 1 ≤ n ≤ 2^(h + 1) − 1, so log₂(n + 1) − 1 ≤ h ≤ n − 1.
- Complete binary tree: every level full except possibly the last, which is filled left to right. Its height is ⌊log₂ n⌋.

## 6. Priority Queues

|   |   |   |   |   |
|---|---|---|---|---|
|Implementation|insert|min|removeMin|PQ-sort total|
|Unsorted list|O(1)|O(n)|O(n)|O(n²) (selection sort)|
|Sorted list|O(n)|O(1)|O(1)|O(n²) (insertion sort)|
|Heap|O(log n)|O(1)|O(log n)|O(n log n) (heap sort)|

- size() and isEmpty() are O(1) in every implementation.
- Entries are removed smallest key first, and keys must be Comparable (a total ordering).

## 7. Heaps

|   |   |
|---|---|
|Operation|Time|
|min()|O(1)|
|insert(k, v) (upheap)|O(log n)|
|removeMin() (downheap)|O(log n)|
|upheap(p), downheap(p)|O(log n), bounded by the height ⌊log₂ n⌋|
|size(), isEmpty()|O(1)|
|Bottom-up construction from n entries|O(n)|
|n separate inserts|O(n log n)|
|Heap sort|O(n log n)|
|Space (array)|O(n)|

- Heap order: key(parent) ≤ key(child). The structure is a complete binary tree stored in an array, with children of i at 2i + 1 and 2i + 2 and parent at ⌊(i − 1)/2⌋.

## 8. Maps and Hash Tables

|   |   |   |   |
|---|---|---|---|
|Implementation|get(k)|put(k, v)|remove(k)|
|Unsorted list|O(n)|O(n)|O(n)|
|Hash table (exp., good hash function, low load)|O(1)|O(1)|O(1)|
|Hash table (worst case, many collisions)|O(n)|O(n)|O(n)|

- entries(), keys(), values(): O(n) for a list map, O(n + N) for a hash table. size() and isEmpty() are O(1).
- Hash function = compression function applied after the hash code (key → integer → index in [0, N − 1]). Computing a hash code takes time proportional to the key (for example O(length) for a string).
- Load factor λ = n/N.

|   |   |   |
|---|---|---|
|Collision handling|How it works|Notes|
|Separate chaining|Each slot holds a list of entries|λ can exceed 1; exp. O(1 + λ) per operation|
|Linear probing|Try (h(k) + i) mod N|Needs λ < 1; suffers primary clustering|
|Quadratic probing|Try (h(k) + i²) mod N|Needs λ < 1; less primary clustering|
|Double hashing|Try (h(k) + i·h′(k)) mod N|Needs λ < 1; best spread among the probing schemes|

- Rehashing (allocate a larger table and reinsert every entry with the new N) costs O(n), but doubling keeps insertion O(1) amortized.
- Open addressing degrades toward O(n) as λ approaches 1.

## 9. Binary Search Trees and AVL Trees

|   |   |   |   |
|---|---|---|---|
|Operation|BST, balanced|BST, worst case (skewed)|AVL tree|
|search, insert, remove|O(log n)|O(n)|O(log n)|
|min, max|O(log n)|O(n)|O(log n)|
|In-order traversal (sorted output)|O(n)|O(n)|O(n)|
|Height|log n|n|O(log n)|

- BST operations cost O(h). Worst case h = n, best case h ≈ log n.
- AVL property: the heights of a node's children differ by at most 1.
- A rotation or tri-node restructuring is O(1). After an insertion, one restructuring fixes the tree. A removal may need O(log n) restructurings, so it is still O(log n) overall.
- Single rotation fixes a straight-line imbalance (left-left or right-right). Double rotation fixes a zig-zag (left-right or right-left).

## 10. Sorting

|   |   |   |   |   |   |   |
|---|---|---|---|---|---|---|
|Algorithm|Best|Average|Worst|Extra space|Stable|In-place|
|Selection sort|O(n²)|O(n²)|O(n²)|O(1)|No (swap version)|Yes|
|Insertion sort|O(n)|O(n²)|O(n²)|O(1)|Yes|Yes|
|Heap sort|O(n log n)|O(n log n)|O(n log n)|O(1)|No|Yes|
|Merge sort|O(n log n)|O(n log n)|O(n log n)|O(n)|Yes|No (array version)|
|Quick sort|O(n log n)|O(n log n)|O(n²)|O(log n) stack|No|Yes (in-place version)|
|Bucket sort (keys in [0, N − 1])|O(n + N)|O(n + N)|O(n + N)|O(n + N)|Yes|No|
|Radix sort (d digits, each in [0, N − 1])|O(d(n + N))|O(d(n + N))|O(d(n + N))|O(n + N)|Yes|No|

- Any comparison-based sort needs Ω(n log n) comparisons in the worst case. Bucket and radix sort avoid comparisons.
- Insertion sort is O(n) on already sorted input. Selection sort is Θ(n²) on any input.
- Quick sort hits O(n²) when the pivot is repeatedly the smallest or largest item. A random pivot makes this unlikely.
- Stable means equal keys keep their relative order. In-place means O(1) extra memory beyond the input.
- Radix sort needs a stable bucket sort for each digit position.

**Comparison sorts**

- **Insertion sort** is best for small inputs, nearly sorted data, or data that arrives one item at a time. It runs in O(n + inversions), so it's close to O(n) when the data is almost sorted. It's also stable and in-place, which is why fast sorts often switch to it for tiny subarrays.
- **Selection sort** is rarely the best choice. It makes only O(n) swaps, so it can make sense when writing to memory is very expensive. It always does Θ(n²) comparisons, even on sorted input.
- **Merge sort** is the pick when you need a guaranteed O(n log n) running time and stability. It also suits linked lists and data too big for memory (external sorting). The cost is O(n) extra space for arrays.
- **Quick sort** is the usual default for in-memory arrays. It's in-place and typically the fastest in practice, with O(n log n) on average. Avoid it if you need stability or a worst-case guarantee, because it can degrade to O(n²) with bad pivots. A random pivot makes that very unlikely.
- **Heap sort** is for when you need a guaranteed O(n log n) worst case and almost no extra memory. It's in-place but not stable, and it's usually slower than quick sort in practice. The same heap idea is also useful when you only need the smallest k items.

**Non-comparison sorts**

- **Bucket sort** works when keys fall in a small known range, like grades 0 to 100 or ages. It runs in O(n + N) for N buckets and is stable if the buckets keep insertion order. Avoid it if the range is huge.
- **Radix sort** is for fixed-length keys, like integers or fixed-width strings with d digits. It runs in O(d(n + N)) using a stable bucket sort on each digit, from least significant to most. It beats O(n log n) when d is small.

## 11. Graphs

Facts: the sum of all degrees = 2m. An undirected graph has m ≤ n(n − 1)/2, and a digraph has m ≤ n(n − 1), so m is O(n²). A connected graph has m ≥ n − 1. A spanning tree has exactly n − 1 edges.

|   |   |   |   |
|---|---|---|---|
|Operation|Edge list|Adjacency list|Adjacency matrix|
|Space|O(n + m)|O(n + m)|O(n²)|
|vertices()|O(n)|O(n)|O(n)|
|edges()|O(m)|O(m)|O(n²)|
|getEdge(u, v)|O(m)|O(min(deg(u), deg(v)))|O(1)|
|outgoingEdges(v), incomingEdges(v)|O(m)|O(deg(v))|O(n)|
|insertVertex|O(1)|O(1)|O(n²)|
|removeVertex(v)|O(m)|O(deg(v))|O(n²)|
|insertEdge, removeEdge|O(1)|O(1)|O(1)|

|   |   |   |
|---|---|---|
|Algorithm|Time|Notes|
|DFS|O(n + m) with an adjacency list (O(n²) with a matrix)|Finds paths, cycles, connected components, a spanning tree|
|BFS|O(n + m) with an adjacency list|Uses a queue; finds paths with the fewest edges|
|Reachability from one vertex (digraph)|O(n + m)|DFS or BFS from that vertex|
|Strong connectivity test|O(n + m)|DFS from one vertex in G and in G with all edges reversed|
|Reachability between all pairs, via DFS from every vertex|O(n(n + m))||
|Transitive closure, Floyd-Warshall|O(n³)|Uses an adjacency matrix|
|Topological sort|O(n + m)|Only exists for a DAG|
|Dijkstra with a heap-based priority queue|O((n + m) log n)|Needs non-negative weights; O(n²) with a simple array|
**Exam tip:** Whenever you see an undirected graph and are given vertex degrees, remember:

Number of edges = Sum of degrees / 2

![[Pasted image 20261212204401.png]]

![[Pasted image 20261212203730.png]]

A graph is a set of vertices (the dots) and edges (the lines connecting them). Everything else is a label for how the edges are arranged. Two questions sort almost every term:

1. Do the edges have a direction? (undirected or directed)
2. Can you walk in a loop and end up where you started? (cycle or no cycle)

**Undirected graphs (edges go both ways)**

- **Path:** a route along edges from one vertex to another. A simple path never repeats a vertex.
- **Cycle:** a path that ends where it started. In the first panel, A to B to C and back to A is a cycle.
- **Connected:** there is a path between every pair of vertices. The first graph is connected. The forest is not, because it is in two separate pieces.
- **Connected component:** one of those separate pieces. The forest has two.
- **Tree:** a connected graph with no cycles. A tree with n vertices always has exactly n − 1 edges and exactly one simple path between any two vertices. Add an edge and you create a cycle; remove one and it falls apart.
- **Forest:** a graph with no cycles, in any number of pieces. Each piece is a tree.
- **Spanning tree:** take a connected graph and remove edges until it is a tree that still touches every vertex. In the last panel, removing the dashed edge breaks the only cycle. A graph can have many spanning trees, and both DFS and BFS produce one.

A graph tree is not the same as the rooted trees from your Trees topic. A graph tree has no root or parent/child ideas built in. A rooted tree is just a graph tree where you picked one vertex as the root.

**Directed graphs (digraphs): edges are one-way arrows**

Think of "course A is a prerequisite for course B" or "Alice follows Bob".

- **Directed path and directed cycle:** you must follow the arrows. In the directed graph panel, A to B to C to A is a directed cycle.
- **Reachable:** v is reachable from u if a directed path leads from u to v.
- **Strongly connected:** every vertex can reach every other vertex. This is stricter than plain "connected", because direction matters. If you can go 1 to 2 to 3 but never back, it is not strongly connected.
- **Transitive closure:** a new graph with an edge u to v whenever v is reachable from u in the original. You compute it with a DFS from every vertex, or with Floyd-Warshall.
- **DAG (directed acyclic graph):** a directed graph with no directed cycle. It flows forward and never loops back. Course prerequisites, task dependencies, and build orders are DAGs.
- **Topological ordering:** lining up all vertices of a DAG so every arrow points forward. For the DAG in the picture, A, B, C, D, E and A, C, B, D, E both work. This is only possible if the graph is a DAG. In the cycle panel it is impossible, because A must come before B, B before C, and C before A.

So "tree" and "DAG" are the same idea for two kinds of edges. A tree is connected with no cycles (undirected). A DAG has no directed cycles (directed).

**How a computer stores a graph**

- **Edge list:** just a list of all the edges. It is simple but slow for lookups.
- **Adjacency list:** each vertex keeps a list of its neighbors. It uses O(n + m) space, so it is good for sparse graphs.
- **Adjacency matrix:** an n by n grid with a mark where an edge exists. It uses O(n²) space, but checking for an edge is O(1).

**Traversals and shortest paths**

- **DFS:** go as deep as you can along one route, then backtrack (recursion or a stack). It is used to find paths, components, cycles, and topological orderings.
- **BFS:** visit all neighbors, then their neighbors, level by level (a queue). It finds paths with the fewest edges.
- Both run in O(n + m) on an adjacency list.
- **Dijkstra:** shortest paths when edges have weights, as long as none are negative. It repeatedly finalizes the closest unfinished vertex and updates its neighbors' distances.
## Common Exam Traps

- Appending to a singly linked list with no tail pointer is O(n), so n appends cost O(n²).
- ArrayList add at the front is O(n), so n of them cost O(n²). Appending at the end is O(1) amortized.
- Calling get(i) in a loop on a linked list is O(n²), but an iterator makes it O(n).
- Removing the last node of a singly linked list is O(n), even with a tail pointer.
- A hash table is O(1) only on average. Its worst case is O(n).
- Heap insert and removeMin are O(log n), but bottom-up construction of a whole heap is O(n).
- A BST is only O(log n) if it is balanced. Otherwise it can degrade to O(n), which is why AVL trees exist.
- Quick sort is O(n log n) on average but O(n²) in the worst case.
- Skipping every other element, or halving a constant factor, does not change Big-O.
- An adjacency matrix always uses O(n²) space, even for sparse graphs.
- Dijkstra's algorithm fails with negative edge weights.