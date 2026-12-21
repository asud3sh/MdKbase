# **4. DATA STRUCTURES**

**Purpose:** Understand how data is organized, stored, accessed, modified, and managed so that algorithms can operate efficiently.

A data structure is a particular way of organizing data in memory. Different structures optimize different operations, such as searching, insertion, deletion, sorting, traversal, and range queries.

The choice of data structure affects:

- Time complexity
- Space complexity
- Memory locality and cache performance
- Implementation complexity
- Concurrency and synchronization
- Scalability and maintainability

**Core principle:** There is no universally best data structure. The right choice depends on the operations, workload, constraints, and environment.

## **4.1 Foundations of Data Structures**

### **Abstract Data Types (ADTs)**

**Definition:** An Abstract Data Type describes a data type through its behavior and permitted operations, independently of its implementation.

An ADT defines *what* a structure does, while a concrete data structure defines *how* it does it.

| ADT            | Common operations         | Possible implementations    |
| -------------- | ------------------------- | --------------------------- |
| List           | Insert, remove, access    | Array, linked list          |
| Stack          | Push, pop, peek           | Array, linked list          |
| Queue          | Enqueue, dequeue          | Circular array, linked list |
| Set            | Add, remove, membership   | Hash table, tree            |
| Map            | Put, get, delete          | Hash table, balanced tree   |
| Priority queue | Insert, extract-min/max   | Binary heap                 |
| Graph          | Add vertex/edge, traverse | Adjacency list, matrix      |

**Example:** A stack can be implemented using either an array or a linked list. Both provide stack behavior, but their memory management and performance characteristics differ.

### **Data Structure Classification**

```
Data Structures
|
+-- Primitive
|   +-- Integer
|   +-- Float
|   +-- Character
|   +-- Boolean
|
+-- Composite
    |
    +-- Linear
    |   +-- Array
    |   +-- Linked List
    |   +-- Stack
    |   +-- Queue
    |
    +-- Non-linear
    |   +-- Tree
    |   +-- Graph
    |
    +-- Associative
    |   +-- Hash Table
    |   +-- Map
    |   +-- Set
    |
    +-- Specialized
        +-- Heap
        +-- Trie
        +-- Disjoint Set
        +-- Bloom Filter
```

### **Complexity and Performance**

A data structure is evaluated according to the cost of its operations.

**Common complexity classes:**

| Complexity       | Meaning      | Example                      |
| ---------------- | ------------ | ---------------------------- |
| \\(O(1)\\)       | Constant     | Array access                 |
| \\(O(\log n)\\)  | Logarithmic  | Balanced tree search         |
| \\(O(n)\\)       | Linear       | Sequential search            |
| \\(O(n\log n)\\) | Linearithmic | Efficient comparison sorting |
| \\(O(n^2)\\)     | Quadratic    | Nested pair comparisons      |
| \\(O(2^n)\\)     | Exponential  | Some exhaustive searches     |

Important distinctions:

- **Worst-case:** Maximum cost for an input of size \\(n\\).
- **Average-case:** Expected cost under an assumed input distribution.
- **Best-case:** Minimum cost for an input of size \\(n\\).
- **Amortized:** Average cost per operation over a sequence of operations, without assuming random inputs.

**Recall:** *ADT defines behavior; data structure defines implementation.*

## **4.2 Arrays and Dynamic Arrays**

### **Static Arrays**

**Definition:** An array stores elements of the same type in contiguous memory locations and provides index-based access.

```
Index:    0     1     2     3     4
        +-----+-----+-----+-----+-----+
Array:  |  10 |  20 |  30 |  40 |  50 |
        +-----+-----+-----+-----+-----+
Address: 1000  1004  1008  1012  1016
```

If each element occupies \\(s\\) bytes, the address of element \\(i\\) is:

\\[ Address(A[i]) = Base(A) + i \times s \\]

**Characteristics:**

- Contiguous memory allocation.
- Direct index access.
- Efficient iteration.
- Good cache locality.
- Fixed capacity in conventional static arrays.

**Complexity:**

| Operation                       | Complexity                          |
| ------------------------------- | ----------------------------------- |
| Access by index                 | \\(O(1)\\)                          |
| Update by index                 | \\(O(1)\\)                          |
| Search, unsorted                | \\(O(n)\\)                          |
| Search, sorted                  | \\(O(\log n)\\) using binary search |
| Insert at end, if space exists  | \\(O(1)\\)                          |
| Insert at beginning or middle   | \\(O(n)\\)                          |
| Delete from beginning or middle | \\(O(n)\\)                          |

### **Dynamic Arrays**

**Definition:** A dynamic array is an array whose capacity can grow or shrink during execution.

When capacity is exhausted, a larger memory block is allocated and existing elements are copied.

```
Before:
Capacity = 4

+----+----+----+----+
| 10 | 20 | 30 | 40 |
+----+----+----+----+

Append 50:

Allocate larger storage:

+----+----+----+----+----+----+----+----+
| 10 | 20 | 30 | 40 | 50 |    |    |    |
+----+----+----+----+----+----+----+----+
Capacity = 8
```

**Amortized insertion:**

Although an individual resizing operation takes \\(O(n)\\), appending is generally \\(O(1)\\) amortized when capacity grows geometrically.

If capacity doubles:

\\[ C\_{new} = 2C\_{old} \\]

The total copying over \\(n\\) appends is \\(O(n)\\), making the average cost per append \\(O(1)\\).

**Examples:**

- C++: `std::vector`
- Rust: `Vec<T>`
- Python: `list`
- Java: `ArrayList`

### **Multidimensional Arrays**

A multidimensional array organizes elements using multiple indices.

```
Matrix A:

       Column
        0   1   2
      +---+---+---+
Row 0 | 1 | 2 | 3 |
      +---+---+---+
Row 1 | 4 | 5 | 6 |
      +---+---+---+
Row 2 | 7 | 8 | 9 |
      +---+---+---+
```

**Memory layouts:**

- **Row-major:** Rows are stored consecutively.
- **Column-major:** Columns are stored consecutively.

For a matrix with \\(R\\) rows and \\(C\\) columns:

Row-major offset:

\\[ offset(i,j) = iC+j \\]

Column-major offset:

\\[ offset(i,j) = jR+i \\]

**Applications:**

- Image processing
- Scientific computing
- Machine learning
- Matrix operations
- Graphics and simulations

**Recall:** *Arrays provide fast indexing and contiguous storage.*

## **4.3 Linked Lists**

### **Singly Linked List**

**Definition:** A linked list consists of nodes where each node stores data and a reference or pointer to the next node.

```
HEAD
 |
 v
+------+------+
|  10  |   o---->
+------+------+
               |
               v
             +------+------+
             |  20  |   o---->
             +------+------+
                            |
                            v
                          +------+------+
                          |  30  | NULL |
                          +------+------+
```

**Node structure:**

```
Node
|
+-- Data
|
+-- Next pointer
```

**Operations:**

| Operation                      | Complexity |
| ------------------------------ | ---------- |
| Access by position             | \\(O(n)\\) |
| Search                         | \\(O(n)\\) |
| Insert at head                 | \\(O(1)\\) |
| Delete at head                 | \\(O(1)\\) |
| Insert after known node        | \\(O(1)\\) |
| Delete after known predecessor | \\(O(1)\\) |
| Traverse                       | \\(O(n)\\) |

### **Doubly Linked List**

Each node stores pointers to both the previous and next nodes.

```
NULL <- [10] <-> [20] <-> [30] -> NULL
```

**Advantages:**

- Bidirectional traversal.
- Easier deletion when the node itself is known.
- Useful for navigation between neighboring elements.

**Disadvantages:**

- Additional pointer memory.
- More complex pointer updates.
- Greater risk of pointer errors.

### **Circular Linked List**

The last node points back to the first node.

```
       +-------------------------+
       |                         |
       v                         |
HEAD -> [10] -> [20] -> [30] ----+
```

Types:

- Circular singly linked list.
- Circular doubly linked list.

**Applications:**

- Round-robin scheduling.
- Circular buffers.
- Repeating playlists.
- Resource allocation.

### **Linked List vs Array**

| Property             | Array                    | Linked List                  |
| -------------------- | ------------------------ | ---------------------------- |
| Memory               | Contiguous               | Non-contiguous               |
| Index access         | \\(O(1)\\)               | \\(O(n)\\)                   |
| Search               | \\(O(n)\\)               | \\(O(n)\\)                   |
| Insert at beginning  | \\(O(n)\\)               | \\(O(1)\\)                   |
| Delete at beginning  | \\(O(n)\\)               | \\(O(1)\\)                   |
| Cache locality       | Usually good             | Usually poor                 |
| Extra pointer memory | No                       | Yes                          |
| Resizing             | May require reallocation | Nodes allocated individually |

**Important:** Linked lists do not automatically outperform arrays for insertion and deletion. Finding the insertion or deletion position may itself take \\(O(n)\\), and allocation and cache costs matter.

**Recall:** *Array = contiguous; linked list = connected nodes.*

## **4.4 Stacks**

### **Stack ADT**

**Definition:** A stack is a linear data structure that follows **LIFO (Last In, First Out)**.

```
        PUSH
          |
          v
       +------+
TOP -> |  30  |  <- Last inserted
       +------+
       |  20  |
       +------+
       |  10  |
       +------+

          |
         POP
          v
       Removes 30
```

**Core operations:**

| Operation | Meaning             | Typical complexity |
| --------- | ------------------- | ------------------ |
| Push      | Insert at top       | \\(O(1)\\)         |
| Pop       | Remove top          | \\(O(1)\\)         |
| Peek/Top  | Read top            | \\(O(1)\\)         |
| IsEmpty   | Check whether empty | \\(O(1)\\)         |

### **Stack Implementations**

- Array-based stack.
- Dynamic-array stack.
- Linked-list stack.

### **Stack Applications**

1. Function call management.
2. Recursion and call stacks.
3. Expression evaluation.
4. Parentheses matching.
5. Undo and redo operations.
6. Depth-first search.
7. Backtracking.
8. Syntax parsing.

### **Expression Notations**

**Infix:** Operator between operands.

```
A + B
```

**Prefix:** Operator before operands.

```
+ A B
```

**Postfix:** Operator after operands.

```
A B +
```

Example:

```
Infix:    (A + B) * C
Postfix:  A B + C *
Prefix:   * + A B C
```

Stacks are commonly used to convert and evaluate expressions while respecting operator precedence and associativity.

### **Stack Overflow and Underflow**

- **Overflow:** Attempting to push into a full fixed-capacity stack.
- **Underflow:** Attempting to pop from an empty stack.

**Recall:** *Stack = LIFO = push and pop.*

## **4.5 Queues**

### **Queue ADT**

**Definition:** A queue is a linear data structure following **FIFO (First In, First Out)**.

```
DEQUEUE                         ENQUEUE
   |                               |
   v                               v
+------+-----+-----+-----+------+
|      | 10  | 20  | 30  |      |
+------+-----+-----+-----+------+
   ^
 FRONT                         REAR
```

**Core operations:**

| Operation  | Meaning           | Complexity |
| ---------- | ----------------- | ---------- |
| Enqueue    | Insert at rear    | \\(O(1)\\) |
| Dequeue    | Remove from front | \\(O(1)\\) |
| Front/Peek | Read front        | \\(O(1)\\) |
| IsEmpty    | Check empty state | \\(O(1)\\) |

### **Circular Queue**

A circular queue reuses available array positions by wrapping indices around.

\\[ next(i) = (i+1) \bmod C \\]

where \\(C\\) is capacity.

```
       +----+----+----+----+----+
       | 40 | 50 |    | 20 | 30 |
       +----+----+----+----+----+
          ^               ^
         REAR           FRONT
```

Circular queues are useful when memory capacity is fixed and repeated insertion/deletion is expected.

### **Deque**

**Deque (Double-Ended Queue):** Allows insertion and removal at both ends.

Operations:

- Insert front.
- Insert rear.
- Delete front.
- Delete rear.

Applications include sliding-window algorithms, scheduling, and caching.

### **Priority Queue**

A priority queue removes elements according to priority rather than insertion order.

Example:

```
Tasks:
A = priority 3
B = priority 1
C = priority 5

Removal order:
C -> A -> B
```

A common implementation is a binary heap.

### **Queue Applications**

- CPU and process scheduling.
- Network packet buffering.
- Message brokers.
- Breadth-first search.
- Producer-consumer systems.
- Print queues.
- Asynchronous task processing.

**Recall:** *Queue = FIFO; deque = both ends; priority queue = priority-based removal.*

## **4.6 Hash Tables**

### **Hashing Fundamentals**

**Definition:** A hash table stores key-value pairs using a hash function to map keys to positions in an underlying array.

\\[ index = h(key) \bmod m \\]

where:

- \\(h(key)\\) is the hash value.
- \\(m\\) is the number of table slots.
- `index` identifies a storage position.

```
Key: "user123"
       |
       v
 Hash Function
       |
       v
 Index = 4
       |
       v
+-------+-------+-------+-------+-------+
|       |       |       |       |       |
+-------+-------+-------+-------+-------+
                                ^
                                |
                           Stored entry
```

### **Hash Functions**

A good hash function should:

- Be deterministic for a given key and hash configuration.
- Distribute keys evenly.
- Be efficient to compute.
- Minimize collisions.

**Collision:** Two different keys produce the same table index.

\\[ h(k_1) = h(k_2), \quad k_1 \neq k_2 \\]

### **Collision Resolution**

#### **1. Separate Chaining**

Each table slot stores a collection of entries.

```
Index 0 -> [A] -> [D] -> NULL
Index 1 -> [B] -> NULL
Index 2 -> [C] -> [E] -> NULL
```

#### **2. Open Addressing**

All entries are stored directly in the table. On collision, another position is searched.

Methods:

- Linear probing.
- Quadratic probing.
- Double hashing.

**Linear probing:**

\\[ index_i = (h(k)+i)\bmod m \\]

**Quadratic probing:**

\\[ index_i = (h(k)+c_1i+c_2i^2)\bmod m \\]

**Double hashing:**

\\[ index_i = (h_1(k)+i h_2(k))\bmod m \\]

### **Load Factor**

\\[ \alpha = \frac{n}{m} \\]

where:

- \\(n\\) = number of stored entries.
- \\(m\\) = table capacity.

A high load factor generally increases collision and probing costs.

Hash tables commonly resize and rehash when the load factor reaches an implementation-specific threshold.

### **Hash Table Complexity**

| Operation | Average    | Worst case |
| --------- | ---------- | ---------- |
| Search    | \\(O(1)\\) | \\(O(n)\\) |
| Insert    | \\(O(1)\\) | \\(O(n)\\) |
| Delete    | \\(O(1)\\) | \\(O(n)\\) |

### **Hashing vs Cryptographic Hashing**

These are related but distinct concepts.

| Property             | Hash-table hash         | Cryptographic hash             |
| -------------------- | ----------------------- | ------------------------------ |
| Main purpose         | Fast indexing           | Integrity and security         |
| Speed                | Usually very fast       | Designed for secure processing |
| Collision resistance | Not necessarily         | Important security property    |
| Typical examples     | Runtime-specific hashes | SHA-256, SHA-3                 |

**Important:** A hash table's ordinary hash function is not a password-storage mechanism. Passwords require purpose-built password hashing algorithms.

### **Applications**

- Dictionaries and maps.
- Caches.
- Symbol tables.
- Database indexes.
- Deduplication.
- Sets and membership lookup.

**Recall:** *Hash function maps keys to positions; collisions require resolution.*

## **4.7 Trees and Tree Traversal**

### **Tree Fundamentals**

**Definition:** A tree is a hierarchical data structure consisting of nodes connected by edges.

A tree is commonly defined as a connected acyclic graph.

```
              A
             / \
            B   C
           / \   \
          D   E   F
```

**Terminology:**

| Term          | Meaning                               |
| ------------- | ------------------------------------- |
| Root          | Topmost node                          |
| Parent        | Node directly above another           |
| Child         | Node directly below another           |
| Sibling       | Nodes with the same parent            |
| Leaf          | Node with no children                 |
| Internal node | Node with at least one child          |
| Depth         | Number of edges from root             |
| Height        | Maximum distance to a descendant leaf |
| Subtree       | A node and its descendants            |
| Degree        | Number of children of a node          |

### **Binary Trees**

A binary tree allows each node to have at most two children.

```
              10
             /  \
            5    20
           / \   / \
          2   7 15  30
```

Types:

- **Full binary tree:** Every node has either zero or two children.
- **Complete binary tree:** All levels are full except possibly the last, which is filled from left to right.
- **Perfect binary tree:** Every internal node has two children and all leaves are at the same depth.
- **Balanced binary tree:** Height remains logarithmic in the number of nodes, according to the balance definition.
- **Degenerate tree:** Every internal node has only one child.

### **Binary Tree Properties**

For a perfect binary tree with root at level zero:

\\[ Nodes = 2^{h+1}-1 \\]

where \\(h\\) is the height.

The maximum number of nodes at level \\(d\\) is:

\\[ 2^d \\]

A binary tree with \\(n\\) nodes has \\(n-1\\) edges, assuming it is nonempty.

### **Tree Traversals**

Traversal means visiting nodes in a defined order.

Consider:

```
              A
             / \
            B   C
           / \   \
          D   E   F
```

**Preorder (Root, Left, Right):**

```
A -> B -> D -> E -> C -> F
```

**Inorder (Left, Root, Right):**

```
D -> B -> E -> A -> C -> F
```

**Postorder (Left, Right, Root):**

```
D -> E -> B -> F -> C -> A
```

**Level-order (Breadth-first):**

```
A -> B -> C -> D -> E -> F
```

| Traversal   | Typical use                             |
| ----------- | --------------------------------------- |
| Preorder    | Copying or serializing a tree           |
| Inorder     | Sorted output from a BST                |
| Postorder   | Deleting or evaluating expression trees |
| Level-order | Level-based processing                  |

**Recall:** *Pre = root first; In = root between; Post = root last.*

## **4.8 Binary Search Trees**

### **Binary Search Tree (BST)**

**Definition:** A binary search tree is a binary tree in which each node follows an ordering property:

- Keys in the left subtree are smaller than the node's key.
- Keys in the right subtree are greater than the node's key.

```
               50
              /  \
            30    70
           / \    / \
          20 40  60 80
```

The exact handling of duplicate keys depends on the implementation.

### **Operations**

**Search:**

1. Start at the root.
2. Compare the target with the current key.
3. Move left if smaller.
4. Move right if larger.
5. Stop when found or when reaching an empty child.

**Insertion:** Follow the search path and insert at the appropriate empty position.

**Deletion:** Three cases:

1. Leaf node: Remove directly.
2. One child: Replace the node with its child.
3. Two children: Replace using an inorder successor or predecessor, then remove the replacement node from its original position.

### **Complexity**

| Operation | Average/balanced | Worst case |
| --------- | ---------------- | ---------- |
| Search    | \\(O(\log n)\\)  | \\(O(n)\\) |
| Insert    | \\(O(\log n)\\)  | \\(O(n)\\) |
| Delete    | \\(O(\log n)\\)  | \\(O(n)\\) |
| Traversal | \\(O(n)\\)       | \\(O(n)\\) |

A BST can become skewed:

```
10
  \
   20
     \
      30
        \
         40
```

This produces linear height and poor performance.

Balanced search trees address this problem.

**Recall:** *BST = left smaller, right greater.*

## **4.9 Balanced Search Trees**

### **AVL Trees**

**Definition:** An AVL tree is a self-balancing binary search tree in which the heights of the left and right subtrees of every node differ by at most one.

Balance factor:

\\[ BF(node) = Height(left)-Height(right) \\]

For a valid AVL node:

\\[ BF \in \\{-1,0,1\\} \\]

When insertion or deletion causes imbalance, rotations restore the AVL property.

**Rotation types:**

| Case | Correction                         |
| ---- | ---------------------------------- |
| LL   | Right rotation                     |
| RR   | Left rotation                      |
| LR   | Left rotation, then right rotation |
| RL   | Right rotation, then left rotation |

**Complexity:** Search, insertion, and deletion are \\(O(\log n)\\).

### **Red-Black Trees**

A red-black tree is a self-balancing BST using node colors and structural rules.

Core properties:

1. Every node is red or black.
2. The root is black.
3. Null leaves are treated as black.
4. A red node cannot have a red child.
5. Every path from a node to its descendant null leaves has the same number of black nodes.

These constraints keep the tree height logarithmic.

**Applications:** Ordered maps and sets, standard libraries, and operating-system structures.

### **AVL vs Red-Black Trees**

| Property    | AVL                          | Red-Black                     |
| ----------- | ---------------------------- | ----------------------------- |
| Balance     | More strict                  | Less strict                   |
| Search      | Often shallower              | Logarithmic                   |
| Updates     | May require more rebalancing | Often fewer rotations         |
| Typical use | Search-heavy workloads       | Mixed search/update workloads |

### **B-Trees**

**Definition:** A B-tree is a balanced multiway search tree designed to reduce disk and storage accesses.

A node can contain multiple sorted keys and multiple child pointers.

```
                 [20 | 40]
                /    |    \
          [5|10] [25|30] [50|60]
```

Properties:

- All leaves are at the same depth.
- Nodes can contain multiple keys.
- Keys partition child key ranges.
- The tree remains balanced through splitting, merging, and redistribution.

**Why B-trees matter:** Storage devices are accessed in blocks or pages. A B-tree can store many keys in one page, reducing the number of storage operations.

### **B+ Trees**

A B+ tree is a variation in which:

- Internal nodes primarily guide search.
- Actual records or record pointers are stored at leaf level.
- Leaves are commonly linked for sequential access.

```
              [20 | 40]
             /    |    \
            /     |     \
        [5,10] [20,30] [40,50,60]
           <---- linked leaves ---->
```

**Applications:**

- Database indexes.
- Filesystems.
- Storage engines.
- Range queries.

**Recall:** *AVL and red-black trees balance memory-oriented search; B-trees optimize page-oriented storage.*

## **4.10 Heaps and Priority Queues**

### **Binary Heap**

**Definition:** A binary heap is a complete binary tree satisfying the heap-order property.

Types:

- **Min-heap:** Parent key is less than or equal to its children.
- **Max-heap:** Parent key is greater than or equal to its children.

Min-heap example:

```
               5
              / \
             9   8
            / \ / \
           12 15 10 20
```

The root contains the minimum element.

### **Array Representation**

For a zero-indexed binary heap:

- Parent: \\(\lfloor(i-1)/2\rfloor\\)
- Left child: \\(2i+1\\)
- Right child: \\(2i+2\\)

```
Tree:

          5
         / \
        9   8
       / \
      12 15

Array:
[5, 9, 8, 12, 15]
```

### **Heap Operations**

| Operation               | Complexity      |
| ----------------------- | --------------- |
| Peek minimum/maximum    | \\(O(1)\\)      |
| Insert                  | \\(O(\log n)\\) |
| Extract minimum/maximum | \\(O(\log n)\\) |
| Build heap from array   | \\(O(n)\\)      |
| Search arbitrary value  | \\(O(n)\\)      |

### **Heapify**

Heapify restores the heap-order property by moving an element up or down the tree.

- **Sift-up:** Used after insertion.
- **Sift-down:** Used after extraction or replacement.

### **Heap Sort**

Heap sort uses a heap to sort elements.

Typical process:

1. Build a max-heap.
2. Exchange the root with the final unsorted element.
3. Reduce the heap size.
4. Restore heap order.
5. Repeat.

Complexity:

\\[ O(n\log n) \\]

Heap sort is in-place in its standard array implementation, but is not stable.

### **Specialized Heaps**

- Binomial heap.
- Fibonacci heap.
- Pairing heap.
- d-ary heap.
- Leftist heap.
- Skew heap.

These structures offer different tradeoffs for priority-queue operations, especially when meld or decrease-key operations are important.

**Recall:** *Heap = complete tree + priority at root.*

## **4.11 Tries and String Data Structures**

### **Trie (Prefix Tree)**

**Definition:** A trie stores strings by sharing common prefixes.

```
                 ROOT
                /    \
               C      D
               |      |
               A      O
              / \     |
             T   R    G
                 |    |
                 S    S

             CAT CARS DOGS
```

A node represents a prefix, and terminal markers indicate complete stored words.

**Operations:**

- Insert a word.
- Search for a word.
- Search for a prefix.
- Delete a word.
- Enumerate words sharing a prefix.

If a word has length \\(L\\), typical insertion and lookup take \\(O(L)\\), assuming efficient child navigation.

### **Trie Variants**

- Standard trie.
- Compressed trie.
- Radix tree.
- Patricia trie.
- Ternary search tree.
- Suffix trie.

### **Suffix Structures**

**Suffix array:** A sorted array of starting positions of all suffixes of a string.

**Suffix tree:** A compressed trie representing all suffixes.

**Suffix automaton:** A compact automaton representing substrings of a string.

**Applications:**

- Text indexing.
- Autocomplete.
- Spell checking.
- Search engines.
- DNA sequence analysis.
- Pattern matching.

### **String Matching Algorithms**

Although matching algorithms are often classified under algorithms, they rely heavily on string representations.

Important methods:

- Naive string matching.
- Knuth-Morris-Pratt (KMP).
- Boyer-Moore.
- Rabin-Karp.
- Aho-Corasick.

**Recall:** *Trie = prefix-oriented storage; suffix structures = substring-oriented processing.*

## **4.12 Graph Data Structures**

### **Graph Representation**

A graph is commonly represented as:

\\[ G=(V,E) \\]

where \\(V\\) is the vertex set and \\(E\\) is the edge set.

Example:

```
       A ----- B
       |       |
       |       |
       C ----- D
```

### **Adjacency Matrix**

A two-dimensional matrix records whether an edge exists between two vertices.

For an undirected graph:

```
      A B C D
    +--------
A   | 0 1 1 0
B   | 1 0 0 1
C   | 1 0 0 1
D   | 0 1 1 0
```

Space complexity:

\\[ O(V^2) \\]

Advantages:

- Edge lookup in \\(O(1)\\).
- Convenient for dense graphs.
- Simple representation.

Disadvantages:

- High memory use for sparse graphs.
- Iterating neighbors can take \\(O(V)\\).

### **Adjacency List**

Each vertex stores a list of its neighbors.

```
A -> B -> C
B -> A -> D
C -> A -> D
D -> B -> C
```

Space complexity:

\\[ O(V+E) \\]

Advantages:

- Efficient for sparse graphs.
- Neighbor iteration is efficient.
- Common in graph algorithms.

### **Edge List**

Stores a collection of edges:

```
(A, B)
(A, C)
(B, D)
(C, D)
```

Space complexity:

\\[ O(E) \\]

Useful for edge-centric algorithms such as Kruskal's minimum spanning tree algorithm.

### **Representation Comparison**

| Representation   | Space        | Edge lookup                   | Best suited for |
| ---------------- | ------------ | ----------------------------- | --------------- |
| Adjacency matrix | \\(O(V^2)\\) | \\(O(1)\\)                    | Dense graphs    |
| Adjacency list   | \\(O(V+E)\\) | Depends on neighbor structure | Sparse graphs   |
| Edge list        | \\(O(E)\\)   | \\(O(E)\\)                    | Edge processing |

### **Specialized Graph Structures**

- Directed acyclic graphs (DAGs).
- Weighted graphs.
- Bipartite graphs.
- Trees and forests.
- Flow networks.
- Multigraphs.
- Hypergraphs.

**Recall:** *Matrix for fast edge lookup; list for sparse graphs; edge list for edge processing.*

## **4.13 Disjoint Set Union**

### **Union-Find**

**Definition:** Disjoint Set Union (DSU), also called Union-Find, maintains a collection of non-overlapping sets.

It supports:

- `make-set(x)`: Create a set.
- `find(x)`: Find the representative of the set containing \\(x\\).
- `union(x,y)`: Merge the sets containing \\(x\\) and \\(y\\).

### **Conceptual Structure**

```
Initially:

{A}  {B}  {C}  {D}

Union(A,B):

{A,B}  {C}  {D}

Union(C,D):

{A,B}  {C,D}

Union(B,C):

{A,B,C,D}
```

### **Optimizations**

**Path compression:** During `find`, update nodes to point closer to the representative.

**Union by rank or size:** Attach the smaller or shallower tree under the larger or deeper one.

With both optimizations, operations have near-constant amortized complexity:

\\[ O(\alpha(n)) \\]

where \\(\alpha(n)\\) is the inverse Ackermann function, which grows extremely slowly.

### **Applications**

- Kruskal's minimum spanning tree algorithm.
- Dynamic connectivity.
- Connected component maintenance.
- Network clustering.
- Equivalence class management.

**Recall:** *Find identifies a component; union merges components.*

## **4.14 Specialized and Probabilistic Data Structures**

### **Bloom Filter**

**Definition:** A Bloom filter is a space-efficient probabilistic structure used to test whether an element may belong to a set.

It uses:

- A bit array.
- Multiple hash functions.

```
Element
   |
   v
Hash functions
   |
   +----> Bit 2 = 1
   +----> Bit 5 = 1
   +----> Bit 8 = 1

Bit array:
[0, 1, 1, 0, 1, 1, 0, 0, 1, 0]
```

**Properties:**

- False positives are possible.
- False negatives are not possible in a standard Bloom filter, assuming no deletion and correct operation.
- Memory use can be much lower than storing all elements.

**Applications:**

- Cache filtering.
- Database storage systems.
- Web crawlers.
- Network systems.
- Distributed services.

### **Counting Bloom Filter**

Uses counters instead of bits, allowing deletion with suitable counter management.

### **Cuckoo Filter**

A probabilistic membership structure using fingerprints and cuckoo-style relocation.

It supports deletion and can offer useful practical tradeoffs compared with Bloom filters.

### **Count-Min Sketch**

**Definition:** A Count-Min Sketch estimates the frequency of elements in a stream.

It uses multiple hash functions and a matrix of counters.

- Space-efficient.
- Estimates frequencies.
- May overestimate counts.
- Does not normally underestimate when counters are maintained correctly.

Applications:

- Network traffic analysis.
- Heavy-hitter detection.
- Streaming analytics.
- Large-scale monitoring.

### **HyperLogLog**

**Definition:** A probabilistic structure for estimating the number of distinct elements in a large dataset.

It estimates cardinality without storing every unique element.

Applications:

- Website visitor estimation.
- Distinct user counts.
- Large-scale analytics.
- Distributed telemetry.

### **Other Specialized Structures**

| Structure     | Purpose                               |
| ------------- | ------------------------------------- |
| Segment tree  | Range queries and updates             |
| Fenwick tree  | Prefix sums and point updates         |
| Sparse table  | Static range queries                  |
| Interval tree | Interval searching                    |
| R-tree        | Spatial indexing                      |
| k-d tree      | Multidimensional spatial search       |
| Quad tree     | Two-dimensional spatial subdivision   |
| Octree        | Three-dimensional spatial subdivision |
| Skip list     | Probabilistic ordered search          |
| Rope          | Efficient operations on long strings  |
| Piece table   | Text-editor document representation   |
| LSM tree      | Write-optimized storage               |
| Merkle tree   | Hash-based integrity verification     |

**Recall:** *Probabilistic structures trade exactness for memory and speed.*

## **4.15 Range Query Data Structures**

### **Segment Tree**

**Definition:** A segment tree is a tree structure that supports queries and updates over intervals.

It is commonly used for:

- Range sum.
- Range minimum.
- Range maximum.
- Range greatest common divisor.
- More complex associative aggregate queries.

Example: Querying the sum of a subarray.

```
                 [1..8]
                /      \
            [1..4]    [5..8]
            /   \      /   \
         [1..2][3..4][5..6][7..8]
```

Typical complexity:

| Operation                          | Complexity            |
| ---------------------------------- | --------------------- |
| Build                              | \\(O(n)\\)            |
| Range query                        | \\(O(\log n)\\)       |
| Point update                       | \\(O(\log n)\\)       |
| Range update with lazy propagation | Often \\(O(\log n)\\) |

### **Lazy Propagation**

Lazy propagation postpones updates to child segments until they are needed.

It avoids repeatedly updating every element in a range.

### **Fenwick Tree**

**Fenwick Tree**, or Binary Indexed Tree, supports efficient prefix aggregation and point updates.

Typical operations:

- Prefix sum.
- Point update.
- Range sum using two prefix sums.

Complexity:

\\[ O(\log n) \\]

for updates and prefix queries.

### **Segment Tree vs Fenwick Tree**

| Property       | Segment Tree                                | Fenwick Tree          |
| -------------- | ------------------------------------------- | --------------------- |
| Implementation | More involved                               | Simpler               |
| Prefix sums    | Yes                                         | Yes                   |
| Range queries  | Flexible                                    | Commonly sums         |
| Range updates  | Supported with suitable design              | Supported in variants |
| Memory         | Typically \\(O(n)\\), often larger constant | \\(O(n)\\)            |
| Generality     | Higher                                      | More specialized      |

**Recall:** *Segment tree for flexible range operations; Fenwick for compact prefix aggregation.*

## **4.16 Spatial Data Structures**

Spatial structures organize data according to geometric position.

### **k-d Tree**

A k-dimensional tree recursively partitions points using alternating coordinate dimensions.

Example in two dimensions:

```
             Split by X
                 |
          +------+------+
          |             |
       Split Y       Split Y
          |             |
       Regions       Regions
```

Applications:

- Nearest-neighbor search.
- Spatial databases.
- Robotics.
- Computer graphics.
- Machine learning.

### **Quad Tree**

A quad tree recursively divides a two-dimensional region into four quadrants.

```
+----------+----------+
|          |          |
|    NW    |    NE    |
|          |          |
+----------+----------+
|          |          |
|    SW    |    SE    |
|          |          |
+----------+----------+
```

### **Octree**

An octree divides three-dimensional space into eight subregions.

Applications:

- 3D graphics.
- Collision detection.
- Point-cloud processing.
- Robotics and mapping.

### **R-Tree**

An R-tree organizes spatial objects using bounding rectangles.

It is widely used in spatial databases and geographic information systems.

**Recall:** *k-d trees partition points; quadtrees partition 2D space; octrees partition 3D space; R-trees index spatial regions.*

## **4.17 Database-Oriented Data Structures**

Database systems use specialized structures to balance storage efficiency, lookup speed, and update performance.

### **B-Tree and B+ Tree Indexes**

B-tree-based indexes reduce storage access by keeping multiple keys per page.

B+ trees are especially useful for:

- Equality lookup.
- Range scans.
- Ordered traversal.
- Composite indexes.

### **Hash Index**

A hash index maps keys to locations using hashing.

It is suitable for equality-oriented lookups, but generally does not support ordered range scans as naturally as a B+ tree.

### **LSM Tree**

**Log-Structured Merge Tree** is a storage structure designed for write-heavy workloads.

Basic architecture:

```
              Incoming Writes
                    |
                    v
              Memtable (RAM)
                    |
                 Flush
                    |
                    v
             Immutable SSTables
                    |
             Compaction Process
                    |
                    v
             Persistent Storage
```

Key components:

- Memtable.
- Write-ahead log (WAL).
- Sorted String Tables (SSTables).
- Bloom filters.
- Compaction.

**Advantages:**

- Efficient write throughput.
- Sequential storage writes.
- Suitable for large-scale key-value workloads.

**Tradeoffs:**

- Read amplification.
- Write amplification during compaction.
- Space amplification from overlapping data files.

### **Storage Engines**

| Engine or system | Common structural approach                |
| ---------------- | ----------------------------------------- |
| PostgreSQL       | B+ tree and other index types             |
| SQLite           | B-tree-based storage                      |
| RocksDB          | LSM tree                                  |
| LevelDB          | LSM tree                                  |
| Redis            | Multiple specialized in-memory structures |

**Recall:** *B+ trees favor ordered access; LSM trees favor write-intensive workloads.*

## **4.18 Memory Management and Data Structures**

Data structures are not only about logical organization. Their physical memory behavior is equally important.

### **Stack Memory and Heap Memory**

**Stack memory:**

- Commonly stores function frames and local variables.
- Managed through function-call conventions.
- Allocation and deallocation are generally efficient.
- Lifetime is often tied to function execution.

**Heap memory:**

- Supports dynamically allocated objects.
- Objects can outlive the function that created them.
- Requires explicit or automatic lifetime management.
- Allocation can involve additional overhead and fragmentation.

```
Process Memory
|
+-- Code / Text
|
+-- Static / Global Data
|
+-- Heap
|   +-- Dynamically allocated objects
|
+-- Stack
    +-- Function frames
    +-- Local variables
```

The precise memory layout depends on the operating system, compiler, runtime, and architecture.

### **Memory Allocation Strategies**

- Static allocation.
- Stack allocation.
- Heap allocation.
- Pool allocation.
- Arena allocation.
- Slab allocation.
- Region-based allocation.

### **Memory Fragmentation**

**Internal fragmentation:** Allocated memory contains unused space within allocated blocks.

**External fragmentation:** Free memory is divided into separate blocks, making large contiguous allocations difficult.

### **Cache Locality**

Modern processors use cache hierarchies to reduce memory access latency.

Two important concepts:

- **Spatial locality:** Nearby memory locations are likely to be accessed.
- **Temporal locality:** Recently accessed data is likely to be accessed again.

Arrays often perform well because of contiguous memory access.

Linked structures may incur cache misses due to scattered allocations.

### **Data-Oriented Design**

Data-oriented design organizes data around access patterns and processing needs.

Examples:

- Structure of Arrays (SoA).
- Array of Structures (AoS).
- Cache-friendly iteration.
- Batch processing.
- Memory pooling.

```
AoS:

[Object1: x,y,z] [Object2: x,y,z] [Object3: x,y,z]

SoA:

[x1, x2, x3]
[y1, y2, y3]
[z1, z2, z3]
```

**Recall:** *Logical complexity is not the whole performance story; memory layout matters.*

## **4.19 Concurrent and Thread-Safe Data Structures**

### **Concurrency Fundamentals**

A concurrent data structure supports operations from multiple threads or execution contexts.

Important concerns:

- Race conditions.
- Atomicity.
- Memory visibility.
- Ordering.
- Deadlocks.
- Starvation.
- Linearizability.

### **Thread-Safe Structures**

A thread-safe structure maintains correctness under concurrent access.

Common techniques:

- Mutexes.
- Read-write locks.
- Semaphores.
- Atomic operations.
- Condition variables.
- Lock-free algorithms.
- Wait-free algorithms.

### **Concurrent Queues**

Used in producer-consumer systems.

```
Producer A ----+
               |
Producer B ----+----> Concurrent Queue ----> Consumer
               |
Producer C ----+
```

Implementations may use:

- Mutex-protected queues.
- Bounded circular buffers.
- Lock-free linked queues.
- Multi-producer, multi-consumer queues.

### **Lock-Free and Wait-Free Structures**

**Lock-free:** The system as a whole guarantees that some operation completes in a finite number of steps, even if individual threads may starve.

**Wait-free:** Every operation completes in a bounded number of its own steps.

Wait-free guarantees are stronger and generally harder to implement.

### **Memory Reclamation**

Lock-free structures must safely reclaim memory after nodes are removed.

Common techniques:

- Hazard pointers.
- Epoch-based reclamation.
- Read-copy-update (RCU).
- Reference counting, where suitable.

**Recall:** *Thread safety requires both data correctness and memory-order correctness.*

## **4.20 Persistent and Immutable Data Structures**

### **Mutable vs Immutable**

**Mutable structure:** Its contents can change after creation.

**Immutable structure:** Its logical contents cannot be modified after creation.

Instead, updates produce new versions.

### **Persistent Data Structures**

A persistent data structure preserves previous versions after an update.

```
Version 1: [10, 20, 30]

Update 20 -> 25

Version 2: [10, 25, 30]

Version 1 remains available.
```

### **Structural Sharing**

Instead of copying everything, persistent structures reuse unchanged portions.

```
Version A:
       Root A
       /    \
     Left   Right

Version B:
       Root B
       /    \
   NewLeft  Right
```

The unchanged subtree is shared.

### **Common Types**

- Persistent linked lists.
- Persistent trees.
- Persistent hash maps.
- Immutable vectors.
- Functional red-black trees.
- Hash Array Mapped Tries (HAMTs).

### **Applications**

- Functional programming.
- Version control.
- Undo/redo systems.
- Concurrent software.
- Compiler intermediate representations.
- Transactional state management.

**Recall:** *Persistent structures preserve old versions through immutability and structural sharing.*

## **4.21 Choosing the Right Data Structure**

Selection should begin with the operations and constraints rather than the popularity of a structure.

### **Operation-Oriented Selection**

| Requirement                   | Suitable structure          |
| ----------------------------- | --------------------------- |
| Fast index access             | Array                       |
| Frequent insertions at head   | Linked list                 |
| LIFO processing               | Stack                       |
| FIFO processing               | Queue                       |
| Priority-based scheduling     | Heap                        |
| Fast key-value lookup         | Hash table                  |
| Ordered key-value lookup      | Balanced BST                |
| Prefix search                 | Trie                        |
| Range aggregation             | Segment tree / Fenwick tree |
| Connectivity tracking         | Disjoint Set Union          |
| Spatial lookup                | k-d tree / R-tree           |
| Approximate membership        | Bloom filter                |
| Approximate cardinality       | HyperLogLog                 |
| Write-heavy key-value storage | LSM tree                    |
| Persistent versions           | Persistent tree or vector   |

### **Decision Framework**

```
What operations dominate?
|
+-- Index-based access
|   +-- Array / Dynamic Array
|
+-- Insert and remove at ends
|   +-- Deque / Linked List
|
+-- Key lookup
|   +-- Hash Table
|   +-- Balanced Tree if ordering matters
|
+-- Priority processing
|   +-- Heap
|
+-- Hierarchical relationships
|   +-- Tree
|
+-- Network relationships
|   +-- Graph
|
+-- Prefix/string queries
|   +-- Trie
|
+-- Range queries
|   +-- Segment Tree / Fenwick Tree
|
+-- Membership at massive scale
    +-- Bloom Filter
```

### **Practical Selection Considerations**

Evaluate:

1. Required operations.
2. Expected data size.
3. Update frequency.
4. Search frequency.
5. Ordering requirements.
6. Memory constraints.
7. Cache locality.
8. Concurrency requirements.
9. Persistence requirements.
10. Worst-case guarantees.
11. Implementation complexity.
12. Platform and runtime behavior.

### **Example: Payment Terminal Transaction Queue**

A payment terminal may need to retain transactions while network connectivity is unavailable.

Potential design:

```
             New Transaction
                    |
                    v
             Transaction Queue
                    |
                    v
             Persistent Storage
                    |
                    v
             Network Available?
                 /       \
               No         Yes
               |           |
            Retain      Process
               |           |
               +------<----+
```

A practical implementation may combine:

- A queue for transaction ordering.
- A persistent storage layer for crash recovery.
- A hash index for transaction-ID lookup.
- A bounded capacity policy.
- Retry metadata and timestamps.

The queue itself does not guarantee durability. Persistent storage and recovery logic are needed to survive power loss or process crashes.

## **4.22 Data Structure Implementation in Major Languages**

Different languages provide different abstractions and memory-management models.

| Concept        | C                     | C++                   | Rust                         | Python                                |
| -------------- | --------------------- | --------------------- | ---------------------------- | ------------------------------------- |
| Dynamic array  | Manual allocation     | `std::vector`         | `Vec<T>`                     | `list`                                |
| Linked list    | Manual nodes          | `std::list`           | `LinkedList<T>`              | No standard built-in linked-list type |
| Stack          | Manual implementation | `std::stack`          | `Vec<T>` commonly            | `list`                                |
| Queue          | Manual / ring buffer  | `std::queue`          | `VecDeque<T>`                | `collections.deque`                   |
| Hash map       | Custom implementation | `std::unordered_map`  | `HashMap<K,V>`               | `dict`                                |
| Ordered map    | Custom tree           | `std::map`            | `BTreeMap<K,V>`              | No built-in equivalent                |
| Set            | Custom implementation | `std::set`            | `HashSet<T>` / `BTreeSet<T>` | `set`                                 |
| Priority queue | Custom heap           | `std::priority_queue` | `BinaryHeap<T>`              | `heapq`                               |
| Graph          | Custom representation | Custom representation | Custom representation        | Custom representation                 |

### **C**

C exposes low-level memory management and pointer manipulation.

Important concepts:

- Struct-based nodes.
- Pointer ownership conventions.
- `malloc`, `calloc`, `realloc`, and `free`.
- Array allocation.
- Manual memory reclamation.
- Buffer boundaries.

**Main learning value:** Understanding how data structures are built from memory primitives.

### **C++**

C++ provides both low-level control and the Standard Template Library.

Important containers:

- `std::vector`
- `std::array`
- `std::deque`
- `std::list`
- `std::forward_list`
- `std::map`
- `std::unordered_map`
- `std::set`
- `std::unordered_set`
- `std::priority_queue`

**Main learning value:** Understanding container guarantees, iterators, allocators, and performance.

### **Rust**

Rust combines high-level collections with ownership and borrowing rules.

Important collections:

- `Vec<T>`
- `VecDeque<T>`
- `LinkedList<T>`
- `HashMap<K,V>`
- `BTreeMap<K,V>`
- `HashSet<T>`
- `BTreeSet<T>`
- `BinaryHeap<T>`

**Main learning value:** Understanding ownership, borrowing, safe mutation, and memory guarantees.

### **Python**

Python provides convenient high-level data structures.

Important types:

- `list`
- `tuple`
- `dict`
- `set`
- `frozenset`
- `collections.deque`
- `heapq`
- `collections.Counter`
- `collections.defaultdict`

**Main learning value:** Choosing appropriate abstractions and understanding implementation costs behind convenient operations.

## **4.23 Testing and Correctness of Data Structures**

A data structure must satisfy its invariants under every valid operation.

### **Invariants**

An invariant is a property that must remain true throughout the structure's operation.

Examples:

| Structure  | Important invariant                                         |
| ---------- | ----------------------------------------------------------- |
| Stack      | Top identifies the most recently inserted remaining element |
| Queue      | Front identifies the earliest remaining element             |
| BST        | Left and right subtrees preserve key ordering               |
| AVL tree   | Balance factor remains within allowed bounds                |
| Heap       | Parent-child heap-order property holds                      |
| Hash table | Keys remain reachable under collision rules                 |
| DSU        | Each element belongs to exactly one component               |

### **Testing Methods**

**Unit testing:** Test individual operations.

**Property-based testing:** Generate many inputs and verify general properties.

**Fuzz testing:** Provide unusual or malformed inputs to uncover defects.

**Differential testing:** Compare one implementation with a trusted reference implementation.

**Stress testing:** Test large inputs and long operation sequences.

**Invariant checking:** Verify structural properties after operations.

### **Important Test Cases**

For each data structure, test:

- Empty structure.
- One element.
- Multiple elements.
- Duplicate values.
- Boundary indices.
- Full capacity.
- Repeated insertion and deletion.
- Invalid operations.
- Large datasets.
- Randomized operation sequences.

### **Example: Stack Testing**

```
1. Create empty stack.
2. Verify IsEmpty = true.
3. Push 10.
4. Push 20.
5. Verify Peek = 20.
6. Pop.
7. Verify popped value = 20.
8. Verify Peek = 10.
9. Pop.
10. Verify stack is empty.
11. Verify pop on empty stack is handled safely.
```

### **Memory Safety**

For low-level implementations, also test:

- Buffer overflows.
- Use-after-free.
- Double-free.
- Memory leaks.
- Dangling pointers.
- Integer overflow in allocation-size calculations.
- Invalid pointer arithmetic.

Useful tools include:

- AddressSanitizer.
- UndefinedBehaviorSanitizer.
- Valgrind.
- Rust's compiler and ownership checks.
- Property-testing frameworks.

**Recall:** *Correctness means preserving invariants, not merely producing expected output for normal inputs.*

## **4.24 Advanced Data Structure Topics**

### **Succinct Data Structures**

Represent data using close to the information-theoretic minimum number of bits while supporting useful operations.

Examples:

- Succinct bit vectors.
- Rank/select structures.
- Succinct trees.
- Wavelet trees.

**Applications:** Compressed indexes, information retrieval, and large-scale text processing.

### **Wavelet Trees**

A wavelet tree represents sequences using hierarchical partitions of values.

It supports operations such as:

- Range frequency.
- Range quantile.
- Rank.
- Select.

### **Persistent Segment Trees**

A persistent segment tree preserves previous versions after updates.

Applications:

- Historical range queries.
- Versioned arrays.
- Competitive programming.
- Offline query processing.

### **Van Emde Boas Trees**

A specialized structure for integer keys from a bounded universe.

Under suitable assumptions, it supports operations such as predecessor, successor, insertion, and deletion in \\(O(\log\log U)\\), where \\(U\\) is the universe size.

### **Cache-Oblivious Data Structures**

Designed to perform well across memory hierarchies without explicitly depending on a particular cache size or block size.

Examples include cache-oblivious search trees and layouts for efficient traversal.

### **External-Memory Data Structures**

Designed for datasets larger than main memory.

They optimize disk or block transfers rather than only CPU operations.

Examples:

- B-trees.
- External-memory priority queues.
- Buffer trees.
- External-memory graph structures.

### **Distributed Data Structures**

Data structures whose state is distributed across multiple machines.

Important examples:

- Distributed hash tables.
- Distributed queues.
- CRDT-based sets and maps.
- Distributed indexes.
- Consistent-hashing rings.

They must address:

- Network failures.
- Replication.
- Consistency.
- Partitioning.
- Concurrent updates.
- Recovery.

### **CRDTs**

**Conflict-Free Replicated Data Types** are distributed data types designed to converge under defined conditions despite concurrent updates and message reordering.

Common categories:

- State-based CRDTs.
- Operation-based CRDTs.

Examples:

- Grow-only sets.
- Grow-only counters.
- Observed-remove sets.
- Last-writer-wins registers.

**Why they matter:** They support collaborative and distributed applications where replicas may update independently.

### **Data Structures for AI and Scientific Computing**

Specialized representations include:

- Dense tensors.
- Sparse matrices.
- Compressed Sparse Row (CSR).
- Compressed Sparse Column (CSC).
- Coordinate (COO) format.
- Tensor storage formats.
- Spatial indexes.
- Computational graphs.

Sparse matrix example:

```
Dense:

0  0  5  0
2  0  0  0
0  0  0  7
0  3  0  0

Sparse representation:
(row, column, value)

(0, 2, 5)
(1, 0, 2)
(2, 3, 7)
(3, 1, 3)
```

Sparse representations avoid storing large numbers of zero values.

**Recall:** *Advanced structures optimize memory, storage, concurrency, or specialized queries.*

## **4.25 Data Structures — Practical Learning and Mastery**

### **Recommended Practical Sequence**

| Stage | Topic                    | Practical objective                                    |
| ----- | ------------------------ | ------------------------------------------------------ |
| 1     | Arrays                   | Implement search, insertion, deletion                  |
| 2     | Dynamic arrays           | Implement resizing and capacity management             |
| 3     | Linked lists             | Implement singly and doubly linked lists               |
| 4     | Stacks                   | Implement stack and expression evaluation              |
| 5     | Queues                   | Implement circular queue and deque                     |
| 6     | Hash tables              | Implement collision resolution                         |
| 7     | Trees                    | Implement traversals and recursive operations          |
| 8     | BST                      | Implement insertion, search, deletion                  |
| 9     | Balanced trees           | Understand rotations and balancing                     |
| 10    | Heaps                    | Implement priority queue and heap sort                 |
| 11    | Tries                    | Implement prefix search and autocomplete               |
| 12    | Graphs                   | Implement adjacency list and matrix                    |
| 13    | DSU                      | Implement union-find optimizations                     |
| 14    | Range structures         | Implement segment tree and Fenwick tree                |
| 15    | Probabilistic structures | Implement Bloom filter and Count-Min Sketch            |
| 16    | Specialized structures   | Explore spatial, persistent, and concurrent structures |

### **Suggested Projects**

1. **Memory-managed collection library:** Implement arrays, linked lists, stacks, and queues in C.
2. **Generic collection library:** Implement reusable containers in Rust.
3. **Dictionary and cache:** Combine hash maps, linked structures, and eviction policies.
4. **Expression evaluator:** Use stacks and trees to parse and evaluate expressions.
5. **Autocomplete engine:** Use tries and frequency-based ranking.
6. **File indexer:** Use trees and hash maps to organize metadata.
7. **Network graph analyzer:** Use graph representations and traversal.
8. **Range-query engine:** Use segment trees and Fenwick trees.
9. **Streaming analytics:** Use Bloom filters, HyperLogLog, and Count-Min Sketch.
10. **Persistent key-value store:** Explore B+ trees or LSM trees.
11. **Concurrent task queue:** Explore synchronization and safe memory reclamation.
12. **Sparse matrix library:** Implement CSR and COO representations.

### **Mastery Checklist**

- Explain ADTs and distinguish them from implementations.
- Analyze time and space complexity.
- Implement arrays and dynamic arrays.
- Understand pointer-based linked structures.
- Implement stacks, queues, and deques.
- Understand hashing and collision resolution.
- Implement binary trees and traversals.
- Implement a binary search tree.
- Explain AVL and red-black balancing.
- Understand B-trees and B+ trees.
- Implement heaps and priority queues.
- Understand tries and string indexes.
- Represent graphs using multiple approaches.
- Implement disjoint set union.
- Understand range-query structures.
- Explain probabilistic data structures.
- Understand cache locality and memory allocation.
- Explain concurrent and persistent structures.
- Select structures based on workload requirements.
- Test implementations using invariants and edge cases.

## **4.26 Quick Reference**

| Structure       | Primary purpose               | Typical key operation              |
| --------------- | ----------------------------- | ---------------------------------- |
| Array           | Indexed storage               | Access \\(O(1)\\)                  |
| Dynamic array   | Resizable indexed storage     | Append \\(O(1)\\) amortized        |
| Linked list     | Node-based sequential storage | Insert after known node \\(O(1)\\) |
| Stack           | LIFO processing               | Push/pop \\(O(1)\\)                |
| Queue           | FIFO processing               | Enqueue/dequeue \\(O(1)\\)         |
| Deque           | Both-end processing           | End operations \\(O(1)\\)          |
| Hash table      | Key-based lookup              | Average lookup \\(O(1)\\)          |
| BST             | Ordered key storage           | Average lookup \\(O(\log n)\\)     |
| AVL tree        | Strictly balanced search      | Lookup \\(O(\log n)\\)             |
| Red-black tree  | Balanced search and updates   | Lookup \\(O(\log n)\\)             |
| B+ tree         | Storage-oriented indexing     | Search \\(O(\log n)\\)             |
| Heap            | Priority management           | Extract priority \\(O(\log n)\\)   |
| Trie            | Prefix lookup                 | Lookup \\(O(L)\\)                  |
| Graph           | Relationship modeling         | Traversal \\(O(V+E)\\)             |
| DSU             | Dynamic connectivity          | Near \\(O(1)\\) amortized          |
| Segment tree    | Range queries                 | Query \\(O(\log n)\\)              |
| Fenwick tree    | Prefix aggregation            | Query \\(O(\log n)\\)              |
| Bloom filter    | Approximate membership        | Fast probabilistic lookup          |
| HyperLogLog     | Distinct count estimation     | Compact cardinality estimate       |
| LSM tree        | Write-optimized storage       | Workload-dependent                 |
| R-tree          | Spatial indexing              | Spatial search                     |
| Persistent tree | Versioned data                | Structure-dependent                |

## **Final Recall**

- **Array:** Fast indexing.
- **Linked list:** Pointer-connected nodes.
- **Stack:** LIFO.
- **Queue:** FIFO.
- **Hash table:** Key-to-index mapping.
- **Tree:** Hierarchical relationships.
- **BST:** Ordered binary search.
- **AVL / Red-Black:** Balanced search trees.
- **B+ Tree:** Database and storage indexing.
- **Heap:** Priority management.
- **Trie:** Prefix searching.
- **Graph:** General relationships.
- **DSU:** Connectivity and set merging.
- **Segment Tree:** Range queries.
- **Fenwick Tree:** Prefix aggregates.
- **Bloom Filter:** Approximate membership.
- **HyperLogLog:** Approximate distinct counting.
- **LSM Tree:** Write-optimized storage.
- **Persistent Structures:** Preserve previous versions.
- **Concurrent Structures:** Support multiple execution contexts safely.

**Core takeaway:** Learn the operations, invariants, complexity, memory layout, and tradeoffs of each structure. Understanding these principles is more important than memorizing a list of implementations.