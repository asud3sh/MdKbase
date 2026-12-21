# 5. ALGORITHMS

## 5.1 Foundations of Algorithms

### 5.1.1 Definition and Core Concepts

**Definition:** An algorithm is a finite, well-defined sequence of computational steps that transforms input into output to solve a specified problem.

An algorithm describes *how to solve a problem*, independently of the programming language or hardware used to implement it.

**Core properties:**

1. **Input:** Accepts zero or more inputs.
2. **Output:** Produces at least one result.
3. **Definiteness:** Each operation is precisely specified.
4. **Finiteness:** Terminates after a finite number of steps for inputs within its defined domain.
5. **Effectiveness:** Each operation is executable.
6. **Correctness:** Produces the required result for valid inputs.

**Algorithm versus program:**

| Algorithm | Program |
|---|---|
| Abstract computational procedure | Concrete implementation |
| Language-independent | Written in a programming language |
| Focuses on logic and correctness | Includes implementation details |
| Analyzed mathematically | Tested and executed on hardware |

### 5.1.2 Problem Formulation

Before designing an algorithm, identify:

- Input domain and constraints.
- Required output.
- Valid and invalid input conditions.
- Optimization objective, if any.
- Constraints on time and memory.
- Whether exact or approximate output is acceptable.
- Whether inputs arrive all at once or continuously.
- Whether computation is sequential, parallel or distributed.

**Problem types:**

| Type | Objective | Example |
|---|---|---|
| Decision | Return yes/no | Is a graph connected? |
| Search | Find a valid object | Find a path |
| Optimization | Find the best object | Minimum-cost path |
| Counting | Count valid objects | Number of spanning trees |
| Enumeration | Generate all valid objects | All permutations |
| Verification | Check a proposed solution | Verify a certificate |
| Approximation | Find a sufficiently good solution | Approximate TSP |
| Prediction | Estimate an unknown outcome | Learned runtime or output prediction |

A single mathematical problem can have several formulations. For example, finding a minimum-cost path is an optimization problem, while asking whether a path exists below a specified cost is a decision problem.

### 5.1.3 Algorithm Correctness

An algorithm is correct if it produces the specified output for every valid input and terminates according to its specification.

**Correctness techniques:**

- Mathematical induction.
- Loop invariants.
- Preconditions and postconditions.
- Invariants over recursive calls.
- Exchange arguments.
- Contradiction.
- Proof by construction.
- Reduction-based reasoning.

**Loop invariant:** A property that remains true before and after every iteration of a loop.

Three steps for proving a loop invariant:

1. Initialization: It holds before the first iteration.
2. Maintenance: Each iteration preserves it.
3. Termination: It implies the required result when the loop ends.

**Example — insertion sort:**

At the beginning of iteration `i`, the prefix before position `i` is sorted and contains the same elements as the original prefix.

After inserting the next element into the correct position, the invariant remains true.

### 5.1.4 Preconditions, Postconditions and Hoare Logic

A program operation can be described using a Hoare triple:

\[
\{P\}\ C\ \{Q\}
\]

Where:

- \(P\): Precondition.
- \(C\): Program command.
- \(Q\): Postcondition.

It means that if \(P\) holds and command \(C\) terminates, then \(Q\) holds.

Example:

```text
Precondition:
    Array A is sorted in ascending order.

Command:
    BinarySearch(A, target)

Postcondition:
    Returns an index containing target,
    or reports that target is absent.
```

**Why it matters:** Correctness specifications are especially important in cryptographic software, payment processing, safety-critical systems and security-sensitive algorithms.

### 5.1.5 Algorithmic Paradigms

A paradigm is a general strategy for constructing algorithms.

| Paradigm | Strategy | Representative problems |
|---|---|---|
| Brute force | Enumerate possibilities | Exhaustive search |
| Divide and conquer | Split, solve and combine | Merge sort |
| Decrease and conquer | Reduce to a smaller instance | Binary search |
| Transform and conquer | Change problem representation | Heap sort |
| Greedy | Make justified local choices | Huffman coding |
| Dynamic programming | Reuse overlapping subproblems | Knapsack |
| Backtracking | Explore and undo choices | N-Queens |
| Branch and bound | Prune using objective bounds | TSP |
| Meet in the middle | Split search into two halves | Subset sum |
| Randomized | Use random choices | Randomized quicksort |
| Approximation | Find provably near-optimal solutions | Metric TSP |
| Local search | Iteratively improve candidates | Simulated annealing |
| Online algorithms | Decide without future knowledge | Paging |
| Parameterized algorithms | Exploit small parameters | Vertex cover |
| Algebraic algorithms | Use mathematical transformations | FFT |

**Recall:** Select the paradigm according to the structure of the problem, not simply because a particular algorithm is familiar.

---

## 5.2 Mathematical Foundations and Complexity Analysis

### 5.2.1 Asymptotic Notation

Asymptotic analysis describes how computational requirements grow as input size increases.

| Notation | Meaning |
|---|---|
| \(O(f(n))\) | Asymptotic upper bound |
| \(\Omega(f(n))\) | Asymptotic lower bound |
| \(\Theta(f(n))\) | Tight asymptotic bound |
| \(o(f(n))\) | Strict asymptotic upper bound |
| \(\omega(f(n))\) | Strict asymptotic lower bound |

Typical growth rates:

\[
O(1) < O(\log n) < O(n) < O(n\log n)
\]

\[
< O(n^2) < O(n^3) < O(2^n) < O(n!)
\]

**Important:** Big-O does not automatically mean worst-case complexity. It expresses an upper bound; the analyzed case must be stated separately.

### 5.2.2 Time Complexity

Measures the growth in computational work relative to input size.

Common complexity classes:

- Constant: \(O(1)\)
- Logarithmic: \(O(\log n)\)
- Linear: \(O(n)\)
- Linearithmic: \(O(n\log n)\)
- Quadratic: \(O(n^2)\)
- Cubic: \(O(n^3)\)
- Exponential: \(O(2^n)\)
- Factorial: \(O(n!)\)

Time complexity is not identical to actual execution time. Hardware, compiler optimization, memory access and implementation constants matter.

### 5.2.3 Space Complexity

Measures memory consumption as a function of input size.

Distinguish:

- **Input space:** Memory occupied by the input.
- **Auxiliary space:** Additional memory required by the algorithm.
- **Output space:** Memory required to store results.
- **Total space:** Combined memory requirements.

Example:

| Algorithm | Typical auxiliary space |
|---|---:|
| Iterative linear search | \(O(1)\) |
| Merge sort | \(O(n)\) |
| Recursive binary search | \(O(\log n)\) |
| Iterative binary search | \(O(1)\) |

### 5.2.4 Best, Average, Worst and Expected Cases

- **Best case:** Minimum work for an input of size \(n\).
- **Worst case:** Maximum work for an input of size \(n\).
- **Average case:** Expected work under an assumed input distribution.
- **Expected case:** Mathematical expectation over randomness in an algorithm or input model.

Example: Quicksort can have expected \(O(n\log n)\) performance with randomized pivots, but its worst-case complexity remains \(O(n^2)\).

### 5.2.5 Recurrence Relations

Recursive algorithms are frequently analyzed using recurrence relations.

General divide-and-conquer recurrence:

\[
T(n)=aT(n/b)+f(n)
\]

Where:

- \(a\): Number of subproblems.
- \(n/b\): Size of each subproblem.
- \(f(n)\): Work outside recursive calls.

**Master Theorem:**

Let:

\[
d=\log_b a
\]

Three standard cases:

1. If \(f(n)=O(n^{d-\epsilon})\), then:

\[
T(n)=\Theta(n^d)
\]

2. If \(f(n)=\Theta(n^d\log^k n)\), for \(k\geq0\), then:

\[
T(n)=\Theta(n^d\log^{k+1}n)
\]

3. If \(f(n)=\Omega(n^{d+\epsilon})\), and the regularity condition holds, then:

\[
T(n)=\Theta(f(n))
\]

The theorem has assumptions and does not solve every recurrence.

**Examples:**

| Algorithm | Recurrence | Complexity |
|---|---|---|
| Binary search | \(T(n)=T(n/2)+O(1)\) | \(O(\log n)\) |
| Merge sort | \(T(n)=2T(n/2)+O(n)\) | \(O(n\log n)\) |
| Strassen multiplication | \(T(n)=7T(n/2)+O(n^2)\) | \(O(n^{2.807})\) approximately |
| FFT | \(T(n)=2T(n/2)+O(n)\) | \(O(n\log n)\) |

### 5.2.6 Advanced Recurrence Analysis

**Recursion tree:** Visualizes recursive calls by level and sums the work at each level.

**Substitution method:** Guess a bound and prove it mathematically.

**Akra-Bazzi method:** Generalizes recurrence analysis to unequal subproblem sizes.

**Generating functions:** Transform recurrence relations into algebraic or analytic representations.

**Master theorem limitations:** It does not directly handle all unequal-split recurrences, irregular subproblem sizes or many non-polynomial functions.

### 5.2.7 Amortized Analysis

Analyzes the average cost per operation across a sequence of operations, without assuming a probability distribution.

Methods:

1. Aggregate analysis.
2. Accounting method.
3. Potential method.

Example: Dynamic-array append.

A resizing operation may cost \(O(n)\), but geometric growth gives \(O(1)\) amortized append cost.

### 5.2.8 Potential Method

Define a potential function \(\Phi\) that represents stored computational credit.

Amortized cost:

\[
\hat{c_i}=c_i+\Phi(D_i)-\Phi(D_{i-1})
\]

Where:

- \(c_i\): Actual cost.
- \(D_i\): Data structure state after operation \(i\).
- \(\Phi(D_i)\): Potential of that state.

This is useful for analyzing dynamic arrays, stacks and self-adjusting structures.

### 5.2.9 Lower Bounds and Optimality

A lower bound establishes the minimum resources required by a problem under a specified computational model.

Examples:

- Comparison sorting requires \(\Omega(n\log n)\) comparisons in the general case.
- Reading an arbitrary input array requires \(\Omega(n)\) input inspections in the relevant model.
- Some problems require exponential time unless stronger assumptions or restrictions are introduced.

**Decision-tree argument:** A comparison sort must distinguish among \(n!\) possible permutations. Its decision tree therefore needs sufficient depth to distinguish those outcomes.

\[
\log_2(n!)=\Omega(n\log n)
\]

Non-comparison sorting can avoid this comparison lower bound by exploiting additional information about keys.

### 5.2.10 Computational Models

Algorithm complexity depends on the computational model.

- RAM model.
- Word-RAM model.
- Pointer machine.
- Boolean circuit model.
- Turing machine.
- External-memory model.
- Parallel computation models.
- Quantum computation model.

An algorithm that is optimal under one model may not be optimal under another.

**Recall:** Complexity is meaningful only when the input, computational model and resource being measured are understood.

---

## 5.3 Recursion, Divide and Conquer, and Transformations

### 5.3.1 Recursion

**Definition:** A computational technique in which a function or procedure invokes itself on smaller or simpler instances.

Components:

1. Base case.
2. Recursive case.
3. Progress toward termination.
4. Correct combination of results.

**Recursion tree:** Represents the recursive calls and their associated computational costs.

**Tail recursion:** The recursive call is the final operation of the function. Some language implementations can optimize tail calls, but this is not guaranteed universally.

**Mutual recursion:** Multiple functions invoke one another recursively.

**Indirect recursion:** A function calls another function that eventually calls the original function.

**Recursion versus iteration:**

| Recursion | Iteration |
|---|---|
| Uses recursive calls | Uses loops |
| Often expresses hierarchical problems naturally | Often has lower call overhead |
| May consume call-stack memory | Can use constant auxiliary memory |
| Useful for trees and divide-and-conquer | Useful for repetitive sequential processing |

### 5.3.2 Divide and Conquer

Three stages:

```text
            Original Problem
                   |
                Divide
                   |
        +----------+----------+
        |          |          |
     Problem 1  Problem 2  Problem 3
        |          |          |
       Solve      Solve      Solve
        |          |          |
        +----------+----------+
                   |
                 Combine
                   |
              Final Result
```

Representative algorithms:

- Merge sort.
- Quicksort.
- Binary search.
- Closest-pair problem.
- Convex hull.
- Strassen matrix multiplication.
- Fast Fourier transform.

### 5.3.3 Decrease and Conquer

Reduce the original problem to one smaller instance.

Types:

- Decrease by one.
- Decrease by a constant factor.
- Variable-size decrease.

Examples:

- Insertion sort.
- Binary search.
- Euclidean GCD.
- Topological processing in DAGs.

### 5.3.4 Transform and Conquer

Transform the problem into a representation that is easier to solve.

Examples:

- Heap construction before heapsort.
- Sorting data before applying a search.
- Gaussian elimination for linear systems.
- Balanced-tree transformations.
- Reducing a problem to another known problem.

### 5.3.5 Meet-in-the-Middle

Split a difficult search problem into two smaller searches.

For example, a subset-sum problem with \(n\) elements can be divided into two halves, generating approximately \(2^{n/2}\) combinations per half rather than enumerating all \(2^n\) subsets directly.

Typical time and memory trade-offs are around:

\[
O(2^{n/2})
\]

This is useful for moderately sized exponential problems.

---

## 5.4 Greedy Algorithms

### 5.4.1 Definition

**Greedy algorithm:** Builds a solution by repeatedly selecting a locally optimal choice.

The critical question is whether the locally optimal choice can be proven to lead to a globally optimal solution.

### 5.4.2 Greedy Correctness

Two important concepts:

**Greedy-choice property:** A globally optimal solution can be obtained by making an appropriate greedy choice first.

**Optimal substructure:** After making the greedy choice, the remaining problem can be solved optimally.

Proof techniques:

- Exchange argument.
- Cut property.
- Matroid theory.
- Stays-ahead argument.
- Structural induction.

### 5.4.3 Classic Greedy Algorithms

| Algorithm | Greedy choice | Complexity |
|---|---|---|
| Activity selection | Earliest finishing activity | \(O(n\log n)\) including sorting |
| Huffman coding | Merge two least-frequent nodes | \(O(n\log n)\) |
| Kruskal MST | Select smallest safe edge | \(O(E\log E)\) |
| Prim MST | Select minimum crossing edge | Heap-dependent |
| Dijkstra | Finalize minimum tentative distance | Heap-dependent |
| Fractional knapsack | Highest value-to-weight ratio | \(O(n\log n)\) |
| Job sequencing | Select profitable feasible jobs | Depends on implementation |

### 5.4.4 Matroids

A matroid is a mathematical structure that generalizes independence systems.

It contains:

- A finite ground set.
- A collection of independent subsets.
- Hereditary property.
- Exchange property.

Greedy optimization over matroids provides a powerful theoretical foundation for many greedy algorithms.

### 5.4.5 Where Greedy Fails

Greedy strategies do not automatically solve:

- General 0/1 knapsack.
- Arbitrary shortest-path problems with negative edges.
- General traveling salesperson problems.
- Arbitrary scheduling objectives.
- Many combinatorial optimization problems.

A locally attractive choice can prevent the globally optimal solution.

**Recall:** A greedy algorithm needs a correctness argument, not merely an intuitive local choice.

---

## 5.5 Dynamic Programming

### 5.5.1 Definition

**Dynamic programming (DP):** A technique for solving problems by identifying subproblems, solving them once and reusing their results.

Two central properties:

1. Optimal substructure.
2. Overlapping subproblems.

Not every problem with recursion is a DP problem. Reuse of subproblem results is central to the technique.

### 5.5.2 Memoization and Tabulation

| Memoization | Tabulation |
|---|---|
| Top-down | Bottom-up |
| Usually recursive | Usually iterative |
| Computes needed states | Often computes a planned state range |
| May have recursion overhead | Avoids recursive call overhead |
| Natural for irregular dependencies | Natural for ordered dependencies |

### 5.5.3 DP Design Methodology

1. Define the state.
2. Identify the decision or transition.
3. Derive the recurrence.
4. Define base cases.
5. Establish evaluation order.
6. Determine the final answer.
7. Analyze time and memory.
8. Consider state compression.
9. Reconstruct the solution if required.

### 5.5.4 Classic DP Problems

| Problem | Typical complexity | Main concept |
|---|---|---|
| Fibonacci | \(O(n)\) | Basic recurrence |
| 0/1 Knapsack | \(O(nW)\) | Capacity-state DP |
| Longest Common Subsequence | \(O(mn)\) | Two-sequence DP |
| Edit Distance | \(O(mn)\) | Minimum transformations |
| Matrix Chain Multiplication | \(O(n^3)\) | Interval DP |
| Longest Increasing Subsequence | \(O(n\log n)\) optimized | Sequence DP |
| Coin Change | \(O(nW)\) typical | Unbounded choices |
| Subset Sum | \(O(nW)\) pseudo-polynomial | Reachability |
| Floyd-Warshall | \(O(V^3)\) | All-pairs shortest paths |
| Tree DP | Problem-dependent | Subtree states |
| Bitmask DP | Often \(O(2^n n)\) or more | Subset states |
| Digit DP | State-dependent | Digit constraints |

### 5.5.5 DP Classification

**Linear DP:** States arranged along one dimension.

**Grid DP:** States use two or more dimensions.

**Interval DP:** States represent ranges.

**Tree DP:** States are calculated over subtrees.

**Bitmask DP:** A bitmask represents a subset.

**Digit DP:** States represent positions and constraints in a number's digit representation.

**Probability DP:** Computes probabilities of outcomes.

**Game DP:** Computes optimal outcomes under alternating decisions.

### 5.5.6 Space Optimization

Techniques:

- Rolling arrays.
- State compression.
- Bitsets.
- In-place transitions where safe.
- Divide-and-conquer DP optimization.
- Reconstructing paths using compact predecessor information.

### 5.5.7 Advanced DP Optimizations

- Knuth optimization.
- Divide-and-conquer optimization.
- Convex hull trick.
- Monotonic queue optimization.
- Bitset optimization.
- Sparse-state DP.
- Meet-in-the-middle.
- Monge optimization.

These techniques exploit additional mathematical properties to reduce transition costs.

**Recall:** DP is primarily about state design and transition structure, not simply creating a two-dimensional table.

---

## 5.6 Backtracking, Branch and Bound, and Search

### 5.6.1 Backtracking

**Definition:** Incrementally construct candidate solutions, abandoning a branch when it cannot produce a valid solution.

General structure:

```text
                 Start
                   |
             Select a choice
                   |
             Check constraints
                   |
            +------+------+
            |             |
          Valid         Invalid
            |             |
         Continue       Backtrack
            |
        Complete?
            |
       Record solution
```

Classic problems:

- N-Queens.
- Sudoku.
- Graph coloring.
- Hamiltonian path.
- Permutation generation.
- Subset sum.
- Constraint satisfaction.

### 5.6.2 Branch and Bound

**Definition:** Optimization technique that explores candidate solutions while pruning branches that cannot improve the best known result.

Core concepts:

- Incumbent: Best solution found so far.
- Lower bound: Optimistic estimate for minimization.
- Upper bound: Optimistic estimate for maximization.
- Branching: Divide a problem into candidate subproblems.
- Pruning: Eliminate subproblems that cannot improve the incumbent.

Applications:

- Traveling salesperson.
- Integer programming.
- Scheduling.
- Assignment problems.
- Combinatorial optimization.

**Backtracking versus branch and bound:**

| Backtracking | Branch and bound |
|---|---|
| Focuses on feasibility | Focuses on optimization |
| Prunes invalid branches | Prunes branches unable to improve the bound |
| Often uses constraints | Uses objective bounds |
| Can enumerate solutions | Usually seeks an optimal solution |

### 5.6.3 Constraint Satisfaction Problems

A CSP contains:

- Variables.
- Domains.
- Constraints.

Examples:

- Sudoku.
- Timetabling.
- Scheduling.
- Register allocation.
- Resource assignment.

Techniques:

- Backtracking search.
- Forward checking.
- Constraint propagation.
- Arc consistency.
- Minimum Remaining Values.
- Degree heuristic.
- Least Constraining Value.

### 5.6.4 SAT and SMT Algorithms

**SAT:** Determines whether a Boolean formula can be satisfied.

**SMT:** Extends satisfiability solving with theories such as arithmetic, arrays, bit-vectors and uninterpreted functions.

Important techniques:

- DPLL.
- Conflict-Driven Clause Learning (CDCL).
- Unit propagation.
- Clause learning.
- Non-chronological backtracking.
- Theory propagation.
- Boolean constraint propagation.

Applications:

- Hardware verification.
- Software verification.
- Security analysis.
- Scheduling.
- Formal methods.
- Compiler optimization.

Open-source tools include:

- MiniSat.
- Kissat.
- Z3.
- cvc5.
- Glucose.

---

## 5.7 Sorting Algorithms

### 5.7.1 Comparison-Based Sorting

| Algorithm | Best | Average | Worst | Auxiliary space | Stable |
|---|---:|---:|---:|---:|---|
| Bubble sort | \(O(n)\)* | \(O(n^2)\) | \(O(n^2)\) | \(O(1)\) | Yes |
| Selection sort | \(O(n^2)\) | \(O(n^2)\) | \(O(n^2)\) | \(O(1)\) | No |
| Insertion sort | \(O(n)\) | \(O(n^2)\) | \(O(n^2)\) | \(O(1)\) | Yes |
| Merge sort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n)\) | Yes |
| Quicksort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n^2)\) | Expected \(O(\log n)\) stack | Usually no |
| Heapsort | \(O(n\log n)\) | \(O(n\log n)\) | \(O(n\log n)\) | \(O(1)\) | No |
| Shell sort | Gap-dependent | Gap-dependent | Gap-dependent | \(O(1)\) | No |

*Optimized bubble sort can achieve \(O(n)\) when the input is already sorted.*

### 5.7.2 Non-Comparison Sorting

| Algorithm | Complexity | Requirements |
|---|---|---|
| Counting sort | \(O(n+k)\) | Bounded integer key range |
| Radix sort | \(O(d(n+k))\) | Process keys digit by digit |
| Bucket sort | Expected \(O(n+k)\) under suitable assumptions | Distribution-friendly buckets |

These algorithms exploit properties of the keys rather than relying solely on comparisons.

### 5.7.3 Advanced Sorting Algorithms

**Introsort:** Begins with quicksort, monitors recursion depth and switches to heapsort to avoid pathological worst-case behavior. Often uses insertion sort for small partitions.

**Timsort:** Hybrid stable sorting algorithm combining natural runs, insertion sorting and merging. Designed to exploit partially ordered input.

**PDQsort:** Pattern-defeating quicksort; uses partitioning strategies and fallback techniques to handle problematic input patterns.

**BlockQuicksort:** Uses block-based partitioning to reduce branch misprediction.

**Parallel sorting:** Uses parallel partitioning, merging or sample-based decomposition.

**External merge sort:** Sorts data larger than available memory through sorted runs and multiway merging.

### 5.7.4 Sorting Engineering Considerations

Consider:

- Stability.
- In-place operation.
- Worst-case guarantees.
- Nearly sorted inputs.
- Duplicate-heavy inputs.
- Memory availability.
- Key distribution.
- Cache locality.
- Branch prediction.
- Parallelism.
- External storage.

**Recall:**

- Merge sort: predictable and stable.
- Quicksort: excellent practical average performance.
- Heapsort: in-place worst-case guarantee.
- Timsort: exploits existing ordered runs.
- Introsort: practical hybrid with worst-case protection.
- Radix sort: useful when key representation permits it.

---

## 5.8 Searching and Selection Algorithms

### 5.8.1 Basic Searching

| Algorithm | Complexity | Requirement |
|---|---|---|
| Linear search | \(O(n)\) | None |
| Binary search | \(O(\log n)\) | Sorted data and efficient midpoint access |
| Jump search | \(O(\sqrt n)\) | Sorted data |
| Interpolation search | Expected \(O(\log\log n)\) under suitable uniform-distribution assumptions | Sorted numeric data |
| Exponential search | \(O(\log n)\) | Sorted data, useful for unknown bounds |
| Ternary search | Problem-dependent | Unimodal objective in appropriate setting |

### 5.8.2 Binary Search Variants

- Exact-match search.
- Lower bound.
- Upper bound.
- First occurrence.
- Last occurrence.
- Search in rotated sorted arrays.
- Search on answer.
- Binary search over a monotonic predicate.

**Binary search on answer:** Search for the smallest or largest value satisfying a monotonic condition.

This is widely useful in optimization problems.

### 5.8.3 Selection Algorithms

Selection finds an element by rank without necessarily sorting the complete input.

**Quickselect:**

- Expected \(O(n)\).
- Worst-case \(O(n^2)\).

**Median of Medians:**

- Worst-case \(O(n)\).
- Larger constants than typical randomized selection.

**Applications:**

- Median.
- Percentiles.
- Top-k.
- Order statistics.
- Data summarization.

### 5.8.4 Top-k Algorithms

Techniques:

- Min-heap of size \(k\).
- Max-heap over candidates.
- Quickselect.
- Partial sorting.
- Streaming heavy-hitter algorithms.

For selecting the largest \(k\) values from \(n\) elements, a heap of size \(k\) provides approximately \(O(n\log k)\) time.

---

## 5.9 Graph Algorithms

### 5.9.1 Graph Fundamentals

A graph is:

\[
G=(V,E)
\]

Where:

- \(V\): Vertices.
- \(E\): Edges.

Types:

- Directed.
- Undirected.
- Weighted.
- Unweighted.
- Connected.
- Disconnected.
- Simple.
- Multigraph.
- Bipartite.
- Cyclic.
- Acyclic.
- Dense.
- Sparse.

### 5.9.2 Graph Traversal

**Breadth-First Search (BFS):**

- Explores level by level.
- Uses a queue.
- Finds shortest paths in unweighted graphs.
- Complexity: \(O(V+E)\) using adjacency lists.

**Depth-First Search (DFS):**

- Explores as deeply as possible.
- Uses recursion or an explicit stack.
- Supports cycle detection, topological sorting and component analysis.
- Complexity: \(O(V+E)\).

### 5.9.3 Connectivity and Structural Algorithms

| Algorithm | Purpose | Complexity |
|---|---|---|
| Connected components | Partition undirected graph | \(O(V+E)\) |
| Strongly connected components | Identify mutually reachable directed components | \(O(V+E)\) |
| Tarjan SCC | SCC discovery | \(O(V+E)\) |
| Kosaraju SCC | SCC discovery | \(O(V+E)\) |
| Bridge finding | Identify critical edges | \(O(V+E)\) |
| Articulation points | Identify critical vertices | \(O(V+E)\) |
| Cycle detection | Detect cycles | \(O(V+E)\) |
| Bipartite testing | Check two-colorability | \(O(V+E)\) |

### 5.9.4 Topological Sorting

A topological ordering is a linear ordering of vertices in a directed acyclic graph (DAG) such that every directed edge points forward.

Algorithms:

- Kahn's algorithm.
- DFS-based topological sorting.

Complexity:

\[
O(V+E)
\]

Applications:

- Build systems.
- Package dependencies.
- Course prerequisites.
- Task scheduling.
- Dependency resolution.

### 5.9.5 Minimum Spanning Trees

An MST connects all vertices in a connected, weighted, undirected graph with minimum total edge weight and no cycles.

**Kruskal's algorithm:**

- Sort edges by weight.
- Select edges that do not create cycles.
- Uses Union-Find.

Complexity:

\[
O(E\log E)
\]

**Prim's algorithm:**

- Grow a tree from a starting vertex.
- Repeatedly select the cheapest crossing edge.

With a binary heap and adjacency lists:

\[
O((V+E)\log V)
\]

With a suitable Fibonacci heap:

\[
O(E+V\log V)
\]

### 5.9.6 Shortest-Path Algorithms

| Algorithm | Negative edges | Main complexity |
|---|---|---|
| BFS | No weighted edges | \(O(V+E)\) |
| Dijkstra | Not supported | \(O((V+E)\log V)\) with binary heap |
| Bellman-Ford | Supported | \(O(VE)\) |
| Floyd-Warshall | Supported, but negative cycles require handling | \(O(V^3)\) |
| Johnson | Supports negative edges without negative cycles | \(O(VE+V^2\log V)\) with typical heap-based implementation |
| A* | Depends on cost model | Heuristic-dependent |

**Dijkstra:** Greedily finalizes the closest unsettled vertex. It requires non-negative edge weights.

**Bellman-Ford:** Repeatedly relaxes edges and can detect reachable negative-weight cycles.

**Floyd-Warshall:** Computes all-pairs shortest paths using dynamic programming.

**Johnson:** Reweights edges using potentials and applies Dijkstra repeatedly.

**A*:** Uses:

\[
f(n)=g(n)+h(n)
\]

Where:

- \(g(n)\): Cost already incurred.
- \(h(n)\): Estimated remaining cost.

An admissible heuristic does not overestimate the true remaining cost. Consistency is a stronger property that supports efficient graph-search implementations without reopening previously expanded nodes under the standard assumptions.

### 5.9.7 Maximum Flow and Minimum Cut

**Maximum flow:** Find the greatest possible flow from source to sink subject to capacity constraints and flow conservation.

**Minimum cut:** Find a partition separating source and sink with minimum crossing capacity.

The max-flow min-cut theorem states that maximum flow value equals minimum cut capacity.

Algorithms:

- Ford-Fulkerson.
- Edmonds-Karp.
- Dinic.
- Push-relabel.
- Capacity scaling.

Typical complexity:

| Algorithm | Complexity |
|---|---|
| Ford-Fulkerson | Depends on capacities and augmenting-path choices; pseudo-polynomial in integral-capacity settings |
| Edmonds-Karp | \(O(VE^2)\) |
| Dinic | \(O(V^2E)\) general bound |
| Push-relabel | Polynomial; several variants and bounds |

### 5.9.8 Matching Algorithms

**Bipartite matching:** Match vertices between two disjoint sets without sharing endpoints.

Algorithms:

- Kuhn's augmenting-path algorithm.
- Hopcroft-Karp.
- Hungarian algorithm for weighted assignment.
- Min-cost max-flow formulations.

Hopcroft-Karp:

\[
O(E\sqrt V)
\]

Hungarian algorithm for a standard square assignment problem:

\[
O(n^3)
\]

### 5.9.9 Advanced Graph Algorithms

- Eulerian paths and circuits: Hierholzer's algorithm.
- Hamiltonian paths and cycles.
- Lowest Common Ancestor (LCA).
- Heavy-Light Decomposition.
- Centroid Decomposition.
- Tree diameter.
- Tree rerooting DP.
- Minimum-cost flow.
- Minimum cut.
- Dominators in directed graphs.
- Planarity testing.
- Graph coloring.
- Treewidth-based algorithms.
- Dynamic connectivity.
- Dynamic shortest paths.
- Transitive closure.
- Graph isomorphism.

**Recall:** Graph algorithms should be selected based on graph structure, edge properties, density and required output.

---

## 5.10 String Algorithms

### 5.10.1 Basic String Matching

**Naive matching:** Test the pattern at each possible text position.

Worst-case complexity:

\[
O(nm)
\]

Where \(n\) is text length and \(m\) is pattern length.

### 5.10.2 Knuth-Morris-Pratt (KMP)

Uses a prefix-function or failure-function table to avoid rechecking matched characters.

Complexity:

\[
O(n+m)
\]

### 5.10.3 Rabin-Karp

Uses rolling hashes to compare pattern windows.

- Expected performance: \(O(n+m)\) under suitable hashing assumptions.
- Worst case can degrade due to collisions and verification costs.

Applications:

- Multiple pattern searching.
- Plagiarism detection.
- Document matching.

### 5.10.4 Z-Algorithm

Computes a Z-array where each entry describes the length of the longest substring beginning at that position that matches the string prefix.

Complexity:

\[
O(n)
\]

### 5.10.5 Aho-Corasick

Finds multiple patterns in a text using a trie with failure links.

Typical complexity:

\[
O(n+L+z)
\]

Where:

- \(n\): Text length.
- \(L\): Total pattern length.
- \(z\): Number of reported matches.

### 5.10.6 Suffix Structures

**Suffix array:** Sorted array of suffix starting positions.

**Suffix tree:** Compressed trie of all suffixes.

**LCP array:** Stores longest common prefix lengths between adjacent suffixes in suffix-array order.

Applications:

- Substring search.
- Longest repeated substring.
- Genome analysis.
- Text indexing.
- Compression.

### 5.10.7 Additional String Algorithms

- Manacher's algorithm: Longest palindromic substring in \(O(n)\).
- Longest Common Subsequence.
- Longest Common Substring.
- Edit distance.
- Ukkonen's suffix-tree construction.
- Burrows-Wheeler transform.
- FM-index.
- Aho-Corasick variants.
- Palindromic tree (Eertree).
- Rolling-hash techniques.
- Lyndon factorization.
- Minimal string rotation.

### 5.10.8 String Processing and Unicode

Real-world string algorithms must account for:

- UTF-8 and UTF-16 encoding.
- Unicode code points.
- Grapheme clusters.
- Normalization.
- Case folding.
- Locale-sensitive comparison.
- Invalid byte sequences.
- Binary versus textual data.

A character is not necessarily one byte, and a user-perceived character may contain multiple Unicode code points.

---

## 5.11 Computational Geometry Algorithms

### 5.11.1 Geometric Foundations

Core concepts:

- Points.
- Vectors.
- Lines.
- Segments.
- Polygons.
- Orientation.
- Cross products.
- Dot products.
- Distance metrics.
- Intersections.
- Convexity.

**Orientation test:** Determines whether three points form a clockwise turn, counterclockwise turn or collinear arrangement.

Careful numerical treatment is essential for geometric predicates.

### 5.11.2 Convex Hull

Finds the smallest convex polygon containing a set of points.

Algorithms:

| Algorithm | Complexity |
|---|---|
| Graham scan | \(O(n\log n)\) |
| Andrew's monotone chain | \(O(n\log n)\) |
| Jarvis march | \(O(nh)\) |
| Chan's algorithm | \(O(n\log h)\) |

Where \(h\) is the number of hull vertices.

### 5.11.3 Sweep-Line Algorithms

Process geometric events in sorted order while maintaining an active structure.

Applications:

- Segment intersections.
- Rectangle intersection.
- Closest-pair problems.
- Polygon operations.
- Computational geometry queries.

### 5.11.4 Spatial Decomposition

- Voronoi diagrams.
- Delaunay triangulation.
- K-d trees.
- Quadtrees.
- Octrees.
- R-trees.
- Range trees.

### 5.11.5 Other Geometric Algorithms

- Closest pair of points.
- Point-in-polygon.
- Line-segment intersection.
- Polygon triangulation.
- Half-plane intersection.
- Rotating calipers.
- Minkowski sums.
- Euclidean minimum spanning tree.
- Nearest-neighbor search.

---

## 5.12 Numerical and Algebraic Algorithms

This section is essential for scientific computing, cryptography, signal processing, machine learning and engineering.

### 5.12.1 Number-Theoretic Algorithms

**Euclidean algorithm:** Computes greatest common divisor.

\[
\gcd(a,b)=\gcd(b,a\bmod b)
\]

Complexity:

\[
O(\log(\min(a,b)))
\]

Other algorithms:

- Extended Euclidean algorithm.
- Modular exponentiation.
- Chinese Remainder Theorem.
- Modular inverse.
- Prime testing.
- Sieve of Eratosthenes.
- Segmented sieve.
- Miller-Rabin primality test.
- AKS primality test.
- Pollard's rho factorization.
- Quadratic sieve.
- General number field sieve.

### 5.12.2 Matrix Algorithms

- Matrix multiplication.
- Strassen multiplication.
- Gaussian elimination.
- Gauss-Jordan elimination.
- LU decomposition.
- QR decomposition.
- Cholesky decomposition.
- Matrix inversion.
- Eigenvalue algorithms.
- Singular Value Decomposition (SVD).
- Iterative linear-system solvers.

Classical matrix multiplication:

\[
O(n^3)
\]

Strassen:

\[
O(n^{\log_2 7})
\]

Asymptotically faster matrix multiplication algorithms exist, but practical performance depends heavily on constants, hardware and matrix size.

### 5.12.3 Fourier and Signal Algorithms

**Discrete Fourier Transform (DFT):** Converts a finite sequence into frequency-domain components.

**Fast Fourier Transform (FFT):** Efficiently computes the DFT.

\[
O(n\log n)
\]

Other techniques:

- Inverse FFT.
- Number Theoretic Transform.
- Convolution.
- Polynomial multiplication.
- Fast Walsh-Hadamard Transform.
- Wavelet transforms.
- Fast multipole method.

Applications:

- Signal processing.
- Image processing.
- Communications.
- Polynomial arithmetic.
- Scientific simulations.

### 5.12.4 Numerical Optimization Algorithms

- Gradient descent.
- Stochastic gradient descent.
- Momentum.
- Adam.
- Newton's method.
- Quasi-Newton methods.
- BFGS and L-BFGS.
- Conjugate gradient.
- Coordinate descent.
- Proximal gradient methods.
- Interior-point methods.
- Trust-region methods.

### 5.12.5 Numerical Stability

Algorithms should be evaluated for:

- Floating-point rounding errors.
- Cancellation.
- Overflow.
- Underflow.
- Conditioning.
- Stability.
- Precision requirements.
- Error propagation.

An algorithm can be mathematically correct but numerically unreliable.

---

## 5.13 Optimization, Approximation and Heuristic Algorithms

### 5.13.1 Optimization Foundations

Optimization seeks a solution that minimizes or maximizes an objective function subject to constraints.

General form:

\[
\min_x f(x)
\]

Subject to:

\[
g_i(x)\leq0
\]

\[
h_j(x)=0
\]

Problem categories:

- Continuous optimization.
- Discrete optimization.
- Linear programming.
- Integer programming.
- Mixed-integer programming.
- Convex optimization.
- Non-convex optimization.
- Combinatorial optimization.
- Multi-objective optimization.

### 5.13.2 Linear Programming

Optimize a linear objective under linear constraints.

Methods:

- Simplex algorithm.
- Ellipsoid method.
- Interior-point methods.
- Dual simplex.
- Primal-dual methods.

**Duality:** Associates a dual optimization problem with a primal problem and provides bounds and optimality conditions.

### 5.13.3 Integer and Combinatorial Optimization

- Branch and bound.
- Cutting planes.
- Branch and cut.
- Column generation.
- Dynamic programming.
- Constraint programming.
- Lagrangian relaxation.
- Benders decomposition.

Applications:

- Resource allocation.
- Logistics.
- Scheduling.
- Network design.
- Financial optimization.
- Supply-chain planning.

### 5.13.4 Approximation Algorithms

**Definition:** Algorithms that return solutions with a provable quality guarantee relative to the optimum.

For minimization:

\[
\frac{ALG}{OPT}\leq\rho
\]

Where \(\rho\) is the approximation ratio.

Types:

- Constant-factor approximation.
- Logarithmic approximation.
- PTAS.
- FPTAS.
- Randomized approximation.
- Bicriteria approximation.

Examples:

- 2-approximation for metric TSP using MST doubling.
- Approximation algorithms for vertex cover.
- Set-cover approximation.
- Knapsack FPTAS.
- Scheduling approximations.

**Important:** Approximation guarantees depend on problem assumptions. The metric TSP 2-approximation, for example, relies on the triangle inequality.

### 5.13.5 Local Search and Metaheuristics

**Local search:** Repeatedly modifies a candidate solution to improve its objective.

Techniques:

- Hill climbing.
- Simulated annealing.
- Tabu search.
- Variable neighborhood search.
- Iterated local search.
- Guided local search.

**Population-based approaches:**

- Genetic algorithms.
- Evolutionary strategies.
- Differential evolution.
- Particle swarm optimization.
- Ant colony optimization.
- Artificial bee colony.

These methods are useful for difficult search spaces but generally do not guarantee a globally optimal result.

### 5.13.6 Multi-Objective Optimization

Optimize multiple competing objectives.

Examples:

- Latency versus throughput.
- Cost versus reliability.
- Accuracy versus model size.
- Security versus usability.
- Energy consumption versus performance.

Concepts:

- Pareto dominance.
- Pareto front.
- Weighted-sum methods.
- NSGA-II.
- NSGA-III.
- Multi-objective evolutionary optimization.

---

## 5.14 Randomized Algorithms

### 5.14.1 Definition

Randomized algorithms use random choices during execution.

### 5.14.2 Types

**Las Vegas algorithms:**

- Always produce a correct answer.
- Running time is random.

Example: Randomized quicksort.

**Monte Carlo algorithms:**

- Have bounded or controlled running time.
- May produce an incorrect answer with bounded probability.

Example: Probabilistic primality testing.

### 5.14.3 Important Randomized Techniques

- Randomized quicksort.
- Randomized selection.
- Random sampling.
- Reservoir sampling.
- Randomized hashing.
- Random walks.
- Random contraction.
- Min-hash.
- Locality-sensitive hashing.
- Randomized graph algorithms.
- Monte Carlo estimation.

### 5.14.4 Probability Analysis

Important tools:

- Expected value.
- Variance.
- Conditional probability.
- Chernoff bounds.
- Markov inequality.
- Chebyshev inequality.
- Union bound.
- Concentration inequalities.

### 5.14.5 Applications

- Distributed systems.
- Cryptography.
- Machine learning.
- Network analysis.
- Approximate counting.
- Large-scale data processing.

---

## 5.15 Online, Streaming and Sublinear Algorithms

### 5.15.1 Online Algorithms

**Definition:** An online algorithm makes decisions as input arrives, without knowing future input.

Examples:

- Paging.
- Cache replacement.
- Online scheduling.
- Packet scheduling.
- Resource allocation.
- Ski rental.
- Online matching.

### 5.15.2 Competitive Analysis

Compares an online algorithm with an optimal offline algorithm.

\[
CR=\sup_I\frac{ALG(I)}{OPT(I)}
\]

For minimization problems, this measures how much worse the online algorithm can be than an optimal solution with future knowledge.

Important examples:

- LRU paging.
- FIFO paging.
- Ski rental.
- K-server problem.
- Online bipartite matching.

### 5.15.3 Streaming Algorithms

Process data sequentially with limited memory.

Characteristics:

- One-pass or few-pass processing.
- Sublinear memory.
- Approximate answers where necessary.
- Incremental updates.

Important structures and algorithms:

| Technique | Purpose |
|---|---|
| Bloom filter | Approximate membership |
| Count-Min Sketch | Frequency estimation |
| HyperLogLog | Distinct-count estimation |
| Reservoir sampling | Uniform sampling |
| Misra-Gries | Heavy hitters |
| DGIM | Approximate counting over sliding windows |
| Frequent algorithm | Frequent-item detection |
| MinHash | Similarity estimation |

### 5.15.4 Sublinear Algorithms

**Definition:** Algorithms that inspect substantially less than the entire input.

Examples:

- Property testing.
- Approximate graph statistics.
- Sampling-based estimation.
- Approximate counting.
- Sublinear clustering.
- Sketch-based queries.

A property-testing algorithm may determine whether an object has a property or is sufficiently far from having it using a small number of queries.

### 5.15.5 Sketching and Dimensionality Reduction

- Random projections.
- Johnson-Lindenstrauss lemma.
- Count sketches.
- AMS sketches.
- Frequent directions.
- MinHash sketches.
- Sparse embeddings.

Applications:

- Network monitoring.
- Large-scale search.
- Machine learning.
- Database systems.
- Telemetry.
- Similarity detection.

---

## 5.16 Parallel and Distributed Algorithms

### 5.16.1 Parallel Algorithms

**Definition:** Algorithms that divide computational work across multiple processing units.

Parallelism types:

- Data parallelism.
- Task parallelism.
- Pipeline parallelism.
- SIMD.
- MIMD.
- GPU parallelism.
- Distributed parallelism.

### 5.16.2 Parallel Complexity

**Work:** Total operations performed.

\[
W(n)
\]

**Span:** Length of the longest dependency chain.

\[
S(n)
\]

**Parallelism:**

\[
P(n)=\frac{W(n)}{S(n)}
\]

Amdahl's law:

\[
Speedup(N)=\frac{1}{(1-p)+p/N}
\]

Where \(p\) is the parallelizable fraction.

Gustafson's law provides another model for scaling problem size with processor count.

### 5.16.3 Parallel Algorithm Techniques

- Parallel reduction.
- Prefix scan.
- Parallel sorting.
- Parallel graph traversal.
- Parallel matrix multiplication.
- Parallel dynamic programming.
- Work stealing.
- Divide-and-conquer parallelism.
- MapReduce.
- Bulk Synchronous Parallel (BSP).

### 5.16.4 Distributed Algorithms

Distributed algorithms execute across independent machines communicating over a network.

Core problems:

- Leader election.
- Distributed consensus.
- Distributed mutual exclusion.
- Distributed snapshots.
- Distributed termination detection.
- Failure detection.
- Distributed graph processing.
- Replication.
- Data partitioning.
- Consistent hashing.

### 5.16.5 Consensus Algorithms

**Paxos:** Family of distributed consensus protocols.

**Raft:** Consensus algorithm emphasizing understandability through leader election, log replication and safety.

**PBFT:** Byzantine fault-tolerant consensus protocol.

**Proof of Work:** Consensus mechanism based on computational effort.

**Proof of Stake:** Consensus mechanism based on economic stake and protocol-specific validation.

These mechanisms have different assumptions and threat models; they should not be treated as interchangeable.

### 5.16.6 Distributed Data Processing

- MapReduce.
- Spark execution algorithms.
- Distributed sorting.
- Shuffle and aggregation.
- Partitioning.
- Distributed joins.
- Consistent hashing.
- Distributed indexing.
- Stream processing.
- Graph processing frameworks.

### 5.16.7 Fault-Tolerant Algorithms

- Checkpointing.
- Replication.
- Retry protocols.
- Idempotent operations.
- Failure recovery.
- Erasure coding.
- Quorum-based operations.
- Byzantine fault tolerance.

**Recall:** Parallel algorithms reduce computation time through simultaneous execution; distributed algorithms must additionally deal with communication, partial failure and coordination.

---

## 5.17 External-Memory and Cache-Aware Algorithms

### 5.17.1 External-Memory Algorithms

Designed for data that cannot fit entirely in main memory.

The primary objective is often minimizing disk or storage I/O rather than CPU operations.

Important concepts:

- Block transfers.
- Block size.
- Memory capacity.
- Multiway merging.
- I/O complexity.
- External sorting.
- Buffering.
- Sequential versus random access.

### 5.17.2 External Sorting

**External merge sort:**

1. Read a memory-sized chunk.
2. Sort it.
3. Write a sorted run.
4. Repeat until all input is processed.
5. Merge the sorted runs.

Applications:

- Large database tables.
- Log processing.
- Big-data systems.
- Large-scale indexing.

### 5.17.3 Cache-Aware Algorithms

Explicitly optimize access patterns for known cache properties.

Techniques:

- Blocking.
- Tiling.
- Loop interchange.
- Cache-friendly traversal.
- Prefetching.
- Memory locality optimization.

### 5.17.4 Cache-Oblivious Algorithms

Optimize memory hierarchy performance without explicitly using hardware cache parameters.

Examples:

- Cache-oblivious matrix multiplication.
- Cache-oblivious sorting.
- Cache-oblivious search trees.

### 5.17.5 Applications

- Database query execution.
- Large-scale graph processing.
- Scientific computing.
- Storage engines.
- Search indexes.
- Distributed analytics.

---

## 5.18 Database and Query Algorithms

Algorithms are fundamental to database execution and optimization.

### 5.18.1 Search and Indexing

- B-tree search.
- B+ tree search.
- Hash indexing.
- Bitmap indexing.
- Inverted indexes.
- Spatial indexes.
- Learned indexes.

### 5.18.2 Relational Query Algorithms

**Selection:** Filter records satisfying a condition.

**Projection:** Select required attributes.

**Join algorithms:**

| Algorithm | Principle | Typical use |
|---|---|---|
| Nested-loop join | Compare matching candidates | Small inputs |
| Block nested-loop join | Process blocks | Reduced I/O |
| Index nested-loop join | Use an index for matching | Indexed lookup |
| Sort-merge join | Sort and merge relations | Ordered data |
| Hash join | Partition and hash matching keys | Equi-joins |

### 5.18.3 Query Optimization

- Cost-based optimization.
- Rule-based optimization.
- Join ordering.
- Predicate pushdown.
- Projection pushdown.
- Cardinality estimation.
- Statistics-based optimization.
- Materialized-view selection.
- Query-plan enumeration.

### 5.18.4 Database Execution

- Volcano iterator model.
- Vectorized execution.
- Code generation.
- Parallel query execution.
- Adaptive query processing.
- Distributed joins.
- Query scheduling.

### 5.18.5 Modern Database Algorithms

- LSM compaction strategies.
- Learned indexing.
- Adaptive indexing.
- Approximate query processing.
- Columnar execution.
- Compressed query processing.
- Streaming aggregation.

---

## 5.19 Cryptographic and Security Algorithms

This section introduces algorithmic foundations of cryptographic systems. Detailed cryptographic theory belongs in the dedicated Security and Cryptography topic.

### 5.19.1 Symmetric Cryptographic Algorithms

- AES.
- ChaCha20.
- Authenticated encryption.
- AES-GCM.
- ChaCha20-Poly1305.

### 5.19.2 Public-Key Algorithms

- RSA.
- Elliptic Curve Cryptography.
- Diffie-Hellman.
- ECDH.
- EdDSA.
- ECDSA.
- Post-quantum cryptographic algorithms.

### 5.19.3 Hashing and Authentication

- SHA-2.
- SHA-3.
- HMAC.
- KDFs.
- Password hashing.
- Merkle trees.
- Digital signatures.

### 5.19.4 Security-Oriented Algorithm Analysis

- Cryptographic complexity.
- Collision resistance.
- Preimage resistance.
- Side-channel resistance.
- Constant-time execution.
- Randomness quality.
- Timing attacks.
- Chosen-plaintext attacks.
- Chosen-ciphertext attacks.
- Algorithm agility.

### 5.19.5 Post-Quantum Algorithms

Important families include:

- Lattice-based cryptography.
- Code-based cryptography.
- Hash-based signatures.
- Multivariate cryptography.
- Isogeny-based approaches, including their historical research significance and security limitations.

Cryptographic algorithms must be evaluated using current security standards and vetted implementations, not only asymptotic complexity.

---

## 5.20 Machine Learning and AI Algorithms

### 5.20.1 Classical Machine Learning Algorithms

**Supervised learning:**

- Linear regression.
- Logistic regression.
- Decision trees.
- Random forests.
- Gradient boosting.
- Support Vector Machines.
- Naive Bayes.
- K-nearest neighbors.

**Unsupervised learning:**

- K-means.
- Hierarchical clustering.
- DBSCAN.
- Gaussian mixture models.
- Principal Component Analysis.
- Independent Component Analysis.

**Reinforcement learning:**

- Q-learning.
- SARSA.
- Monte Carlo methods.
- Temporal Difference learning.
- Policy gradients.
- Actor-Critic methods.
- Deep Q-Networks.
- Proximal Policy Optimization.

### 5.20.2 Deep Learning Algorithms

- Backpropagation.
- Gradient descent variants.
- Convolutional neural networks.
- Recurrent neural networks.
- LSTM and GRU.
- Attention.
- Transformer architectures.
- Autoencoders.
- Diffusion models.
- Generative adversarial networks.

### 5.20.3 Optimization in Machine Learning

- SGD.
- Momentum.
- Adam.
- AdamW.
- Learning-rate scheduling.
- Gradient clipping.
- Weight decay.
- Regularization.
- Batch normalization.
- Layer normalization.

### 5.20.4 Modern AI Algorithms

- Retrieval-augmented generation.
- Beam search.
- Speculative decoding.
- Contrastive learning.
- Self-supervised learning.
- Knowledge distillation.
- Quantization.
- Pruning.
- Low-rank adaptation.
- Mixture of Experts.
- Test-time optimization.
- Search-augmented reasoning.

### 5.20.5 Algorithmic Considerations for AI Systems

- Training versus inference complexity.
- Model scaling.
- Memory bandwidth.
- Parallelism.
- Numerical precision.
- Data efficiency.
- Sample complexity.
- Generalization.
- Robustness.
- Interpretability.
- Energy consumption.
- Hardware acceleration.

---

## 5.21 Quantum Algorithms

### 5.21.1 Quantum Computing Foundations

Quantum algorithms use quantum states, gates, interference and measurement.

Important concepts:

- Qubits.
- Superposition.
- Entanglement.
- Quantum gates.
- Quantum circuits.
- Measurement.
- Unitary transformations.
- Quantum complexity classes.

### 5.21.2 Important Quantum Algorithms

| Algorithm | Purpose |
|---|---|
| Shor's algorithm | Integer factorization and discrete logarithms |
| Grover's algorithm | Unstructured search |
| Deutsch-Jozsa | Quantum query demonstration |
| Bernstein-Vazirani | Hidden string discovery |
| Simon's algorithm | Hidden-period problem |
| Quantum Fourier Transform | Quantum Fourier transformation |
| Quantum phase estimation | Eigenphase estimation |
| HHL | Certain quantum linear-system problems |
| Quantum walks | Graph and search problems |
| Variational Quantum Eigensolver | Approximate eigenvalue computation |

### 5.21.3 Quantum Complexity

- BQP.
- QMA.
- Quantum query complexity.
- Quantum circuit complexity.
- Quantum error correction.
- Fault-tolerant computation.

### 5.21.4 Limitations

Quantum algorithms do not automatically outperform classical algorithms.

Performance depends on:

- Problem structure.
- Input representation.
- Quantum circuit depth.
- Error rates.
- Data loading.
- Measurement overhead.
- Error correction requirements.

---

## 5.22 Advanced Algorithmic Theory

### 5.22.1 Complexity Classes

| Class | General meaning |
|---|---|
| P | Problems solvable in polynomial time |
| NP | Problems with polynomially verifiable certificates |
| co-NP | Complements of NP problems |
| PSPACE | Problems solvable with polynomial space |
| EXPTIME | Problems solvable in exponential time |
| BPP | Bounded-error probabilistic polynomial time |
| RP | One-sided-error randomized polynomial time |
| ZPP | Zero-error expected polynomial time |
| BQP | Bounded-error quantum polynomial time |

### 5.22.2 Reductions

A reduction transforms one problem into another while preserving the relevant answer or computational relationship.

Types:

- Many-one reductions.
- Turing reductions.
- Polynomial-time reductions.
- Log-space reductions.
- Approximation-preserving reductions.
- Parameterized reductions.

Applications:

- Proving NP-completeness.
- Comparing computational difficulty.
- Establishing lower bounds.
- Transferring algorithms between problems.

### 5.22.3 NP-Completeness

Important problems:

- SAT.
- 3-SAT.
- Clique.
- Vertex Cover.
- Independent Set.
- Hamiltonian Cycle.
- Traveling Salesperson.
- Set Cover.
- Subset Sum.
- Graph Coloring.
- Integer Programming.

**NP-hard:** At least as hard as every problem in NP under the relevant reduction.

**NP-complete:** Both NP-hard and in NP.

### 5.22.4 Parameterized Complexity

Parameterized algorithms analyze complexity using both input size \(n\) and a parameter \(k\).

Fixed-parameter tractable (FPT):

\[
T(n,k)=f(k)\cdot n^{O(1)}
\]

Where \(f(k)\) may be exponential, but the exponent of \(n\) is independent of \(k\).

Important techniques:

- Kernelization.
- Bounded search trees.
- Color coding.
- Iterative compression.
- Parameterized dynamic programming.
- Treewidth-based algorithms.
- Branching algorithms.

### 5.22.5 Fine-Grained Complexity

Studies whether an algorithm can improve upon known time bounds and what barriers may prevent such improvements.

Important concepts:

- Strong Exponential Time Hypothesis (SETH).
- 3SUM-hardness.
- Orthogonal Vectors conjecture.
- Conditional lower bounds.
- Reductions between fine-grained problems.

### 5.22.6 Approximation Complexity

- APX.
- PTAS.
- FPTAS.
- APX-hardness.
- Inapproximability.
- Gap reductions.
- PCP theorem.

### 5.22.7 Algorithmic Game Theory

- Minimax.
- Nash equilibrium computation.
- Mechanism design.
- Auction algorithms.
- Matching markets.
- Social-choice algorithms.
- Strategic behavior.
- Price of anarchy.

---

## 5.23 State of the Art: Modern Algorithm Research

This section focuses on major contemporary research directions and their implications for practical algorithm engineering.

### 5.23.1 Faster Matrix Multiplication

Research continues to improve the theoretical exponent of matrix multiplication.

Important directions:

- Algebraic matrix multiplication.
- Tensor decomposition.
- Fast rectangular matrix multiplication.
- Communication-avoiding matrix algorithms.
- Hardware-specific matrix kernels.

**Engineering consideration:** A better asymptotic exponent does not guarantee better performance for small or medium-sized matrices.

### 5.23.2 Learned Algorithms and Learned Indexes

**Definition:** Algorithms that use machine-learning models to predict or guide computational decisions.

Examples:

- Learned indexes.
- Learned sorting.
- Learned caching.
- Learned branch prediction.
- Learned query optimization.
- Learned data structures.

A learned index may predict the likely position of a key in sorted data, then use a correction or search procedure to ensure correctness.

Research questions:

- Prediction accuracy.
- Worst-case guarantees.
- Distribution shift.
- Model update cost.
- Memory consumption.
- Training overhead.
- Robustness.

**Important:** A learned algorithm should not sacrifice correctness merely because its predictions are usually accurate.

### 5.23.3 AI-Assisted Algorithm Discovery

AI can assist with:

- Generating algorithm candidates.
- Discovering mathematical patterns.
- Searching algorithm design spaces.
- Optimizing low-level implementations.
- Proving candidate properties.
- Finding counterexamples.
- Discovering improved heuristics.

Research directions include:

- Neural-guided search.
- Reinforcement-learning-based optimization.
- Program synthesis.
- Automated theorem proving.
- Search-guided optimization.
- LLM-assisted code generation.

A generated algorithm still needs independent correctness proofs, complexity analysis and empirical validation.

### 5.23.4 SAT/SMT and Automated Reasoning

Modern SAT and SMT solvers are important algorithmic engines for:

- Formal verification.
- Hardware design.
- Software analysis.
- Planning.
- Scheduling.
- Cryptographic analysis.

Research focuses on:

- Better conflict analysis.
- Clause deletion.
- Preprocessing.
- Parallel solving.
- Theory integration.
- Proof production.
- Incremental solving.

### 5.23.5 Advanced Graph Algorithms

Research directions:

- Dynamic graph algorithms.
- Fully dynamic connectivity.
- Dynamic shortest paths.
- Streaming graph algorithms.
- Massive graph processing.
- Approximate graph algorithms.
- Distributed graph computation.
- Graph sparsification.
- Faster matching algorithms.
- Sublinear graph analysis.

### 5.23.6 Modern Optimization

- Large-scale convex optimization.
- Distributed optimization.
- Stochastic optimization.
- Zeroth-order optimization.
- Black-box optimization.
- Bayesian optimization.
- Differentiable optimization.
- Mixed-integer optimization.
- Robust optimization.
- Distributionally robust optimization.

### 5.23.7 Parallel and Hardware-Aware Algorithms

- GPU-native algorithms.
- Tensor-core algorithms.
- SIMD-oriented algorithms.
- NUMA-aware algorithms.
- Cache-oblivious algorithms.
- Communication-avoiding algorithms.
- FPGA acceleration.
- Distributed-memory algorithms.
- RDMA-aware algorithms.
- Heterogeneous computing.

### 5.23.8 Succinct and Compressed Algorithms

Research focuses on reducing memory requirements while preserving useful query performance.

Examples:

- Succinct trees.
- Compressed indexes.
- Wavelet trees.
- Compressed graph representations.
- Rank/select data structures.
- Compressed text indexes.
- Entropy-compressed representations.

### 5.23.9 Quantum-Classical Hybrid Algorithms

- Variational Quantum Eigensolver.
- Quantum Approximate Optimization Algorithm.
- Hybrid quantum optimization.
- Quantum machine learning.
- Quantum-assisted sampling.

Current practical limitations include noisy hardware, circuit depth, data encoding and the cost of repeated measurements.

### 5.23.10 Algorithmic Sustainability

Algorithm design increasingly considers more than execution time.

Relevant measures:

- Energy consumption.
- Carbon footprint.
- Communication cost.
- Memory consumption.
- Hardware utilization.
- Cooling requirements.
- Computational efficiency.
- Resource reuse.

An algorithm with slightly higher theoretical complexity may be preferable if it dramatically reduces energy or communication costs in a particular environment.

---

## 5.24 Algorithm Engineering and Practical Implementation

### 5.24.1 Theory Versus Practice

Two algorithms with identical asymptotic complexity can have significantly different practical performance.

Factors:

- Constant factors.
- Cache locality.
- Memory allocation.
- Branch prediction.
- Compiler optimization.
- Parallel overhead.
- Input distribution.
- Data representation.
- Hardware architecture.

### 5.24.2 Algorithm Implementation Concerns

- Integer overflow.
- Floating-point precision.
- Stack overflow.
- Recursion depth.
- Memory exhaustion.
- Invalid input.
- Boundary conditions.
- Concurrency.
- Data races.
- Determinism.
- Error propagation.
- Resource cleanup.

### 5.24.3 Algorithm Testing

**Unit testing:** Test individual algorithm behavior.

**Property-based testing:** Generate inputs and validate general properties.

**Differential testing:** Compare independent implementations.

**Fuzz testing:** Generate unusual or malformed inputs.

**Metamorphic testing:** Check relationships between multiple executions when the exact expected result is difficult to determine.

**Stress testing:** Test large and adversarial inputs.

**Benchmarking:** Measure performance under controlled conditions.

### 5.24.4 Benchmarking Methodology

1. Define the performance question.
2. Identify representative inputs.
3. Include best, typical and adversarial distributions.
4. Control hardware and environment.
5. Separate warm-up from measurement.
6. Repeat experiments.
7. Measure latency and throughput separately.
8. Measure memory and allocation behavior.
9. Record compiler and runtime versions.
10. Report distributions, not only a single measurement.

### 5.24.5 Benchmark Metrics

| Metric | Meaning |
|---|---|
| Latency | Time to complete an operation |
| Throughput | Operations per unit time |
| Speedup | Relative performance improvement |
| Efficiency | Parallel speedup relative to resources |
| Memory footprint | Total memory usage |
| Allocation rate | Frequency or volume of allocation |
| Energy per operation | Energy consumed per unit of work |
| Tail latency | High-percentile response time |

---

## 5.25 Practical Algorithm Applications Across Engineering Domains

### 5.25.1 Systems Programming

- Memory allocation algorithms.
- Scheduling algorithms.
- Page replacement.
- Synchronization algorithms.
- Lock-free algorithms.
- Garbage collection.
- Compiler register allocation.

### 5.25.2 Networking

- Routing algorithms.
- Shortest-path algorithms.
- Congestion-control algorithms.
- Packet scheduling.
- Traffic shaping.
- Queue management.
- Packet classification.
- Longest-prefix matching.
- Load balancing.

### 5.25.3 Databases and Fintech

- Transaction scheduling.
- Query optimization.
- Indexing.
- Matching engines.
- Fraud detection.
- Rate limiting.
- Stream processing.
- Settlement optimization.
- Reconciliation.
- Cryptographic verification.

### 5.25.4 Embedded Systems

- Real-time scheduling.
- Fixed-point numerical algorithms.
- Signal filtering.
- Control algorithms.
- Resource-constrained graph search.
- Memory-efficient sorting.
- Sensor fusion.
- Path planning.

### 5.25.5 Security Engineering

- Cryptographic algorithms.
- Signature verification.
- Password hashing.
- Intrusion detection.
- Anomaly detection.
- Graph-based attack analysis.
- Fuzzing.
- Symbolic execution.
- Constraint solving.
- Malware classification.

### 5.25.6 Robotics and Autonomous Systems

- A* and Dijkstra pathfinding.
- D* and D* Lite.
- RRT and RRT*.
- Rapidly exploring random trees.
- SLAM algorithms.
- Kalman filtering.
- Particle filtering.
- Trajectory optimization.
- Model predictive control.
- Assignment and task allocation.

---

## 5.26 Algorithm Tooling and Open-Source Ecosystem

### 5.26.1 Algorithm Libraries

| Ecosystem | Libraries / tools | Purpose |
|---|---|---|
| C++ | STL, Boost Graph Library | General algorithms and graphs |
| Rust | std, petgraph, ndarray | Data structures, graphs and numerical computing |
| Python | NumPy, SciPy, NetworkX | Scientific and graph algorithms |
| Python | scikit-learn | Machine-learning algorithms |
| Python | OR-Tools | Optimization and constraint solving |
| Python | CVXPY | Convex optimization |
| Python | SymPy | Symbolic mathematics |
| C/C++ | SuiteSparse | Sparse matrix algorithms |
| C/C++ | FFTW | Fast Fourier transforms |
| C/C++ | Eigen | Linear algebra |
| GPU | CUDA, ROCm | GPU algorithm execution |
| Graph | GraphBLAS implementations | Graph and sparse linear algebra |
| Optimization | HiGHS | Linear and mixed-integer optimization |
| SAT/SMT | Z3, cvc5, Kissat | Constraint solving |
| Distributed | Apache Spark | Distributed data processing |

### 5.26.2 Algorithm Visualization

Useful tools:

- VisuAlgo.
- Algorithm Visualizer.
- Python Tutor.
- Graphviz.
- Jupyter Notebook.
- NetworkX visualization.
- Interactive sorting visualizers.

### 5.26.3 Algorithm Research Resources

- arXiv.
- ACM Digital Library.
- IEEE Xplore.
- SIAM publications.
- STOC.
- FOCS.
- SODA.
- ICALP.
- NeurIPS.
- ICML.
- ICLR.
- SIGMOD.
- VLDB.
- SIGGRAPH.
- PODC.

Important research areas should be followed through publications, implementation benchmarks and reproducible experiments rather than headline claims alone.

---

## 5.27 Practical Learning and Mastery Roadmap

### Stage 1 — Foundations

Master:

- Big-O, Big-Theta and Big-Omega.
- Recurrence relations.
- Induction.
- Correctness proofs.
- Recursion.
- Brute force.
- Divide and conquer.

**Implementation exercises:**

- Linear search.
- Binary search.
- Euclidean GCD.
- Merge sort.
- Quicksort.
- Insertion sort.

### Stage 2 — Core Algorithmic Paradigms

Master:

- Greedy algorithms.
- Dynamic programming.
- Backtracking.
- Branch and bound.
- Randomized algorithms.

**Implementation exercises:**

- Activity selection.
- Huffman coding.
- Knapsack.
- LCS.
- Edit distance.
- N-Queens.
- Subset sum.
- Randomized quickselect.

### Stage 3 — Graphs and Strings

Master:

- BFS and DFS.
- Topological sorting.
- SCC.
- MST.
- Shortest paths.
- Maximum flow.
- Matching.
- KMP.
- Z-algorithm.
- Aho-Corasick.
- Suffix arrays.

### Stage 4 — Advanced Algorithms

Master:

- Number theory.
- Matrix algorithms.
- FFT.
- Computational geometry.
- Approximation algorithms.
- Online algorithms.
- Streaming algorithms.
- Parameterized algorithms.
- SAT/SMT.

### Stage 5 — Modern Systems and SOTA

Explore:

- Parallel algorithms.
- Distributed algorithms.
- GPU algorithms.
- External-memory algorithms.
- Learned algorithms.
- Learned indexes.
- Advanced optimization.
- Quantum algorithms.
- AI-assisted algorithm discovery.
- Succinct data structures.
- Fine-grained complexity.

### Stage 6 — Practical Projects

| Project | Algorithms and concepts |
|---|---|
| Search engine prototype | Inverted index, ranking, string matching |
| Route planner | Dijkstra, A*, graph representations |
| Transaction matching engine | Sorting, hashing, indexing, optimization |
| Log analytics engine | Streaming, sketches, aggregation |
| Network traffic analyzer | Graphs, queues, sampling, statistics |
| Scheduling engine | Greedy, DP, branch and bound |
| Cryptographic toolkit | Number theory, modular arithmetic, cryptographic primitives |
| Spatial search engine | K-d tree, R-tree, nearest-neighbor |
| Database query executor | Hash join, sort-merge join, indexing |
| Embedded task scheduler | Priority queues, scheduling, real-time algorithms |
| Autonomous path planner | A*, RRT, trajectory optimization |
| Algorithm benchmarking suite | Complexity analysis, profiling, statistical evaluation |

---

## 5.28 Master Reference: Algorithm Selection

| Problem | Starting algorithm or technique |
|---|---|
| Find an element in unsorted data | Linear search |
| Find an element in sorted data | Binary search |
| Find kth smallest element | Quickselect |
| Sort general data | Introsort / Timsort / Merge sort |
| Sort bounded integers | Counting / Radix sort |
| Find shortest unweighted path | BFS |
| Find shortest non-negative weighted path | Dijkstra |
| Handle negative weighted edges | Bellman-Ford |
| Find all-pairs shortest paths | Floyd-Warshall / Johnson |
| Find a minimum spanning tree | Kruskal / Prim |
| Find strongly connected components | Tarjan / Kosaraju |
| Find maximum flow | Dinic / Push-relabel |
| Match bipartite vertices | Hopcroft-Karp |
| Match weighted assignments | Hungarian |
| Find a pattern in text | KMP / Z / Rabin-Karp |
| Find multiple patterns | Aho-Corasick |
| Find a convex hull | Graham scan / Monotone chain |
| Solve overlapping subproblems | Dynamic programming |
| Explore constrained candidates | Backtracking |
| Optimize a combinatorial objective | Branch and bound |
| Approximate an NP-hard problem | Approximation / heuristic |
| Process a large data stream | Streaming algorithms |
| Estimate distinct elements | HyperLogLog |
| Estimate frequencies | Count-Min Sketch |
| Test approximate membership | Bloom filter |
| Optimize continuous objectives | Gradient-based / numerical optimization |
| Solve constraint systems | SAT / SMT / CSP |
| Process data beyond RAM | External-memory algorithms |
| Accelerate independent computations | Parallel algorithms |
| Find solutions using small parameters | FPT algorithms |

---

## 5.29 Essential Algorithmic Principles — Final Recall

1. **Correctness before optimization:** An incorrect fast algorithm is still incorrect.
2. **Understand input constraints:** The same problem can require entirely different algorithms at different scales.
3. **Choose the right representation:** Data representation can determine algorithm efficiency.
4. **Analyze more than time:** Memory, I/O, communication and energy also matter.
5. **Understand worst-case behavior:** Average performance alone may hide pathological inputs.
6. **Use mathematical guarantees:** Distinguish exact, approximate, randomized and heuristic results.
7. **Exploit problem structure:** Ordering, sparsity, convexity, independence and monotonicity often unlock efficient solutions.
8. **Benchmark real implementations:** Asymptotic complexity is not a complete performance prediction.
9. **Account for hardware:** Cache, memory bandwidth, SIMD and parallelism influence actual speed.
10. **Keep algorithms reproducible:** Correctness and performance claims should be testable.
11. **Do not confuse heuristics with guarantees:** A good practical result is not automatically an optimal one.
12. **Understand the computational model:** Classical, parallel, distributed and quantum algorithms operate under different assumptions.
13. **Study modern research critically:** New algorithms need independent validation and comparison.
14. **Prefer robust engineering:** Correctness, security, maintainability and predictable performance matter alongside speed.

**Core principle:** Algorithm engineering combines mathematical reasoning, problem structure, computational complexity, implementation quality and empirical validation. The strongest algorithm is not necessarily the one with the best theoretical asymptotic bound; it is the one that meets the actual correctness, performance, resource and reliability requirements of its problem.