# **2. MATHEMATICAL FOUNDATIONS**

Mathematics provides the formal language and reasoning tools used throughout computer science and computer engineering. It helps us describe computation, prove correctness, analyze complexity, model uncertainty, design algorithms, understand physical systems, and optimize software and hardware.

Mathematics in CSE can be organized into three broad areas:

```
                 MATHEMATICAL FOUNDATIONS
                           |
          +----------------+----------------+
          |                |                |
     LOGIC & PROOF    DISCRETE MATH    CONTINUOUS & APPLIED
          |                |                |
      Reasoning       Structures       Modeling systems
      Correctness     Combinatorics    Probability
      Formal proof    Graph theory     Statistics
                       Number theory   Linear algebra
                       Boolean algebra Calculus
                                       Optimization
                                       Information theory
```

## **2.1 Logic & Proof**

Logic establishes the rules for valid reasoning. Proof techniques allow us to demonstrate that mathematical statements, algorithms, and systems satisfy particular properties.

### **2.1.1 Propositional Logic**

**Definition:** Propositional logic studies propositions: statements that have exactly one truth value, either true or false.

Examples:

- `P`: The server is running.
- `Q`: The database is available.
- `R`: The transaction is successful.

A compound proposition combines simpler propositions using logical connectives.

**Logical connectives**

| Symbol                    | Name          | Meaning                         |
| ------------------------- | ------------- | ------------------------------- |
| \\(¬P\\)                  | NOT           | Negation of P                   |
| \\(P \land Q\\)           | AND           | Both P and Q are true           |
| \\(P \lor Q\\)            | OR            | At least one is true            |
| \\(P \oplus Q\\)          | XOR           | Exactly one is true             |
| \\(P \rightarrow Q\\)     | Implication   | If P, then Q                    |
| \\(P \leftrightarrow Q\\) | Biconditional | P and Q have equal truth values |

**Truth tables**

A truth table enumerates every possible combination of input truth values and calculates the result.

| P | Q | \\(P \land Q\\) | \\(P \lor Q\\) | \\(P \rightarrow Q\\) | \\(P \leftrightarrow Q\\) |
| - | - | --------------- | -------------- | --------------------- | ------------------------- |
| T | T | T               | T              | T                     | T                         |
| T | F | F               | T              | F                     | F                         |
| F | T | F               | T              | T                     | F                         |
| F | F | F               | F              | T                     | T                         |

Important observations:

- AND is true only when both operands are true.
- OR is true when at least one operand is true.
- Implication is false only when its premise is true and its conclusion is false.
- Biconditional is true when both operands have the same truth value.

**Logical equivalence**

Two propositions are logically equivalent when they have identical truth values for every possible assignment.

Notation:

\\[ P \equiv Q \\]

Important equivalences:

| Law             | Expression                                          |
| --------------- | --------------------------------------------------- |
| Double negation | \\(¬(¬P) \equiv P\\)                                |
| De Morgan       | \\(¬(P \land Q) \equiv ¬P \lor ¬Q\\)                |
| De Morgan       | \\(¬(P \lor Q) \equiv ¬P \land ¬Q\\)                |
| Implication     | \\(P \rightarrow Q \equiv ¬P \lor Q\\)              |
| Contrapositive  | \\(P \rightarrow Q \equiv ¬Q \rightarrow ¬P\\)      |
| Commutative     | \\(P \land Q \equiv Q \land P\\)                    |
| Associative     | \\((P \land Q)\land R \equiv P\land(Q\land R)\\)    |
| Distributive    | \\(P\land(Q\lor R)\equiv(P\land Q)\lor(P\land R)\\) |

**Necessary and sufficient conditions**

For an implication \\(P \rightarrow Q\\):

- P is a sufficient condition for Q.
- Q is a necessary condition for P.

Example:

"If a number is divisible by 4, it is even."

- Divisibility by 4 is sufficient for being even.
- Being even is necessary for divisibility by 4.

The reverse implication is not necessarily true.

**Tautology, contradiction and contingency**

- **Tautology:** Always true, such as \\(P \lor ¬P\\).
- **Contradiction:** Always false, such as \\(P \land ¬P\\).
- **Contingency:** True for some assignments and false for others.

**Inference rules**

Inference rules determine which conclusions can validly be derived from premises.

| Rule                     | Form                                                        | Meaning                             |
| ------------------------ | ----------------------------------------------------------- | ----------------------------------- |
| Modus ponens             | \\(P,\ P\rightarrow Q \vdash Q\\)                           | Affirm the premise                  |
| Modus tollens            | \\(¬Q,\ P\rightarrow Q \vdash ¬P\\)                         | Deny the conclusion                 |
| Hypothetical syllogism   | \\(P\rightarrow Q,\ Q\rightarrow R \vdash P\rightarrow R\\) | Chain implications                  |
| Disjunction elimination  | \\(P\lor Q,\ ¬P \vdash Q\\)                                 | Eliminate an impossible alternative |
| Conjunction introduction | \\(P,\ Q \vdash P\land Q\\)                                 | Combine facts                       |

**Example:**

```
Premise 1: If authentication succeeds, access is granted.
Premise 2: Authentication succeeds.
Conclusion: Access is granted.
```

This is an application of modus ponens.

**Why it matters**

Propositional logic is fundamental to:

- Digital circuit design.
- Conditional expressions and program control flow.
- Boolean query construction.
- Formal verification.
- Constraint solving.
- SAT solvers and automated reasoning.
- Security policy evaluation.

### **2.1.2 Predicate Logic**

**Definition:** Predicate logic extends propositional logic by introducing variables, predicates, and quantifiers. It allows us to express statements about objects and their relationships.

A predicate represents a property or relationship.

Examples:

\\[ Human(x) \\]

means that x is human.

\\[ GreaterThan(x,y) \\]

means that x is greater than y.

**Quantifiers**

| Symbol         | Name             | Meaning                           |
| -------------- | ---------------- | --------------------------------- |
| \\(\forall\\)  | Universal        | For every element                 |
| \\(\exists\\)  | Existential      | There exists at least one element |
| \\(\exists!\\) | Unique existence | Exactly one element exists        |

Examples:

**Universal statement**

\\[ \forall x \in \mathbb{N},\quad x+0=x \\]

Every natural number remains unchanged when zero is added.

**Existential statement**

\\[ \exists x \in \mathbb{Z},\quad x^2=9 \\]

There exists an integer whose square is 9.

**Unique existence**

\\[ \exists!x,\quad x+2=5 \\]

Exactly one value of x satisfies the equation.

**Negation of quantifiers**

Quantifier negation is important in mathematical proofs and formal specifications.

\\[ ¬(\forall x,\ P(x)) \equiv \exists x,\ ¬P(x) \\]

\\[ ¬(\exists x,\ P(x)) \equiv \forall x,\ ¬P(x) \\]

In plain language:

- "Not everything satisfies P" means at least one thing does not satisfy P.
- "Nothing satisfies P" means every thing fails P.

**Scope and bound variables**

A variable is bound when it falls within the scope of a quantifier.

For example:

\\[ \forall x,\ P(x,y) \\]

Here x is bound, while y is free.

This distinction matters in mathematical logic, programming-language semantics, and formal specification.

**Domains of discourse**

A quantifier must be interpreted over a domain.

For example:

\\[ \forall x,\ x>0 \\]

has different meanings depending on whether x ranges over positive integers, all integers, or real numbers.

**Why it matters**

Predicate logic is used in:

- Formal specifications and program verification.
- Database query semantics.
- Type theory.
- Artificial intelligence and knowledge representation.
- Automated theorem proving.
- Mathematical definitions and algorithm correctness.

### **2.1.3 Proof Techniques**

A proof is a logically valid argument establishing that a mathematical statement follows from accepted assumptions.

A statement commonly has the form:

\\[ P \rightarrow Q \\]

The goal is to establish that whenever P is true, Q must also be true.

| Technique              | Method                                                 | When to use                             |
| ---------------------- | ------------------------------------------------------ | --------------------------------------- |
| Direct proof           | Assume P and derive Q                                  | Straightforward implications            |
| Contrapositive         | Prove \\(¬Q\rightarrow¬P\\)                            | When the reverse direction is easier    |
| Contradiction          | Assume the claim is false and derive an impossibility  | When direct reasoning is difficult      |
| Mathematical induction | Base case plus inductive step                          | Statements over natural numbers         |
| Strong induction       | Assume all smaller cases                               | Recurrences and recursive structures    |
| Structural induction   | Induct over a recursive structure                      | Trees, expressions and formal languages |
| Construction           | Build an explicit example                              | Existence proofs                        |
| Exhaustion             | Check every possible case                              | Finite possibilities                    |
| Counterexample         | Find one violating instance                            | Disproving universal claims             |
| Diagonalization        | Construct an object differing from every listed object | Uncountability and undecidability       |

**Direct proof**

To prove:

\\[ P \rightarrow Q \\]

Assume P and logically derive Q.

Example: If n is even, then \\(n^2\\) is even.

Let:

\\[ n=2k \\]

Then:

\\[ n^2=4k^2=2(2k^2) \\]

Therefore, \\(n^2\\) is even.

**Proof by contrapositive**

The implication:

\\[ P\rightarrow Q \\]

is equivalent to:

\\[ ¬Q\rightarrow¬P \\]

Example: Prove that if \\(n^2\\) is odd, then n is odd.

Contrapositive:

If n is even, then \\(n^2\\) is even.

This follows from the direct proof above.

**Proof by contradiction**

Assume the opposite of the statement and derive a contradiction.

Example: Prove that there is no largest prime number.

Assume there are finitely many primes:

\\[ p_1,p_2,\ldots,p_n \\]

Construct:

\\[ N=p_1p_2\cdots p_n+1 \\]

N is not divisible by any prime in the assumed complete list. It must either be prime itself or have a prime factor not in the list. Both possibilities contradict the assumption that the list contains every prime.

**Mathematical induction**

Induction proves statements over natural numbers.

Structure:

```
1. Base case
   Prove P(1).

2. Inductive hypothesis
   Assume P(k) is true.

3. Inductive step
   Prove P(k+1) using P(k).

4. Conclusion
   P(n) is true for all applicable n.
```

Example:

\\[ \sum\_{i=1}^{n}i=\frac{n(n+1)}{2} \\]

Base case:

\\[ 1=\frac{1(1+1)}{2}=1 \\]

Assume the statement holds for n:

\\[ \sum\_{i=1}^{n}i=\frac{n(n+1)}{2} \\]

For n+1:

\\[ \begin{aligned} \sum\_{i=1}^{n+1}i &=\frac{n(n+1)}{2}+(n+1)\\\ &=\frac{(n+1)(n+2)}{2} \end{aligned} \\]

Therefore, the statement holds for n+1.

**Strong induction**

Unlike ordinary induction, the inductive hypothesis assumes that all earlier cases are true.

It is particularly useful when a case depends on multiple previous cases.

**Structural induction**

Used for recursively defined structures.

Example: To prove a property about every binary tree:

1. Prove it for the empty tree or leaf.
2. Assume it holds for the left and right subtrees.
3. Prove it for the tree formed from those subtrees.

**Counterexamples**

To disprove:

\\[ \forall x,\ P(x) \\]

it is sufficient to find one x for which P(x) is false.

Example:

Claim: Every prime number is odd.

Counterexample: 2.

Therefore, the claim is false.

**Diagonalization**

Diagonalization constructs an object that differs from every object in an assumed complete enumeration.

Cantor's diagonal argument demonstrates that the real numbers in an interval such as \\((0,1)\\) cannot be listed in a sequence.

The same broad reasoning technique appears in theoretical computer science, especially in proofs of undecidability.

**Why it matters**

Proofs establish:

- Algorithm correctness.
- Termination.
- Data structure invariants.
- Security properties.
- Complexity bounds.
- Mathematical consistency.
- Limits of computation.

**Recall:** Direct, contrapositive, contradiction, induction, construction, counterexample, diagonalization.

## **2.2 Discrete Structures**

Discrete mathematics studies structures composed of distinct, countable elements rather than continuously varying quantities.

It is particularly important because computers manipulate discrete information: bits, integers, instructions, states, symbols, and finite structures.

### **2.2.1 Sets**

**Definition:** A set is an unordered collection of distinct elements.

Example:

\\[ A=\\{1,2,3,4\\} \\]

Important notation:

| Symbol               | Meaning           |
| -------------------- | ----------------- |
| \\(\in\\)            | Element of        |
| \\(\notin\\)         | Not an element of |
| \\(\subseteq\\)      | Subset            |
| \\(\subset\\)        | Proper subset     |
| \\(\varnothing\\)    | Empty set         |
| \\(\cup\\)           | Union             |
| \\(\cap\\)           | Intersection      |
| \\(\setminus\\)      | Difference        |
| \\(A^c\\)            | Complement        |
| \\(A\times B\\)      | Cartesian product |
| \\(\mathcal{P}(A)\\) | Power set         |
| \\(\|A\|\\)          | Cardinality       |

**Set operations**

Let:

\\[ A=\\{1,2,3\\} \\]

\\[ B=\\{3,4,5\\} \\]

Then:

- Union: \\(A\cup B=\\{1,2,3,4,5\\}\\)
- Intersection: \\(A\cap B=\\{3\\}\\)
- Difference: \\(A\setminus B=\\{1,2\\}\\)
- Symmetric difference: \\(A\triangle B=\\{1,2,4,5\\}\\)

**Cartesian product**

\\[ A\times B=\\{(a,b)\mid a\in A,\ b\in B\\} \\]

It contains every ordered pair formed from an element of A and an element of B.

**Power set**

The power set contains every subset of a set.

If:

\\[ A=\\{a,b\\} \\]

then:

\\[ \mathcal{P}(A)=\\{\varnothing,\\{a\\},\\{b\\},\\{a,b\\}\\} \\]

For a finite set with n elements:

\\[ |\mathcal{P}(A)|=2^n \\]

**Cardinality**

Cardinality measures the number of elements in a set.

Finite sets can be counted directly. Infinite sets require more careful definitions.

Examples:

- Natural numbers are countably infinite.
- Integers are countably infinite.
- Real numbers are uncountably infinite.

**Why it matters**

Sets form the mathematical basis of:

- Database relations.
- Data modeling.
- Type systems.
- Search and filtering.
- Formal language theory.
- Graphs and combinatorics.

### **2.2.2 Relations**

**Definition:** A binary relation R from A to B is a subset of the Cartesian product:

\\[ R\subseteq A\times B \\]

A relation expresses which elements are associated with which other elements.

Example:

Let A be a set of people and B a set of projects. A relation can represent which person works on which project.

**Properties of relations**

For a relation R on set A:

| Property      | Definition                        |
| ------------- | --------------------------------- |
| Reflexive     | \\(aRa\\) for every a             |
| Irreflexive   | \\(aRa\\) is false for every a    |
| Symmetric     | \\(aRb\rightarrow bRa\\)          |
| Antisymmetric | \\(aRb\land bRa\rightarrow a=b\\) |
| Asymmetric    | \\(aRb\rightarrow ¬(bRa)\\)       |
| Transitive    | \\(aRb\land bRc\rightarrow aRc\\) |

**Equivalence relations**

A relation is an equivalence relation if it is:

- Reflexive.
- Symmetric.
- Transitive.

Equivalence relations partition a set into equivalence classes.

Example: Two integers are equivalent modulo 3 if their difference is divisible by 3.

\\[ a\equiv b\pmod 3 \\]

This divides integers into three equivalence classes according to their remainder.

**Partial orders**

A partial order is:

- Reflexive.
- Antisymmetric.
- Transitive.

Example: The subset relation \\(\subseteq\\) on sets.

Not every pair of elements must be comparable. This is why it is called a partial order.

**Total orders**

A total order is a partial order in which every pair of elements is comparable.

Example: The ordinary ordering of integers.

**Why it matters**

Relations are used in:

- Relational databases.
- Dependency modeling.
- Scheduling.
- Graph construction.
- Ordering systems.
- Formal semantics.

### **2.2.3 Functions and Mappings**

**Definition:** A function maps every element in a domain to exactly one element in a codomain.

\\[ f:A\rightarrow B \\]

- Domain: A, the set of inputs.
- Codomain: B, the declared output set.
- Image or range: The elements of B actually produced by the function.

**Types of functions**

| Type       | Definition                                 |
| ---------- | ------------------------------------------ |
| Injective  | Different inputs produce different outputs |
| Surjective | Every codomain element is reached          |
| Bijective  | Both injective and surjective              |
| Constant   | Every input maps to the same output        |
| Identity   | Every element maps to itself               |
| Inverse    | Reverses a bijective mapping               |

Injectivity:

\\[ f(a)=f(b)\rightarrow a=b \\]

Surjectivity:

\\[ \forall y\in B,\ \exists x\in A:\ f(x)=y \\]

Bijectivity:

\\[ \text{Injective}+\text{Surjective} \\]

A function has an inverse function over its codomain when it is bijective.

**Composition**

For functions:

\\[ f:A\rightarrow B \\]

\\[ g:B\rightarrow C \\]

their composition is:

\\[ (g\circ f)(x)=g(f(x)) \\]

**Why it matters**

Functions are fundamental to:

- Mathematical modeling.
- Programming functions.
- Transformations.
- Algorithms.
- Functional programming.
- Machine learning.

### **2.2.4 Counting and Combinatorics**

Combinatorics studies counting, arrangements, selections, and combinations of discrete objects.

It is useful when calculating the number of possible states, configurations, schedules, paths, or outcomes.

**Addition principle**

If one task can be performed in m ways and another mutually exclusive task in n ways, the total number of choices is:

\\[ m+n \\]

**Multiplication principle**

If a process has two independent stages with m and n possibilities, respectively:

\\[ m\times n \\]

Example: A password with four positions, each having ten possible digits, has:

\\[ 10^4=10,000 \\]

possible combinations.

**Factorial**

\\[ n!=n(n-1)(n-2)\cdots 1 \\]

By convention:

\\[ 0!=1 \\]

**Permutations**

Permutations count ordered arrangements.

\\[ P(n,k)=\frac{n!}{(n-k)!} \\]

Example: Arranging three people selected from five:

\\[ P(5,3)=60 \\]

**Combinations**

Combinations count unordered selections.

\\[ C(n,k)=\binom nk=\frac{n!}{k!(n-k)!} \\]

Example: Selecting three people from five:

\\[ \binom 53=10 \\]

**Permutation vs combination**

| Question               | Concept     |
| ---------------------- | ----------- |
| Does order matter?     | Permutation |
| Does order not matter? | Combination |

**Pigeonhole principle**

If more than n objects are placed into n containers, at least one container contains more than one object.

Generalized form:

If N objects are distributed among k containers, at least one contains:

\\[ \left\lceil\frac Nk\right\rceil \\]

objects.

Applications include collision arguments, hashing analysis, and existence proofs.

**Inclusion–exclusion**

For two sets:

\\[ |A\cup B|=|A|+|B|-|A\cap B| \\]

For three sets:

\\[ \begin{aligned} |A\cup B\cup C| ={}&|A|+|B|+|C|\\\ &-|A\cap B|-|A\cap C|-|B\cap C|\\\ &+|A\cap B\cap C| \end{aligned} \\]

It prevents double-counting when combining overlapping groups.

**Binomial theorem**

\\[ (a+b)^n=\sum\_{k=0}^{n}\binom nk a^{n-k}b^k \\]

It connects combinatorics, algebra, probability, and algorithm analysis.

**Recurrence relations**

A recurrence defines a sequence using earlier values.

Example: Fibonacci sequence:

\\[ F(n)=F(n-1)+F(n-2) \\]

with:

\\[ F(0)=0,\quad F(1)=1 \\]

Recurrences are important for analyzing recursive algorithms.

**Master theorem**

For divide-and-conquer recurrences of the form:

\\[ T(n)=aT(n/b)+f(n) \\]

where \\(a\geq1\\), \\(b>1\\), and \\(f(n)\\) is asymptotically positive, compare \\(f(n)\\) with:

\\[ n^{\log_b a} \\]

The main cases are:

1\. If \\(f(n)\\) is polynomially smaller, then:

\\[ T(n)=\Theta(n^{\log_b a}) \\]

2\. If \\(f(n)\\) is of the same order, subject to the regularity conditions of the theorem:

\\[ T(n)=\Theta(n^{\log_b a}\log n) \\]

3\. If \\(f(n)\\) is polynomially larger and the regularity condition holds:

\\[ T(n)=\Theta(f(n)) \\]

The theorem is not applicable to every recurrence.

**Generating functions**

A generating function represents a sequence as coefficients of a power series:

\\[ G(x)=\sum\_{n=0}^{\infty}a_nx^n \\]

They help solve recurrences and counting problems.

**Why it matters**

Combinatorics and recurrence analysis support:

- Algorithm complexity.
- Cryptography.
- Probability.
- Scheduling.
- Optimization.
- Dynamic programming.
- Computational complexity theory.

### **2.2.5 Modular Arithmetic**

**Definition:** Modular arithmetic studies integer arithmetic where values wrap around after reaching a fixed modulus.

\\[ a\equiv b\pmod n \\]

means that n divides \\(a-b\\).

Example:

\\[ 17\equiv5\pmod{12} \\]

Both numbers have the same remainder when divided by 12.

**Operations**

\\[ (a+b)\bmod n \\]

\\[ (a-b)\bmod n \\]

\\[ (a\times b)\bmod n \\]

Example:

\\[ (8+9)\bmod 10=7 \\]

**Congruence properties**

If:

\\[ a\equiv b\pmod n \\]

and:

\\[ c\equiv d\pmod n \\]

then:

\\[ a+c\equiv b+d\pmod n \\]

\\[ ac\equiv bd\pmod n \\]

**Modular inverse**

The modular inverse of a modulo n is an integer \\(a^{-1}\\) satisfying:

\\[ aa^{-1}\equiv1\pmod n \\]

It exists if and only if:

\\[ \gcd(a,n)=1 \\]

Example:

\\[ 3\times7=21\equiv1\pmod{10} \\]

Therefore:

\\[ 3^{-1}\equiv7\pmod{10} \\]

**Chinese Remainder Theorem**

The Chinese Remainder Theorem provides a solution to systems of congruences when the moduli are pairwise coprime.

Example:

\\[ x\equiv2\pmod3 \\]

\\[ x\equiv3\pmod5 \\]

The smallest nonnegative solution is:

\\[ x=8 \\]

**Applications**

- Cryptography.
- Hashing.
- Cyclic counters.
- Clock arithmetic.
- Pseudorandom number generation.
- Checksums and error detection.
- Efficient arithmetic with large integers.

### **2.2.6 Number Theory**

Number theory studies integers and their mathematical properties.

It has a particularly important role in cryptography and computational security.

**Divisibility**

\\[ a\mid b \\]

means there exists an integer k such that:

\\[ b=ak \\]

**Prime numbers**

A prime number is an integer greater than 1 whose only positive divisors are 1 and itself.

Examples:

\\[ 2,3,5,7,11,13,\ldots \\]

The number 1 is not prime.

**Fundamental theorem of arithmetic**

Every integer greater than 1 can be expressed uniquely as a product of prime numbers, apart from the ordering of the factors.

Example:

\\[ 60=2^2\times3\times5 \\]

**Greatest common divisor**

The GCD is the largest positive integer dividing both numbers.

Euclid's algorithm:

\\[ \gcd(a,b)=\gcd(b,a\bmod b) \\]

Example:

\\[ \gcd(48,18)=6 \\]

Its running time is logarithmic in the size of the smaller input, measured in the usual arithmetic-operation model.

**Extended Euclidean algorithm**

Computes integers x and y such that:

\\[ ax+by=\gcd(a,b) \\]

It is used to calculate modular inverses.

**Euler's totient function**

\\[ \phi(n) \\]

counts the positive integers up to n that are relatively prime to n.

For a prime p:

\\[ \phi(p)=p-1 \\]

For distinct primes p and q:

\\[ \phi(pq)=(p-1)(q-1) \\]

**Fermat's Little Theorem**

For prime p and integer a not divisible by p:

\\[ a^{p-1}\equiv1\pmod p \\]

**Euler's theorem**

If:

\\[ \gcd(a,n)=1 \\]

then:

\\[ a^{\phi(n)}\equiv1\pmod n \\]

**Chinese Remainder Theorem**

Number theory also uses CRT to transform certain computations modulo a composite number into computations modulo smaller, relatively prime factors.

**Primality testing**

Determines whether a number is prime.

Important approaches include:

- Trial division.
- Sieve of Eratosthenes.
- Fermat-based tests.
- Miller–Rabin probabilistic testing.
- Deterministic primality algorithms.

**Factorization**

Integer factorization decomposes a composite number into prime factors.

This is computationally difficult for sufficiently large, appropriately selected integers using known classical methods, which is one reason RSA can be secure when correctly implemented.

**Applications**

- RSA and other cryptographic systems.
- Digital signatures.
- Key generation.
- Modular arithmetic.
- Hash constructions.
- Computational complexity.

### **2.2.7 Graph Theory**

**Definition:** A graph is a mathematical structure consisting of vertices and edges.

\\[ G=(V,E) \\]

- V: Set of vertices.
- E: Set of edges connecting vertices.

Example:

```
A ----- B
|       |
|       |
C ----- D
```

**Graph types**

| Type       | Description                                  |
| ---------- | -------------------------------------------- |
| Undirected | Edges have no direction                      |
| Directed   | Edges have direction                         |
| Weighted   | Edges carry numerical weights                |
| Unweighted | Edges have no assigned weights               |
| Simple     | No self-loops or parallel edges              |
| Multigraph | May contain parallel edges                   |
| Bipartite  | Vertices divide into two independent groups  |
| Complete   | Every distinct pair of vertices is connected |
| DAG        | Directed acyclic graph                       |

**Important terminology**

- Degree: Number of incident edges for an undirected graph.
- In-degree: Number of incoming edges.
- Out-degree: Number of outgoing edges.
- Path: Sequence of connected vertices.
- Cycle: Path returning to its starting vertex.
- Connected component: Maximal connected subgraph.
- Diameter: Maximum shortest-path distance between vertices in a connected graph.
- Bridge: Edge whose removal increases the number of connected components.
- Articulation point: Vertex whose removal increases the number of connected components.

**Graph representations**

| Representation   | Description                       | Common use               |
| ---------------- | --------------------------------- | ------------------------ |
| Adjacency matrix | Two-dimensional connection matrix | Dense graphs             |
| Adjacency list   | Each vertex stores neighbors      | Sparse graphs            |
| Edge list        | Collection of edges               | Edge-oriented algorithms |

For a graph with V vertices:

- Adjacency matrix requires \\(O(V^2)\\) space.
- Adjacency list generally requires \\(O(V+E)\\) space.

**Graph traversal**

Breadth-first search (BFS):

- Explores vertices level by level.
- Uses a queue.
- Finds shortest paths in unweighted graphs.
- Complexity: \\(O(V+E)\\) using adjacency lists.

Depth-first search (DFS):

- Explores deeply before backtracking.
- Uses a stack or recursion.
- Useful for cycle detection, connected components, and topological sorting.
- Complexity: \\(O(V+E)\\) using adjacency lists.

**Shortest-path algorithms**

| Algorithm      | Purpose                                                            |
| -------------- | ------------------------------------------------------------------ |
| BFS            | Shortest paths in unweighted graphs                                |
| Dijkstra       | Nonnegative weighted edges                                         |
| Bellman–Ford   | Allows negative edge weights and detects reachable negative cycles |
| Floyd–Warshall | All-pairs shortest paths                                           |
| A\*            | Goal-directed shortest-path search using a heuristic               |

**Minimum spanning tree**

A spanning tree connects all vertices without cycles.

A minimum spanning tree minimizes total edge weight.

Important algorithms:

- Kruskal's algorithm.
- Prim's algorithm.

**Topological sorting**

A topological ordering is a linear ordering of vertices in a DAG such that every directed edge points from an earlier vertex to a later vertex.

Applications include:

- Build systems.
- Dependency resolution.
- Task scheduling.
- Package management.

**Graph coloring**

Assign colors to vertices so that adjacent vertices have different colors.

Applications include:

- Register allocation.
- Timetable scheduling.
- Frequency assignment.

**Matching**

A matching is a set of edges that do not share endpoints.

Applications include:

- Job assignment.
- Resource allocation.
- Bipartite matching.

**Network flows**

A flow network contains capacities on directed edges.

The maximum-flow problem seeks the greatest flow from a source to a destination without violating capacity constraints.

The max-flow min-cut theorem states:

\\[ \text{Maximum flow}=\text{Minimum cut capacity} \\]

Important algorithms include:

- Ford–Fulkerson.
- Edmonds–Karp.
- Dinic's algorithm.

**Why it matters**

Graph theory is used in:

- Computer networks.
- Routing.
- Social networks.
- Distributed systems.
- Dependency management.
- Cybersecurity attack graphs.
- Transportation systems.
- Knowledge graphs.

### **2.2.8 Trees**

A tree is a connected, undirected graph containing no cycles.

For a tree with n vertices:

\\[ |E|=n-1 \\]

**Tree terminology**

- Root: Designated starting vertex.
- Parent: Immediate predecessor of a node.
- Child: Immediate successor of a node.
- Leaf: Node with no children.
- Depth: Distance from root.
- Height: Longest downward path to a leaf.
- Subtree: Tree formed by a node and its descendants.

**Common tree structures**

| Structure          | Purpose                            |
| ------------------ | ---------------------------------- |
| Binary tree        | Each node has at most two children |
| Binary search tree | Maintains ordered search structure |
| AVL tree           | Self-balancing binary search tree  |
| Red-black tree     | Approximately balanced search tree |
| Heap               | Efficient priority management      |
| B-tree             | Multiway balanced search structure |
| Trie               | Prefix-based string search         |
| Segment tree       | Range queries and updates          |
| Fenwick tree       | Efficient prefix-sum operations    |

**Binary search tree property**

For a conventional BST:

- Values in the left subtree are smaller than the node.
- Values in the right subtree are larger than the node.

The exact convention for duplicate values depends on the implementation.

**Heap property**

A min-heap ensures every parent is no greater than its children.

A max-heap ensures every parent is no smaller than its children.

**Why it matters**

Trees are foundational to:

- File systems.
- Database indexes.
- Compilers.
- Memory management.
- Search algorithms.
- Priority queues.
- Hierarchical data representation.

### **2.2.9 Boolean Algebra**

**Definition:** Boolean algebra is an algebraic system operating on two values:

\\[ \\{0,1\\} \\]

where 0 represents false and 1 represents true.

**Basic operations**

| Operation | Symbol             | Meaning                        |
| --------- | ------------------ | ------------------------------ |
| AND       | \\(A\land B\\)     | True when both are true        |
| OR        | \\(A\lor B\\)      | True when at least one is true |
| NOT       | \\(¬A\\)           | Reverses the value             |
| NAND      | \\(¬(A\land B)\\)  | NOT AND                        |
| NOR       | \\(¬(A\lor B)\\)   | NOT OR                         |
| XOR       | \\(A\oplus B\\)    | True when inputs differ        |
| XNOR      | \\(¬(A\oplus B)\\) | True when inputs match         |

**Important Boolean laws**

| Law          | Expression                                     |
| ------------ | ---------------------------------------------- |
| Identity     | \\(A\land1=A;\ A\lor0=A\\)                     |
| Null         | \\(A\land0=0;\ A\lor1=1\\)                     |
| Idempotent   | \\(A\land A=A;\ A\lor A=A\\)                   |
| Complement   | \\(A\land¬A=0;\ A\lor¬A=1\\)                   |
| Commutative  | \\(A\land B=B\land A\\)                        |
| Associative  | \\((A\land B)\land C=A\land(B\land C)\\)       |
| Distributive | \\(A\land(B\lor C)=(A\land B)\lor(A\land C)\\) |
| Absorption   | \\(A\land(A\lor B)=A\\)                        |
| De Morgan    | \\(¬(A\land B)=¬A\lor¬B\\)                     |

**Canonical forms**

Sum of Products (SOP):

An OR of AND terms.

Example:

\\[ AB+¬AC \\]

Product of Sums (POS):

An AND of OR terms.

Example:

\\[ (A+B)(¬A+C) \\]

**Logic gates**

Boolean operations can be implemented as physical logic gates.

```
A ----\
       AND ---- Output
B ----/
```

Important gates:

- AND.
- OR.
- NOT.
- NAND.
- NOR.
- XOR.
- XNOR.

NAND and NOR are universal gates because either one can be used alone to construct any Boolean function.

**Karnaugh maps**

Karnaugh maps provide a visual method for simplifying Boolean expressions.

They group adjacent cells representing minterms or maxterms to eliminate unnecessary variables.

**Why it matters**

Boolean algebra is central to:

- Digital electronics.
- CPU design.
- Logic circuits.
- Hardware description languages.
- Control logic.
- Bitwise operations.
- Formal verification.

**Recall:** Sets, relations, functions, counting, recurrence, modular arithmetic, number theory, graphs, trees, Boolean algebra.

## **2.3 Continuous & Applied Mathematics**

Continuous mathematics studies quantities that vary over continuous domains. Applied mathematics uses mathematical models to describe and solve real-world computational and engineering problems.

### **2.3.1 Probability Theory**

**Definition:** Probability theory mathematically describes uncertainty and random events.

A probability space consists of:

\\[ (\Omega,\mathcal{F},P) \\]

- \\(\Omega\\): Sample space containing possible outcomes.
- \\(\mathcal{F}\\): Collection of measurable events.
- P: Probability measure.

**Probability axioms**

1\. Non-negativity:

\\[ P(A)\geq0 \\]

2\. Normalization:

\\[ P(\Omega)=1 \\]

3\. Countable additivity: For pairwise disjoint events,

\\[ P\left(\bigcup_i A_i\right)=\sum_iP(A_i) \\]

**Basic probability rules**

Complement:

\\[ P(A^c)=1-P(A) \\]

Addition:

\\[ P(A\cup B)=P(A)+P(B)-P(A\cap B) \\]

**Conditional probability**

The probability of A occurring given that B has occurred:

\\[ P(A\mid B)=\frac{P(A\cap B)}{P(B)} \\]

provided \\(P(B)>0\\).

**Bayes' theorem**

\\[ P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)} \\]

Bayes' theorem updates prior beliefs using observed evidence.

Example: A fraud detection system estimates the probability that a transaction is fraudulent after observing suspicious transaction characteristics.

**Independence**

Events A and B are independent if:

\\[ P(A\cap B)=P(A)P(B) \\]

Independence does not mean that two events are mutually exclusive.

**Random variables**

A random variable maps outcomes of a random experiment to numerical values.

Types:

- Discrete random variable.
- Continuous random variable.

**Expected value**

For a discrete random variable:

\\[ E[X]=\sum_x xP(X=x) \\]

For a continuous random variable with density f:

\\[ E[X]=\int\_{-\infty}^{\infty}xf(x)\\,dx \\]

Expected value represents the probability-weighted average.

**Variance**

\\[ Var(X)=E[(X-E[X])^2] \\]

Equivalent expression:

\\[ Var(X)=E[X^2]-E[X]^2 \\]

Standard deviation:

\\[ \sigma=\sqrt{Var(X)} \\]

**Important distributions**

| Distribution | Characteristics                                 | Application            |
| ------------ | ----------------------------------------------- | ---------------------- |
| Bernoulli    | Single binary trial                             | Success/failure        |
| Binomial     | Number of successes in fixed independent trials | Reliability testing    |
| Geometric    | Trials until first success                      | Retry analysis         |
| Poisson      | Event counts over a fixed interval              | Arrival modeling       |
| Uniform      | Equal density or probability over its domain    | Random sampling        |
| Normal       | Symmetric bell-shaped distribution              | Measurement errors     |
| Exponential  | Continuous waiting-time model                   | Service times          |
| Gamma        | Generalized positive waiting-time model         | Reliability and queues |
| Beta         | Distribution over probabilities                 | Bayesian modeling      |
| Multinomial  | Counts across multiple categories               | Classification         |

**Concentration inequalities**

These provide bounds on how far random variables may deviate from their expected values.

Markov's inequality, for nonnegative X and \\(a>0\\):

\\[ P(X\geq a)\leq\frac{E[X]}a \\]

Chebyshev's inequality:

\\[ P(|X-E[X]|\geq a)\leq\frac{Var(X)}{a^2} \\]

Chernoff bounds provide stronger exponential tail bounds under suitable independence assumptions.

**Law of Large Numbers**

As the number of independent, identically distributed observations increases, their sample average converges to the expected value under the relevant conditions.

**Central Limit Theorem**

Under standard conditions, appropriately normalized sums or sample means tend toward a normal distribution as the sample size grows.

**Why it matters**

Probability supports:

- Machine learning.
- Artificial intelligence.
- Reliability engineering.
- Network performance.
- Fraud detection.
- Risk analysis.
- Randomized algorithms.
- Reinforcement learning.

### **2.3.2 Statistics**

**Definition:** Statistics provides methods for collecting, describing, analyzing, and drawing conclusions from data.

**Descriptive statistics**

Summarizes observed data.

Common measures:

| Measure             | Meaning                                      |
| ------------------- | -------------------------------------------- |
| Mean                | Arithmetic average                           |
| Median              | Middle ordered value                         |
| Mode                | Most frequent value                          |
| Range               | Maximum minus minimum                        |
| Variance            | Average squared deviation                    |
| Standard deviation  | Square root of variance                      |
| Quartiles           | Divide ordered data into four groups         |
| Percentiles         | Position-based summary                       |
| Interquartile range | Difference between third and first quartiles |

**Population and sample**

- Population: Entire group being studied.
- Sample: Subset observed from the population.
- Parameter: Numerical property of a population.
- Statistic: Numerical quantity calculated from a sample.

**Sampling methods**

- Simple random sampling.
- Stratified sampling.
- Cluster sampling.
- Systematic sampling.
- Convenience sampling.

Poor sampling can introduce bias and lead to incorrect conclusions.

**Inferential statistics**

Uses sample data to make conclusions about a larger population.

Important concepts:

- Estimation.
- Confidence intervals.
- Hypothesis testing.
- Regression.
- Analysis of variance.
- Statistical significance.
- Effect size.

**Point estimation**

A point estimate uses one value to estimate an unknown parameter.

Example:

\\[ \bar{x}=\frac1n\sum\_{i=1}^{n}x_i \\]

**Confidence intervals**

A confidence interval is produced by a procedure that, under its assumptions, covers the true population parameter at a specified long-run frequency.

A 95% confidence procedure does not mean that a particular computed interval has a 95% probability of containing a fixed parameter in the standard frequentist interpretation.

**Hypothesis testing**

A hypothesis test evaluates evidence against a null hypothesis.

- \\(H_0\\): Null hypothesis.
- \\(H_1\\): Alternative hypothesis.
- \\(\alpha\\): Significance level.
- p-value: Probability, assuming the null hypothesis and model assumptions, of obtaining a test statistic at least as extreme as the observed one.

A small p-value does not measure the probability that the null hypothesis is true.

**Type I and Type II errors**

| Error   | Meaning                                   |
| ------- | ----------------------------------------- |
| Type I  | Rejecting a true null hypothesis          |
| Type II | Failing to reject a false null hypothesis |

Statistical power:

\\[ Power=1-\beta \\]

where \\(\beta\\) is the probability of a Type II error.

**Regression**

Linear regression models relationships between variables.

\\[ y=\beta_0+\beta_1x+\epsilon \\]

Multiple linear regression:

\\[ y=\beta_0+\beta_1x_1+\cdots+\beta_kx_k+\epsilon \\]

Regression can support prediction and explanation, but the interpretation depends on model assumptions and study design.

**Correlation**

Correlation measures association between variables.

Pearson correlation:

\\[ r=\frac{Cov(X,Y)}{\sigma_X\sigma_Y} \\]

Correlation does not establish causation.

Possible explanations for correlation include:

- Direct causation.
- Reverse causation.
- Confounding variables.
- Coincidence.
- Shared underlying causes.

**Bayesian statistics**

Bayesian inference updates probability distributions using observed data.

\\[ Posterior\propto Likelihood\times Prior \\]

It provides a framework for incorporating prior information and updating uncertainty.

**Why it matters**

Statistics supports:

- Experimental evaluation.
- Machine learning.
- Software performance analysis.
- A/B testing.
- Reliability measurement.
- Scientific research.
- Monitoring and anomaly detection.

### **2.3.3 Linear Algebra**

**Definition:** Linear algebra studies vectors, matrices, linear transformations, and vector spaces.

It is one of the most important mathematical foundations of machine learning, graphics, scientific computing, and engineering.

**Scalars, vectors and matrices**

- Scalar: Single number.
- Vector: Ordered collection of values.
- Matrix: Rectangular arrangement of values.
- Tensor: Generalized multidimensional array.

Example:

\\[ v= \begin{bmatrix} 2\\\ 3 \end{bmatrix} \\]

\\[ A= \begin{bmatrix} 1&2\\\ 3&4 \end{bmatrix} \\]

**Vector operations**

Addition:

\\[ u+v \\]

Scalar multiplication:

\\[ cv \\]

Dot product:

\\[ u\cdot v=\sum_i u_iv_i \\]

The dot product measures alignment and is used in projections, similarity calculations, and machine learning.

**Vector norms**

A norm measures vector magnitude.

Euclidean norm:

\\[ \\|x\\|\_2=\sqrt{\sum_i x_i^2} \\]

Manhattan norm:

\\[ \\|x\\|\_1=\sum_i|x_i| \\]

Infinity norm:

\\[ \\|x\\|\_\infty=\max_i|x_i| \\]

**Matrices**

Important operations:

- Addition.
- Multiplication.
- Transposition.
- Inversion.
- Determinant calculation.
- Matrix decomposition.

Matrix multiplication:

\\[ C=AB \\]

where:

\\[ C\_{ij}=\sum_k A\_{ik}B\_{kj} \\]

Matrix multiplication is generally not commutative:

\\[ AB\neq BA \\]

**Systems of linear equations**

A linear system can be represented as:

\\[ Ax=b \\]

Possible outcomes:

- No solution.
- Exactly one solution.
- Infinitely many solutions.

Gaussian elimination transforms the system into an easier equivalent form.

**Linear independence**

Vectors are linearly independent if no vector can be expressed as a linear combination of the others.

**Span**

The span of a set of vectors contains all possible linear combinations of those vectors.

**Basis and dimension**

A basis is a linearly independent set that spans a vector space.

The number of vectors in a basis is the dimension of that space.

**Rank**

The rank of a matrix is the dimension of its column space. It equals the dimension of its row space.

**Determinant**

The determinant is a scalar associated with a square matrix.

It provides information about:

- Whether the matrix is invertible.
- Scaling of volume under a linear transformation.
- Linear independence of columns.

**Eigenvalues and eigenvectors**

For a square matrix A:

\\[ Av=\lambda v \\]

where:

- v is an eigenvector.
- \\(\lambda\\) is its corresponding eigenvalue.

An eigenvector retains its direction under the transformation, although its magnitude and orientation may change according to the eigenvalue.

**Singular Value Decomposition**

\\[ A=U\Sigma V^T \\]

SVD decomposes a matrix into orthogonal transformations and scaling.

It works for rectangular matrices as well as square matrices.

**Principal Component Analysis**

PCA identifies directions of greatest variance in data.

It is commonly implemented through eigenvalue decomposition or SVD of an appropriately centered or transformed data matrix.

Applications:

- Dimensionality reduction.
- Visualization.
- Noise reduction.
- Feature extraction.

**Applications**

- Machine learning.
- Computer graphics.
- Robotics.
- Computer vision.
- Scientific simulation.
- Signal processing.
- Quantum computing.

### **2.3.4 Calculus**

Calculus studies continuous change and accumulation.

It has two main branches:

- Differential calculus.
- Integral calculus.

**Limits**

A limit describes the value a function approaches as its input approaches a particular point.

\\[ \lim\_{x\rightarrow a}f(x)=L \\]

Limits provide the formal foundation of derivatives and integrals.

**Continuity**

A function is continuous at a point when its limit exists and equals its value at that point.

Informally, its graph has no break at that point.

**Derivatives**

A derivative measures instantaneous rate of change.

\\[ f'(x)=\lim\_{h\rightarrow0}\frac{f(x+h)-f(x)}h \\]

Interpretations:

- Slope of a tangent.
- Instantaneous velocity.
- Rate of change.
- Sensitivity to an input.

**Differentiation rules**

| Rule     | Expression                     |
| -------- | ------------------------------ |
| Constant | \\(\frac d{dx}c=0\\)           |
| Power    | \\(\frac d{dx}x^n=nx^{n-1}\\)  |
| Sum      | \\((f+g)'=f'+g'\\)             |
| Product  | \\((fg)'=f'g+fg'\\)            |
| Quotient | \\((f/g)'=(f'g-fg')/g^2\\)     |
| Chain    | \\((f(g(x)))'=f'(g(x))g'(x)\\) |

**Partial derivatives**

For multivariable functions, partial derivatives measure change with respect to one variable while holding the others fixed.

\\[ \frac{\partial f}{\partial x} \\]

**Gradient**

The gradient is a vector of partial derivatives:

\\[ \nabla f= \begin{bmatrix} \frac{\partial f}{\partial x_1}\\\ \frac{\partial f}{\partial x_2}\\\ \vdots\\\ \frac{\partial f}{\partial x_n} \end{bmatrix} \\]

It points in the direction of steepest local increase for a differentiable scalar-valued function under the standard Euclidean geometry.

**Jacobian**

The Jacobian contains first-order partial derivatives of a vector-valued function.

It describes local changes in multivariable transformations.

**Hessian**

The Hessian contains second-order partial derivatives.

It provides information about local curvature.

**Integrals**

Integration measures accumulation.

Indefinite integral:

\\[ \int f(x)\\,dx \\]

Definite integral:

\\[ \int_a^b f(x)\\,dx \\]

The definite integral can represent signed area, accumulated quantity, or total change.

**Fundamental theorem of calculus**

Differentiation and integration are closely connected.

Under appropriate conditions:

\\[ \frac d{dx}\int_a^x f(t)\\,dt=f(x) \\]

**Multivariable calculus**

Important topics:

- Partial derivatives.
- Multiple integrals.
- Gradient fields.
- Jacobians.
- Hessians.
- Vector calculus.
- Line integrals.
- Surface integrals.

**Applications**

- Machine learning optimization.
- Physics simulations.
- Robotics.
- Computer graphics.
- Signal processing.
- Control systems.

### **2.3.5 Optimization**

**Definition:** Optimization seeks the best solution according to an objective function and a set of constraints.

A general optimization problem:

\\[ \min_x f(x) \\]

subject to:

\\[ g_i(x)\leq0 \\]

\\[ h_j(x)=0 \\]

**Important concepts**

- Objective function: What we want to minimize or maximize.
- Decision variables: Values we can control.
- Constraints: Restrictions on valid solutions.
- Feasible region: All solutions satisfying the constraints.
- Optimal solution: Best feasible solution.
- Local optimum: Best solution in a neighborhood.
- Global optimum: Best solution over the entire feasible region.

**Convexity**

A function f is convex if:

\\[ f(tx+(1-t)y)\leq tf(x)+(1-t)f(y) \\]

for \\(0\leq t\leq1\\).

For convex optimization problems, every local minimum is also a global minimum, provided the problem is formulated over a convex feasible domain.

Non-convex problems may have multiple local minima and more complicated landscapes.

**First-order methods**

Gradient descent:

\\[ x\_{t+1}=x_t-\eta\nabla f(x_t) \\]

where \\(\eta\\) is the learning rate.

Stochastic gradient descent uses gradients estimated from samples or mini-batches.

**Momentum**

Momentum accumulates a running direction based on previous gradients, helping accelerate optimization in consistent directions and reduce oscillations.

**Adam**

Adam combines adaptive per-parameter learning rates with momentum-like estimates of gradients and squared gradients.

**Second-order methods**

Newton's method uses gradient and curvature information:

\\[ x\_{t+1}=x_t-H^{-1}\nabla f(x_t) \\]

where H is the Hessian.

It can converge rapidly near an appropriate solution but may be computationally expensive.

**Constrained optimization**

Lagrange multipliers incorporate equality constraints into an objective.

For:

\\[ \min f(x) \\]

subject to:

\\[ g(x)=0 \\]

the Lagrangian is:

\\[ \mathcal L(x,\lambda)=f(x)+\lambda g(x) \\]

**Karush–Kuhn–Tucker conditions**

KKT conditions generalize Lagrange multiplier methods to constrained optimization with inequalities.

They include:

- Stationarity.
- Primal feasibility.
- Dual feasibility.
- Complementary slackness.

Under suitable regularity assumptions, KKT conditions are necessary for optimality. In convex problems with suitable conditions, they can also characterize global optimality.

**Linear programming**

\\[ \min c^Tx \\]

subject to:

\\[ Ax\leq b,\quad x\geq0 \\]

Linear programming optimizes a linear objective over a feasible region described by linear constraints.

**Quadratic programming**

A common form is:

\\[ \min_x\frac12x^TQx+c^Tx \\]

subject to linear constraints.

**Duality**

Optimization problems often have associated dual problems.

Duality provides:

- Lower or upper bounds on optimal values.
- Optimality certificates.
- Alternative problem formulations.
- Insights into resource prices and constraints.

**Applications**

- Machine learning.
- Scheduling.
- Portfolio optimization.
- Resource allocation.
- Routing.
- Engineering design.
- Neural network training.

### **2.3.6 Information Theory**

**Definition:** Information theory mathematically studies information, uncertainty, compression, and communication over channels.

Developed primarily through Claude Shannon's work, it provides a foundation for digital communication and data compression.

**Entropy**

Entropy measures the uncertainty of a random variable.

For discrete X:

\\[ H(X)=-\sum_xp(x)\log_2p(x) \\]

Entropy is measured in bits when the logarithm is base 2.

A predictable variable has low entropy; a highly uncertain variable has higher entropy.

**Joint entropy**

\\[ H(X,Y) \\]

measures the uncertainty associated with two random variables considered together.

**Conditional entropy**

\\[ H(X\mid Y) \\]

measures the remaining uncertainty in X after observing Y.

**Mutual information**

\\[ I(X;Y)=H(X)-H(X\mid Y) \\]

It measures how much information one variable provides about another.

**KL divergence**

\\[ D\_{KL}(P\\|Q)=\sum_xp(x)\log\frac{p(x)}{q(x)} \\]

KL divergence measures how one probability distribution differs from another.

It is not symmetric and is not a metric in the mathematical sense.

**Cross-entropy**

\\[ H(P,Q)=-\sum_xp(x)\log q(x) \\]

It measures the expected encoding cost when a distribution Q is used to represent data generated by P.

Cross-entropy is widely used as a loss function in machine learning.

**Source coding**

Source coding compresses information by representing it efficiently.

Important concepts:

- Lossless compression.
- Lossy compression.
- Prefix codes.
- Huffman coding.
- Arithmetic coding.
- Entropy coding.

**Channel coding**

Channel coding introduces structured redundancy to detect or correct errors during transmission.

Important concepts:

- Hamming codes.
- Reed–Solomon codes.
- Convolutional codes.
- LDPC codes.
- Turbo codes.

**Channel capacity**

Channel capacity is the maximum information rate that can be communicated reliably under a specified channel model.

For a discrete memoryless channel:

\\[ C=\max\_{P(X)}I(X;Y) \\]

**Kolmogorov complexity**

Kolmogorov complexity is the length of the shortest program that produces a given string on a fixed universal computing model.

It is theoretically important but generally incomputable.

**Applications**

- Data compression.
- Network communication.
- Error correction.
- Machine learning.
- Cryptography.
- Storage systems.
- Data transmission.

### **2.3.7 Queueing Theory**

**Definition:** Queueing theory studies systems in which entities arrive, wait for service, receive service, and depart.

Examples:

- Network packets waiting for transmission.
- Transactions waiting for payment processing.
- Requests waiting for database connections.
- Jobs waiting for CPU execution.
- Customers waiting for service.

**Basic queueing model**

```
Arrivals
   |
   v
+--------+
| Queue  |
+--------+
   |
   v
+--------+
| Server |
+--------+
   |
   v
Departures
```

**Important parameters**

- \\(\lambda\\): Arrival rate.
- \\(\mu\\): Service rate per server.
- L: Average number of entities in the system.
- Lq: Average number waiting in the queue.
- W: Average time in the system.
- Wq: Average waiting time in the queue.
- \\(\rho\\): Server utilization.

**Little's Law**

\\[ L=\lambda W \\]

It relates average population, arrival rate, and average time in a stable system.

For the waiting queue:

\\[ L_q=\lambda W_q \\]

**Kendall notation**

A common queue notation is:

\\[ A/S/c \\]

where:

- A: Arrival-time distribution.
- S: Service-time distribution.
- c: Number of servers.

M/M/1 means:

- Poisson arrivals.
- Exponential service times.
- One server.

**M/M/1 model**

For a stable M/M/1 queue:

\\[ \rho=\frac{\lambda}{\mu}<1 \\]

Average number in the system:

\\[ L=\frac{\rho}{1-\rho} \\]

Average time in the system:

\\[ W=\frac1{\mu-\lambda} \\]

Average number waiting:

\\[ L_q=\frac{\rho^2}{1-\rho} \\]

Average waiting time:

\\[ W_q=\frac{\rho}{\mu-\lambda} \\]

**Important caution**

As utilization approaches 1, waiting time can grow rapidly. A system operating near maximum capacity may become unstable or experience severe latency.

**M/M/c**

Multiple-server queueing models are used when several parallel servers process incoming requests.

**Applications**

- Network capacity planning.
- Cloud infrastructure.
- API performance.
- Database connection pools.
- Payment processing.
- Call centers.
- Distributed systems.

### **2.3.8 Control Theory**

**Definition:** Control theory studies how to influence and regulate the behavior of dynamic systems.

A control system uses inputs to influence outputs.

**Open-loop control**

The controller acts without using feedback from the output.

```
Reference
   |
   v
Controller
   |
   v
Plant
   |
   v
Output
```

**Closed-loop control**

The output is measured and fed back to the controller.

```
                +----------------------+
                |                      |
                v                      |
Reference --> Controller --> Plant --> Output
    ^                               |
    |                               |
    +---------- Feedback -----------+
```

Feedback allows a system to correct deviations between desired and actual behavior.

**PID controller**

PID combines three control components:

\\[ u(t)=K_pe(t)+K_i\int e(t)dt+K_d\frac{de(t)}{dt} \\]

- Proportional: Responds to current error.
- Integral: Responds to accumulated error.
- Derivative: Responds to the rate of error change.

**State-space representation**

A continuous-time linear system can be represented as:

\\[ \dot{x}=Ax+Bu \\]

\\[ y=Cx+Du \\]

where:

- x: State vector.
- u: Input.
- y: Output.
- A, B, C, D: System matrices.

**Stability**

A system is stable when its response behaves appropriately under specified conditions.

Important stability concepts include:

- Bounded-input bounded-output stability.
- Lyapunov stability.
- Asymptotic stability.
- Exponential stability.

**Discrete-time systems**

A discrete-time state-space system can be represented as:

\\[ x\_{k+1}=Ax_k+Bu_k \\]

This is useful in digital controllers and sampled systems.

**Applications**

- Robotics.
- Embedded systems.
- Autonomous vehicles.
- Industrial automation.
- Aerospace.
- Power systems.
- Motor control.

### **2.3.9 Stochastic Processes**

**Definition:** A stochastic process is a collection of random variables indexed by time or another parameter.

It models systems whose behavior evolves under uncertainty.

**Random process**

A stochastic process can be represented as:

\\[ \\{X_t:t\in T\\} \\]

where T is an index set, commonly representing time.

**Markov property**

A process has the Markov property if its future state depends on the present state rather than the entire past, conditional on the present.

\\[ P(X\_{t+1}\mid X_t,\ldots,X_0) = P(X\_{t+1}\mid X_t) \\]

**Markov chains**

A Markov chain consists of states and transition probabilities.

Example:

```
       0.8
   +--------+
   |        v
+------+  +------+
| Idle |  | Busy |
+------+  +------+
   ^        |
   |        |
   +--------+
      0.2
```

The transition matrix P describes the probabilities of moving between states.

A stationary distribution \\(\pi\\), when it exists, satisfies:

\\[ \pi P=\pi \\]

**Martingales**

A martingale is a stochastic process whose expected next value, conditioned on the available past information, equals its current value:

\\[ E[X\_{n+1}\mid\mathcal F_n]=X_n \\]

It is a mathematical model of a fair process under the specified probability framework.

**Poisson processes**

A Poisson process models random event arrivals with a constant average rate and independent increments.

Applications include:

- Network arrivals.
- Service requests.
- Failure events.
- Event-driven simulations.

**Brownian motion**

Brownian motion is a continuous-time stochastic process with independent Gaussian increments and continuous sample paths.

It is important in stochastic calculus, physics, and mathematical finance.

**Applications**

- Reinforcement learning.
- Financial modeling.
- Queueing systems.
- Reliability engineering.
- Network traffic.
- Simulation.
- Robotics.

### **2.3.10 Measure Theory**

**Definition:** Measure theory provides a rigorous framework for assigning sizes, lengths, areas, volumes, and probabilities to mathematical sets.

It is an advanced foundation for modern probability and analysis.

**Measurable spaces**

A measurable space consists of:

\\[ (\Omega,\mathcal F) \\]

where:

- \\(\Omega\\) is a set.
- \\(\mathcal F\\) is a sigma-algebra over that set.

**Sigma-algebra**

A sigma-algebra is a collection of subsets closed under:

1. Complement.
2. Countable unions.
3. Containing the entire underlying set.

It also contains the empty set and is closed under countable intersections.

**Measure**

A measure assigns a nonnegative size to measurable sets.

A measure \\(\mu\\) satisfies:

\\[ \mu(\varnothing)=0 \\]

and countable additivity over pairwise disjoint measurable sets.

**Lebesgue measure**

Lebesgue measure generalizes ordinary notions of length, area, and volume to broader classes of sets.

**Lebesgue integration**

Lebesgue integration provides a framework for integrating functions based on measurable sets and their values.

It generalizes Riemann integration and supports more powerful convergence theorems.

**Why it matters**

Measure theory supports:

- Rigorous probability theory.
- Modern statistics.
- Stochastic processes.
- Functional analysis.
- Advanced machine learning theory.
- Mathematical physics.

### **2.3.11 Category Theory**

**Definition:** Category theory studies abstract structures and relationships between them.

Rather than focusing primarily on the internal elements of structures, it emphasizes objects and structure-preserving mappings.

**Category**

A category consists of:

- Objects.
- Morphisms between objects.
- Identity morphisms.
- Associative composition of morphisms.

**Morphisms**

A morphism is an abstract structure-preserving mapping from one object to another.

**Functors**

A functor maps objects and morphisms from one category to another while preserving identity and composition.

**Natural transformations**

A natural transformation is a mapping between functors that behaves consistently with the morphisms in the categories.

**Other important concepts**

- Products and coproducts.
- Initial and terminal objects.
- Limits and colimits.
- Adjunctions.
- Monads.
- Cartesian closed categories.

**Connection to programming**

Category-theoretic ideas appear in:

- Functional programming.
- Type theory.
- Compositional semantics.
- Abstract interfaces.
- Monadic computation.
- Generic programming.

**Why it matters**

Category theory offers a language for describing relationships between mathematical structures and compositional systems.

It is an advanced subject and is not a prerequisite for ordinary programming or introductory CSE.

### **2.3.12 Convex Analysis**

**Definition:** Convex analysis studies convex sets, convex functions, and their optimization properties.

**Convex sets**

A set C is convex if, for every pair of points x and y in C:

\\[ tx+(1-t)y\in C \\]

for every \\(0\leq t\leq1\\).

In other words, the line segment connecting any two points in the set lies entirely inside the set.

**Convex functions**

A function is convex if:

\\[ f(tx+(1-t)y)\leq tf(x)+(1-t)f(y) \\]

**Subgradients**

For a convex function, a subgradient generalizes the concept of a derivative to points where the function may not be differentiable.

A vector g is a subgradient at x if:

\\[ f(y)\geq f(x)+g^T(y-x) \\]

for all y in the function's domain.

**Convex conjugate**

The convex conjugate of f is:

\\[ f^\*(y)=\sup_x(y^Tx-f(x)) \\]

It is important in convex duality and optimization.

**Lagrangian duality**

The Lagrangian combines an objective with constraints and provides a way to derive a dual optimization problem.

**Applications**

- Support vector machines.
- Regularized regression.
- Convex neural network subproblems.
- Resource allocation.
- Signal reconstruction.
- Mathematical optimization.

### **2.3.13 Numerical Analysis and Numerical Linear Algebra**

**Definition:** Numerical analysis studies algorithms for obtaining approximate numerical solutions to mathematical problems.

Computers use finite precision, so numerical algorithms must account for rounding, approximation, and accumulated error.

**Floating-point arithmetic**

Real numbers are represented approximately using finite bits.

The IEEE 754 standard defines widely used floating-point formats and arithmetic behavior.

Important concepts:

- Precision.
- Range.
- Rounding.
- Overflow.
- Underflow.
- NaN.
- Positive and negative infinity.
- Machine epsilon.

**Numerical errors**

| Error        | Meaning                                                    |
| ------------ | ---------------------------------------------------------- |
| Round-off    | Error from finite-precision representation                 |
| Truncation   | Error from approximating an infinite or continuous process |
| Cancellation | Loss of significant digits when subtracting similar values |
| Propagation  | Error carried through subsequent calculations              |

**Conditioning**

Conditioning measures how sensitive a mathematical problem is to small changes in its input.

For a nonsingular matrix A, a common condition number is:

\\[ \kappa(A)=\\|A\\|\\|A^{-1}\\| \\]

A large condition number indicates that the problem may be sensitive to perturbations.

**Numerical stability**

Stability concerns whether an algorithm controls the growth of numerical errors.

A well-conditioned problem can still be solved poorly by an unstable algorithm.

Conversely, a stable algorithm cannot eliminate the inherent sensitivity of an ill-conditioned problem.

**Matrix decompositions**

| Decomposition            | Purpose                                              |
| ------------------------ | ---------------------------------------------------- |
| LU                       | Factorization for solving linear systems             |
| QR                       | Orthogonal-triangular factorization                  |
| Cholesky                 | Factorization of suitable positive-definite matrices |
| SVD                      | General matrix decomposition                         |
| Eigenvalue decomposition | Analyzes square matrix transformations               |

**Numerical methods**

- Gaussian elimination.
- Iterative solvers.
- Jacobi method.
- Gauss–Seidel method.
- Conjugate gradient.
- Newton's method.
- Numerical integration.
- Interpolation.
- Approximation.

**Why it matters**

Numerical analysis is essential to:

- Scientific computing.
- Machine learning.
- Graphics.
- Simulation.
- Embedded systems.
- Signal processing.
- Engineering calculations.

### **2.3.14 Combinatorial Optimization**

**Definition:** Combinatorial optimization seeks the best solution among a finite or discrete collection of possible configurations.

Examples include finding the shortest route, assigning workers to jobs, selecting projects, and scheduling tasks.

**Important problem classes**

| Problem               | Objective                                       |
| --------------------- | ----------------------------------------------- |
| Shortest path         | Minimize path cost                              |
| Minimum spanning tree | Minimize total connection cost                  |
| Knapsack              | Maximize value under capacity constraints       |
| Set cover             | Cover elements using a small collection of sets |
| Traveling salesperson | Find a minimum-cost tour                        |
| Assignment            | Match workers to tasks                          |
| Scheduling            | Allocate tasks over time                        |
| Matching              | Select compatible pairings                      |
| Max flow              | Maximize network flow                           |

**Matroid theory**

A matroid is an abstract structure that generalizes the concept of independence.

Matroids explain why certain greedy algorithms produce optimal solutions.

**Polyhedral combinatorics**

Studies the geometric properties of polytopes associated with discrete optimization problems.

It connects:

- Linear programming.
- Integer programming.
- Graph theory.
- Combinatorial structures.

**Integer programming**

An optimization problem in which some or all decision variables must take integer values.

**Mixed-integer programming**

Combines continuous and integer decision variables.

**Approximation algorithms**

Produce solutions close to optimal when finding an exact optimum is computationally expensive.

**Why it matters**

Combinatorial optimization is used in:

- Logistics.
- Scheduling.
- Network design.
- Resource allocation.
- Financial systems.
- Supply chains.
- Infrastructure planning.

### **2.3.15 Advanced and Emerging Mathematical Methods**

The following subjects extend the mathematical foundation of modern computing.

| Area                                | Core idea                                                | CSE applications                        |
| ----------------------------------- | -------------------------------------------------------- | --------------------------------------- |
| Randomized numerical linear algebra | Approximate large matrix operations using randomization  | Large-scale ML and scientific computing |
| Matrix sketching                    | Reduce data dimensions while preserving useful structure | Big data and streaming                  |
| Tensor methods                      | Generalize matrix operations to higher dimensions        | Deep learning and scientific computing  |
| Differential privacy mathematics    | Quantify privacy guarantees under statistical analysis   | Privacy-preserving data systems         |
| Information geometry                | Study probability distributions using geometric methods  | Statistical ML                          |
| Optimal transport                   | Measure and optimize the movement of distributions       | Generative models and domain adaptation |
| Spectral graph theory               | Study graphs through eigenvalues and matrices            | Clustering and network analysis         |
| Topological data analysis           | Study shape and connectivity in data                     | Complex data analysis                   |
| Game theory                         | Model strategic interactions                             | Distributed systems and economics       |
| Bayesian computation                | Approximate posterior distributions                      | Probabilistic machine learning          |
| Stochastic optimization             | Optimize objectives under uncertainty                    | Finance and reinforcement learning      |
| High-dimensional probability        | Study random phenomena in high-dimensional spaces        | Modern ML                               |

**State of the art (SOTA)** is not one mathematical discipline. It refers to the most advanced methods currently available in a particular research area. Its contents change as research progresses.

## **2.4 How the Mathematical Areas Connect**

Mathematics is not a collection of isolated subjects. Many areas build upon and reinforce one another.

```
                       MATHEMATICS
                            |
          +-----------------+-----------------+
          |                 |                 |
        LOGIC            DISCRETE          CONTINUOUS
          |                 |                 |
       Proofs             Sets             Calculus
       Predicates         Relations        Linear Algebra
       Inference          Functions        Probability
          |                 |                 |
          +-----------------+-----------------+
                            |
                     APPLIED MATHEMATICS
                            |
             +--------------+--------------+
             |              |              |
         Algorithms     Modeling       Optimization
             |              |              |
             +--------------+--------------+
                            |
                    COMPUTER SCIENCE
                            |
       +----------+---------+---------+----------+
       |          |         |         |          |
     Theory    Systems    Data      Security   AI/ML
```

Examples of cross-connections:

1. **Logic + Boolean algebra:** Digital circuit design and formal verification.
2. **Sets + relations + graphs:** Database theory and data modeling.
3. **Combinatorics + recurrences:** Algorithm complexity analysis.
4. **Number theory + modular arithmetic:** Cryptographic algorithms.
5. **Linear algebra + calculus:** Machine learning and numerical optimization.
6. **Probability + statistics:** Statistical learning and experimental analysis.
7. **Graph theory + optimization:** Network routing and scheduling.
8. **Information theory + probability:** Data compression and communication.
9. **Queueing theory + stochastic processes:** Performance analysis of distributed systems.
10. **Control theory + calculus:** Robotics and embedded control.
11. **Measure theory + probability:** Rigorous foundations of stochastic modeling.
12. **Convex analysis + linear algebra:** Mathematical optimization and machine learning.

## **2.5 Mathematical Foundations Across CSE**

| CSE domain               | Important mathematical foundations                              |
| ------------------------ | --------------------------------------------------------------- |
| Programming fundamentals | Logic, sets, functions, discrete mathematics                    |
| Data structures          | Sets, relations, trees, graphs, combinatorics                   |
| Algorithms               | Discrete mathematics, recurrences, probability, optimization    |
| Theory of computation    | Logic, formal languages, proof techniques, computability        |
| Computer architecture    | Boolean algebra, number systems, discrete mathematics           |
| Operating systems        | Discrete structures, probability, queueing theory               |
| Networking               | Graph theory, probability, information theory, optimization     |
| Distributed systems      | Graph theory, probability, logic, combinatorics                 |
| Databases                | Set theory, relations, logic, algebra                           |
| Cryptography             | Number theory, algebra, probability, information theory         |
| Artificial intelligence  | Linear algebra, calculus, probability, statistics, optimization |
| Data science             | Statistics, probability, linear algebra, optimization           |
| Computer graphics        | Linear algebra, geometry, calculus                              |
| Signal processing        | Complex numbers, linear algebra, calculus, Fourier analysis     |
| Robotics                 | Linear algebra, calculus, probability, control theory           |
| Embedded systems         | Boolean algebra, numerical methods, control theory              |
| Fintech and payments     | Number theory, probability, statistics, optimization            |
| Quantum computing        | Linear algebra, probability, complex vector spaces              |

## **2.6 Recommended Learning Order**

The mathematical topics are best studied in dependency-aware stages rather than as completely independent subjects.

| Stage                       | Topics                                                                    | Main objective                                   |
| --------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------ |
| 1. Logical foundations      | Propositional logic, predicate logic, proof techniques                    | Learn rigorous reasoning                         |
| 2. Discrete foundations     | Sets, relations, functions, counting                                      | Understand discrete structures                   |
| 3. Computational structures | Recurrences, modular arithmetic, number theory, graphs, trees             | Support algorithms and computation               |
| 4. Continuous foundations   | Calculus and linear algebra                                               | Understand continuous models and transformations |
| 5. Uncertainty              | Probability and statistics                                                | Model random systems and data                    |
| 6. Optimization             | Calculus-based optimization, convex analysis, combinatorial optimization  | Find efficient solutions                         |
| 7. Applied systems          | Information theory, queueing theory, control theory, stochastic processes | Model real computational systems                 |
| 8. Advanced mathematics     | Measure theory, category theory, numerical analysis, advanced probability | Prepare for specialized research                 |

### **Prerequisite relationships**

```
Logic and Proof
      |
      +------> Theory of Computation
      |
      +------> Formal Verification

Sets, Relations and Functions
      |
      +------> Discrete Mathematics
      |             |
      |             +------> Data Structures
      |             |
      |             +------> Algorithms
      |
      +------> Database Theory

Number Theory
      |
      +------> Cryptography

Linear Algebra + Calculus
      |
      +------> Optimization
      |             |
      |             +------> Machine Learning
      |
      +------> Graphics and Signal Processing

Probability + Statistics
      |
      +------> Data Science
      |
      +------> AI and Machine Learning
      |
      +------> Stochastic Systems

Graph Theory + Optimization
      |
      +------> Networking
      |
      +------> Distributed Systems
      |
      +------> Scheduling and Operations Research
```

## **2.7 Practical Mathematical Competencies**

The goal is not simply to memorize formulas. It is to develop the ability to recognize mathematical structures and use the appropriate methods.

By the end of this topic, aim to be able to:

- Translate ordinary statements into propositional logic.
- Understand predicates, quantifiers, and their negations.
- Construct direct and indirect mathematical proofs.
- Use induction to prove properties of recursive structures.
- Work with sets, relations, and functions.
- Solve basic counting and combinatorial problems.
- Analyze simple recurrence relations.
- Perform modular arithmetic and calculate GCDs.
- Understand the number-theoretic foundations of cryptography.
- Represent problems using graphs and trees.
- Perform BFS and DFS by hand.
- Simplify Boolean expressions.
- Calculate basic probabilities and conditional probabilities.
- Interpret statistical estimates and hypothesis tests.
- Perform vector and matrix operations.
- Understand derivatives, integrals, and gradients.
- Explain basic optimization algorithms.
- Calculate simple entropy and information quantities.
- Apply Little's Law to basic queueing problems.
- Understand feedback and basic control-system models.
- Explain the role of stochastic processes.
- Recognize where numerical precision affects computation.

## **2.8 Mathematical Tools and Practice Environment**

The following open-source tools can help translate mathematical concepts into computational experiments.

| Tool       | Main use                                     |
| ---------- | -------------------------------------------- |
| Python     | General mathematical computation             |
| SymPy      | Symbolic algebra and calculus                |
| NumPy      | Arrays and linear algebra                    |
| SciPy      | Numerical methods and optimization           |
| Jupyter    | Interactive mathematical experiments         |
| SageMath   | Advanced computational mathematics           |
| GNU Octave | Matrix-oriented numerical computing          |
| R          | Statistics and data analysis                 |
| Graphviz   | Graph and network visualization              |
| GeoGebra   | Geometry, algebra and calculus visualization |

A useful practice workflow:

```
Mathematical Concept
        |
        v
Understand Definition
        |
        v
Solve Manually
        |
        v
Implement Computationally
        |
        v
Visualize or Experiment
        |
        v
Check Results
        |
        v
Explain the Reasoning
```

Use computational tools to verify and explore mathematical ideas, but do not let software replace understanding the underlying reasoning.

## **2.9 Common Mathematical Misconceptions**

| Misconception                                                | Correct understanding                                                                                        |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| Implication means causation                                  | Logical implication describes truth relationships, not necessarily causal relationships                      |
| Correlation proves causation                                 | Correlation alone cannot establish causality                                                                 |
| Every local minimum is global                                | This is guaranteed for convex optimization under the appropriate conditions, not general non-convex problems |
| A p-value is the probability that a hypothesis is true       | It is a probability of observing sufficiently extreme data under the null hypothesis and assumptions         |
| All matrices can be inverted                                 | Only square, nonsingular matrices have inverses                                                              |
| Every graph has a Hamiltonian path                           | Many graphs do not                                                                                           |
| A larger sample automatically eliminates bias                | Large biased samples can still produce biased conclusions                                                    |
| Floating-point arithmetic is exact                           | Floating-point numbers are finite-precision approximations                                                   |
| Random means uniformly distributed                           | Random variables can follow many different distributions                                                     |
| A mathematically optimal solution is always practically best | Real systems also have operational, ethical, resource, and implementation constraints                        |

## **2.10 Quick Recall**

| Area                       | Essential idea                                         |
| -------------------------- | ------------------------------------------------------ |
| Logic                      | Reasoning with truth values and propositions           |
| Predicate logic            | Reasoning about objects and properties                 |
| Proof                      | Establishing mathematical correctness                  |
| Sets                       | Collections of distinct elements                       |
| Relations                  | Connections between elements                           |
| Functions                  | Mappings from inputs to outputs                        |
| Combinatorics              | Counting possible configurations                       |
| Recurrences                | Defining values through previous values                |
| Modular arithmetic         | Arithmetic under a modulus                             |
| Number theory              | Properties of integers and primes                      |
| Graph theory               | Vertices, edges and relationships                      |
| Trees                      | Connected acyclic structures                           |
| Boolean algebra            | Algebra over true/false values                         |
| Probability                | Mathematical uncertainty                               |
| Statistics                 | Learning from data                                     |
| Linear algebra             | Vectors, matrices and transformations                  |
| Calculus                   | Continuous change and accumulation                     |
| Optimization               | Finding the best feasible solution                     |
| Information theory         | Measuring and communicating information                |
| Queueing theory            | Modeling waiting and service systems                   |
| Control theory             | Regulating dynamic systems through inputs and feedback |
| Stochastic processes       | Modeling random evolution over time                    |
| Measure theory             | Rigorous mathematical measurement                      |
| Category theory            | Abstract structures and mappings                       |
| Convex analysis            | Convex sets, functions and optimization                |
| Numerical analysis         | Reliable approximate computation                       |
| Combinatorial optimization | Optimizing discrete configurations                     |

**Core principle:** Mathematics is not merely a supporting subject for computer science. It is the language through which computational problems are defined, algorithms are analyzed, systems are modeled, and correctness is established.