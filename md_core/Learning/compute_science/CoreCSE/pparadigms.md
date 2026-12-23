# 7 · PROGRAMMING PARADIGMS

Programming paradigms are fundamental approaches to organizing and expressing computation. They determine how programs represent state, structure logic, compose operations, manage effects, and coordinate execution.

A programming language may support multiple paradigms. Modern languages commonly combine imperative, procedural, object-oriented, functional, generic, concurrent, and declarative features.

**Central distinction:**

- **Imperative:** Describe how to perform a computation through instructions and state changes.
- **Declarative:** Describe what result is required through constraints, expressions, or rules.
- **Procedural:** Organize imperative instructions into reusable procedures.
- **Object-oriented:** Organize computation around objects and their interactions.
- **Functional:** Compose computations using functions, immutability, and controlled effects.
- **Concurrent:** Structure multiple computations that can make progress independently.
- **Reactive:** Propagate and respond to changes and event streams.
- **Dataflow:** Represent computation through dependencies and data movement.

---

## 7.1 Imperative Programming

**Definition:** Imperative programming describes computation as a sequence of statements that change program state. The programmer specifies *how* to compute, step by step.

### Core characteristics

- Variables represent mutable state.
- Statements execute according to control flow.
- Assignment changes program state.
- Control flow uses conditionals, loops, and jumps.
- Operations may produce side effects.
- Execution order is generally significant.

### Example (C)

```c
int sum = 0;

for (int i = 1; i <= n; i++) {
    sum += i;
}
```

The program explicitly describes:

1. Initialize the accumulator.
2. Initialize the loop counter.
3. Check the loop condition.
4. Update the accumulator.
5. Increment the counter.
6. Repeat until the condition is false.

### State-transition model

```text
Initial State
     |
     v
Execute Instruction
     |
     v
Modify State
     |
     v
Evaluate Next Instruction
     |
     v
Final State
```

### Important concepts

| Concept | Meaning |
| --- | --- |
| State | Current values of program variables and relevant runtime data |
| Assignment | Changes a variable's binding or stored value |
| Mutation | Changes existing mutable data |
| Side effect | Observable behavior beyond producing a return value |
| Control flow | Determines the next operation |
| Sequence point | Language-specific concept governing evaluation and side effects |

### Variants

- **Structured imperative:** Uses blocks, loops, conditionals, and functions.
- **Unstructured imperative:** Uses unrestricted jumps and labels.
- **Low-level imperative:** Directly manipulates registers, memory, and machine operations.
- **State-oriented programming:** Makes state transitions central to the application model.

### Strengths

- Close to the machine execution model.
- Natural for algorithms involving state transitions.
- Provides explicit control over execution.
- Suitable for systems programming and performance-sensitive operations.

### Weaknesses

- Mutable state can become difficult to manage.
- Side effects make reasoning and testing harder.
- Execution order can create hidden dependencies.
- Shared mutable state complicates concurrency.

**Languages:** C, Assembly, Pascal, Fortran, Go, Rust, Python.

**Recall:** *Step-by-step state changes.*

---

## 7.2 Procedural Programming

**Definition:** Procedural programming is an imperative paradigm that organizes programs around procedures or functions encapsulating reusable operations.

It introduces abstraction over individual instructions by grouping related operations into named units.

### Core characteristics

- Procedures and functions are primary organizational units.
- Logic is divided into smaller reusable operations.
- Parameters communicate inputs.
- Return values communicate outputs.
- Local variables reduce dependence on global state.
- Programs are often designed using top-down decomposition.

### Example (C)

```c
int factorial(int n) {
    if (n <= 1)
        return 1;

    return n * factorial(n - 1);
}
```

### Program decomposition

```text
Main Program
     |
     +---- Initialize
     |
     +---- Read Input
     |
     +---- Validate Input
     |
     +---- Process Data
     |        |
     |        +---- Function A
     |        +---- Function B
     |        +---- Function C
     |
     +---- Display Result
```

### Important concepts

| Concept | Meaning |
| --- | --- |
| Procedure | Named sequence of operations |
| Function | Callable unit that produces a result |
| Parameter | Variable declared in a function signature |
| Argument | Actual value supplied during invocation |
| Local variable | Variable restricted to a local scope |
| Global variable | Variable accessible across broader program scope |
| Call stack | Runtime structure supporting function calls |
| Recursion | Function invoking itself directly or indirectly |

### Design principles

- **High cohesion:** A procedure should perform a focused responsibility.
- **Low coupling:** Procedures should minimize unnecessary dependencies.
- **Information hiding:** Internal implementation should not be exposed unnecessarily.
- **Single responsibility:** A function should have a clear purpose.
- **Avoid global state:** Prefer explicit parameters and return values.

### Strengths

- Straightforward decomposition.
- Reusable and testable functions.
- Easier debugging than monolithic code.
- Effective for algorithms and systems programming.

### Weaknesses

- Large procedural systems can become difficult to maintain.
- Global state can introduce hidden dependencies.
- Complex domains may require richer abstraction mechanisms.
- Shared mutable data can complicate concurrent execution.

**Languages:** C, Fortran, Pascal, COBOL, BASIC.

**Recall:** *Imperative programming organized around procedures.*

---

## 7.3 Object-Oriented Programming (OOP)

**Definition:** Object-oriented programming organizes software around objects that encapsulate state and behavior. Objects interact through method calls or message passing.

An object combines data with operations that manipulate or interpret that data.

### Core concepts

| Concept | Meaning |
| --- | --- |
| Class | Definition describing the structure and behavior of objects |
| Object | Runtime instance of a class or object type |
| Attribute / Field | Data associated with an object |
| Method | Operation associated with an object |
| Encapsulation | Control access to internal state and implementation |
| Abstraction | Expose essential behavior while hiding unnecessary details |
| Inheritance | Derive a type from another type |
| Polymorphism | Use a common interface for different implementations |
| Composition | Construct complex objects from other objects |
| Association | Relationship between independent objects |
| Aggregation | Whole-part relationship with relatively independent lifetimes |
| Delegation | Forward responsibility to another object |

### Four commonly taught OOP principles

**1. Encapsulation**

Combine data and operations while controlling access to internal implementation.

```text
        Account
   +----------------+
   | - balance      |  Private state
   |                |
   | + deposit()    |  Public interface
   | + withdraw()   |
   | + getBalance() |
   +----------------+
```

**2. Abstraction**

Expose essential operations without requiring users to understand implementation details.

Example: A payment interface exposes `pay()` without exposing the internal acquiring, routing, and settlement implementation.

**3. Inheritance**

Allow one type to derive behavior or structure from another.

```text
          Animal
             |
      +------+------+
      |             |
     Dog           Cat
      |             |
    bark()        meow()
```

**4. Polymorphism**

Allow different object types to respond to the same interface in different ways.

### Example (Java)

```java
class Animal {
    void speak() {
        System.out.println("...");
    }
}

class Dog extends Animal {
    @Override
    void speak() {
        System.out.println("Woof");
    }
}
```

A reference of type `Animal` can refer to a `Dog`, and an overridden method can be selected through runtime dispatch.

### Polymorphism types

| Type | Description | Example |
| --- | --- | --- |
| Subtype polymorphism | Different subtypes implement a common interface | Inheritance/interfaces |
| Parametric polymorphism | Code works with a family of types | Generics |
| Ad-hoc polymorphism | Same operation supports different types | Function/operator overloading |
| Coercion polymorphism | Values are converted to compatible types | Numeric conversions |

### Static and dynamic dispatch

**Static dispatch**

- Method or function implementation is selected at compile time.
- Common with non-virtual methods, templates, and monomorphized generics.

**Dynamic dispatch**

- Implementation is selected at runtime.
- Common with virtual methods and interface-based object dispatch.

```text
                 Common Interface
                        |
             +----------+----------+
             |          |          |
           Type A     Type B     Type C
             |          |          |
          method()   method()   method()
             |          |          |
             +----------+----------+
                        |
               Runtime Selection
```

### Inheritance considerations

**Single inheritance:** A class has one direct parent class.

**Multiple inheritance:** A class inherits from multiple parent classes.

**Diamond problem:** Multiple inheritance paths can lead to ambiguity about shared base-class members or state.

```text
          Base
         /    \
      Left    Right
         \    /
         Child
```

Languages address this differently through virtual inheritance, interfaces, traits, method-resolution rules, or restrictions on multiple inheritance.

### Composition over inheritance

Composition often provides more flexible relationships than deep inheritance hierarchies.

```text
Inheritance:

       Vehicle
          |
         Car

Composition:

         Car
          |
    +-----+------+
    |            |
  Engine       Wheels
```

Composition is a design guideline, not an absolute rule. Inheritance remains useful when a genuine subtype relationship exists.

### SOLID principles

| Principle | Meaning |
| --- | --- |
| SRP | Single Responsibility Principle |
| OCP | Open-Closed Principle |
| LSP | Liskov Substitution Principle |
| ISP | Interface Segregation Principle |
| DIP | Dependency Inversion Principle |

- **SRP:** A module should have a focused responsibility.
- **OCP:** Extend behavior without unnecessarily modifying stable code.
- **LSP:** Subtypes should preserve the behavioral expectations of their base types.
- **ISP:** Prefer focused interfaces over unnecessarily large interfaces.
- **DIP:** High-level policy should depend on abstractions rather than concrete implementation details.

### Strengths

- Encapsulation supports controlled state management.
- Models complex domains through collaborating objects.
- Interfaces support extensibility.
- Polymorphism reduces conditional logic in suitable designs.

### Weaknesses

- Excessive abstraction can create unnecessary complexity.
- Deep inheritance can become fragile.
- Object allocation and indirection may introduce overhead.
- Mutable object graphs can be difficult to reason about.
- Poorly designed interfaces create tight coupling.

**Languages:** Java, C++, C#, Python, Ruby, Smalltalk, Swift.

**Recall:** *Objects encapsulate state and behavior; interfaces coordinate interaction.*

---

## 7.4 Functional Programming (FP)

**Definition:** Functional programming treats computation as the evaluation and composition of functions. It emphasizes immutable data, referential transparency, and controlled side effects.

Functional programming is not necessarily the complete absence of state or effects. Practical functional languages provide mechanisms for representing and managing effects explicitly.

### Core concepts

**1. Pure functions**

A pure function:

- Produces the same result for the same inputs under the same relevant conditions.
- Does not modify externally observable state.
- Does not depend on hidden mutable state or environmental changes.

```text
Input
  |
  v
Pure Function
  |
  v
Output
```

**2. Immutability**

Data cannot be modified after creation. Updates produce new values or new versions of structures.

**3. First-class functions**

Functions can be:

- Assigned to variables.
- Passed as arguments.
- Returned from other functions.
- Stored in data structures.

**4. Higher-order functions**

Functions that accept other functions or return functions.

**5. Referential transparency**

An expression can be replaced by its evaluated value without changing program behavior, assuming the expression is pure and its evaluation is deterministic.

**6. Recursion**

Recursive function composition is often used instead of explicit mutable loops.

**7. Lazy evaluation**

Expressions are evaluated only when their values are required.

**8. Function composition**

Combine smaller functions into a larger computation.

```text
Input
  |
  v
Function A
  |
  v
Function B
  |
  v
Function C
  |
  v
Output
```

### Example (Haskell)

```haskell
factorial :: Int -> Int
factorial 0 = 1
factorial n = n * factorial (n - 1)

map (*2) [1,2,3]
-- [2,4,6]

filter even [1..10]
-- [2,4,6,8,10]

foldr (+) 0 [1..5]
-- 15
```

### Common higher-order operations

| Operation | Meaning |
| --- | --- |
| `map` | Transform each element |
| `filter` | Retain elements satisfying a predicate |
| `fold` | Combine elements into an accumulated result |
| `reduce` | Common name for a fold-like reduction |
| `flatMap` | Transform and flatten nested results |
| `zip` | Combine corresponding elements |
| `compose` | Combine functions into a pipeline |
| `curry` | Convert a multi-argument function into chained single-argument functions |
| `partial application` | Fix some arguments to create a specialized function |

### Functional abstractions

**Functor**

A structure that supports mapping a function over values within a computational context.

Conceptually:

```text
Functor<F>
    map: (A -> B) -> F<A> -> F<B>
```

**Applicative**

An abstraction that supports applying functions to values within a context, including computations that can be combined without depending on one another's results.

**Monad**

An abstraction for sequencing computations where later operations can depend on earlier results.

Conceptually:

```text
Monad<M>
    bind: M<A> -> (A -> M<B>) -> M<B>
```

Examples of commonly used monadic types:

- `Maybe` / `Option`: Computation that may produce no value.
- `Either` / `Result`: Computation that may produce an error.
- `IO`: Computation involving input/output.
- `State`: Computation involving state transitions.

These are mathematical and programming abstractions; the exact definitions and available operations differ across languages.

### Effects and functional programming

Real applications need:

- File operations.
- Network communication.
- Database access.
- Randomness.
- Time.
- Mutable state.

Functional languages can represent these effects explicitly and compose them through dedicated abstractions.

```text
Pure Core
   |
   +---- Business Logic
   |
   +---- Transformations
   |
   +---- Validation
   |
   v
Effect Boundary
   |
   +---- Database
   +---- Network
   +---- Filesystem
   +---- User Interface
```

### Strengths

- Pure functions are easier to test.
- Immutable data reduces accidental mutation.
- Function composition supports modular design.
- Explicit effects can improve reasoning.
- Functional techniques can simplify parallel computation.

### Weaknesses

- Functional abstractions can be difficult for beginners.
- Excessive intermediate allocations may affect performance.
- Lazy evaluation can introduce unexpected resource behavior.
- Not every problem benefits from purely functional modeling.
- Practical systems still require careful effect management.

**Languages:** Haskell, Lisp, Clojure, F#, OCaml, Elixir, Erlang, Scala, Elm.

**Recall:** *Compose functions, prefer immutability, control effects.*

---

## 7.5 Logic Programming

**Definition:** Logic programming expresses computation through facts, rules, and queries. Instead of specifying every execution step, the programmer describes relationships and constraints that a reasoning engine attempts to satisfy.

### Core concepts

**Facts**

Statements representing relationships or known information.

```prolog
parent(alice, bob).
parent(bob, charlie).
```

**Rules**

Logical implications that derive additional relationships.

```prolog
ancestor(X, Y) :- parent(X, Y).

ancestor(X, Y) :-
    parent(X, Z),
    ancestor(Z, Y).
```

**Queries**

Questions submitted to the knowledge base.

```prolog
?- ancestor(alice, charlie).
```

**Unification**

The process of finding substitutions that make two logical terms equivalent.

Example:

```text
parent(alice, X)
parent(alice, bob)

Substitution:
X = bob
```

**Backtracking**

When one possible solution fails or more solutions are requested, the execution engine explores alternative possibilities.

**Resolution**

A logical inference mechanism used to derive conclusions from clauses.

**Constraint solving**

Finding values that satisfy a collection of logical or mathematical restrictions.

### Execution model

```text
             Facts
               |
               v
             Rules
               |
               v
             Knowledge Base
               |
               v
              Query
               |
               v
          Unification
               |
               v
           Resolution
               |
          +----+----+
          |         |
       Success    Failure
          |
          v
       Solution
```

### Example (Prolog)

```prolog
parent(alice, bob).
parent(bob, charlie).

ancestor(X, Y) :- parent(X, Y).

ancestor(X, Y) :-
    parent(X, Z),
    ancestor(Z, Y).

?- ancestor(alice, charlie).
true.
```

### Important variants

**Prolog**

A general-purpose logic programming language based on facts, rules, unification, and backtracking.

**Datalog**

A declarative logic language with restricted rule forms, often used in databases, program analysis, and recursive queries.

**Constraint Logic Programming (CLP)**

Combines logic programming with constraint-solving domains.

Examples:

- CLP(FD): Finite-domain constraints.
- CLP(R): Real-number constraints.

**Answer Set Programming (ASP)**

A declarative approach to solving complex combinatorial problems using stable-model semantics.

### Applications

- Rule-based expert systems.
- Knowledge representation.
- Scheduling and planning.
- Symbolic artificial intelligence.
- Natural language processing.
- Static program analysis.
- Graph and relationship queries.
- Configuration and policy systems.

### Strengths

- Natural representation of relationships and rules.
- Declarative problem formulation.
- Built-in search and inference mechanisms.
- Useful for symbolic reasoning and constraint problems.

### Weaknesses

- Search can become computationally expensive.
- Execution order and backtracking can affect performance.
- Debugging complex rule interactions can be difficult.
- Some domains require substantial integration with conventional programming.

**Languages:** Prolog, Datalog, Mercury, miniKanren, ASP systems such as Clingo.

**Recall:** *Declare facts and rules; query for solutions.*

---

## 7.6 Declarative Programming

**Definition:** Declarative programming describes the desired result, properties, or constraints without explicitly specifying every execution step.

It emphasizes *what* should be achieved rather than prescribing *how* every operation must be performed.

Logic programming is one form of declarative programming, but declarative programming is much broader.

### Core characteristics

- Describe results, relationships, or constraints.
- Hide lower-level execution details.
- Express computation using rules, queries, expressions, or specifications.
- Delegate execution strategy to a runtime, engine, or framework.
- Allow implementation details to be optimized independently of the declaration.

### Examples

**SQL**

```sql
SELECT *
FROM users
WHERE age > 18;
```

The query describes which records are required, not a precise sequence of file reads and filtering operations.

**HTML**

```html
<div class="container">
    <p>Hello</p>
</div>
```

Describes document structure rather than manually drawing each pixel.

**Regular expressions**

```regex
\d{3}-\d{4}
```

Describes a pattern to match.

**Infrastructure as Code**

```text
Desired State:
    3 application instances
    1 database service
    Private network
    Encrypted storage
```

A declarative infrastructure engine determines how to reconcile the current environment with the desired state.

### Declarative subcategories

| Category | Purpose | Examples |
| --- | --- | --- |
| Query languages | Describe data retrieval | SQL |
| Logic languages | Express logical relationships | Prolog, Datalog |
| Markup languages | Describe document structure | HTML, XML |
| Styling languages | Describe presentation rules | CSS |
| Configuration languages | Describe desired settings | YAML-based configurations |
| Constraint languages | Express restrictions | SMT-LIB |
| Infrastructure languages | Declare desired infrastructure | Terraform HCL, Kubernetes manifests |

### Declarative vs imperative

| Dimension | Imperative | Declarative |
| --- | --- | --- |
| Focus | How | What |
| Control flow | Explicitly specified | Often abstracted |
| State | Frequently mutable | Often described as desired state |
| Execution | Programmer controls steps | Engine determines strategy |
| Optimization | Often manually controlled | May be delegated to engine |
| Example | Loop through records | SQL query |

### Important qualification

Declarative programming does not necessarily mean:

- No state.
- No side effects.
- No execution order.
- No implementation details.
- Automatically better performance.

Declarative systems still have execution semantics, and performance may depend heavily on the underlying engine.

### Strengths

- Concise expression of intent.
- Can enable powerful automatic optimization.
- Reduces repetitive implementation details.
- Separates requirements from execution mechanisms.

### Weaknesses

- Execution behavior may be less transparent.
- Debugging may require understanding the underlying engine.
- Performance can be difficult to predict.
- Some tasks are awkward to express declaratively.

**Recall:** *Describe the desired result, not every execution step.*

---

## 7.7 Concurrent and Parallel Programming

**Definition:** Concurrent programming structures multiple computations so they can make progress during overlapping periods. Parallel programming executes multiple computations simultaneously.

Concurrency is a program-organization and execution concept; parallelism is simultaneous execution.

### Concurrency vs parallelism

```text
Concurrency (interleaved):

Task A: A1 ---- A2          A3
Task B:      B1 ---- B2 ---- B3

Parallelism (simultaneous):

Core 1: A1 ---- A2 ---- A3
Core 2: B1 ---- B2 ---- B3
```

A concurrent program can execute on one processor through interleaving. Parallel execution requires multiple execution resources or equivalent hardware support.

### Core concepts

| Concept | Meaning |
| --- | --- |
| Process | An executing program instance with its own process-level resources |
| Thread | An execution unit within a process |
| Task | A unit of work scheduled by a runtime or framework |
| Coroutine | A computation that can suspend and resume |
| Mutex | Mutual-exclusion synchronization primitive |
| Semaphore | Synchronization primitive using a counter |
| Atomic operation | Operation with defined indivisibility and memory-ordering semantics |
| Future | Representation of a result that may become available later |
| Promise | Mechanism for completing a future |
| Channel | Communication mechanism between execution units |
| Actor | Independent computational entity communicating through messages |
| Scheduler | Component that determines when work executes |

### Common concurrency models

**1. Threads and shared memory**

Multiple threads access shared process memory.

```text
           Shared Memory
          /      |      \
         /       |       \
      Thread A Thread B Thread C
```

Synchronization mechanisms:

- Mutexes.
- Read-write locks.
- Semaphores.
- Condition variables.
- Atomics.

**2. Actor model**

Each actor owns private state and communicates through messages.

```text
      Actor A
         |
      Message
         |
      Actor B
         |
      Message
         |
      Actor C
```

**3. Communicating Sequential Processes (CSP)**

Independent processes communicate through channels.

```text
 Process A ---- Channel ---- Process B
```

Go's goroutines and channels are strongly associated with CSP-inspired concurrency.

**4. Software Transactional Memory (STM)**

Shared-memory operations are grouped into transactions. The runtime coordinates concurrent access to maintain transactional consistency.

**5. Fork-join**

A computation splits into parallel tasks and joins their results.

```text
            Main Task
                |
             Fork
            /    \
         Task A  Task B
            \    /
              Join
                |
             Result
```

### Common concurrency problems

**Race condition**

The result depends on the relative timing or interleaving of operations.

**Data race**

Two or more concurrent accesses target the same memory location, at least one access is a write, and the accesses are not properly synchronized.

A data race is a specific form of race condition.

**Deadlock**

Two or more execution units wait indefinitely for resources held by one another.

**Starvation**

An execution unit is repeatedly denied the resources needed to make progress.

**Livelock**

Execution units remain active but repeatedly interfere with one another without making meaningful progress.

**Priority inversion**

A high-priority task is indirectly blocked by a lower-priority task holding a required resource.

### Synchronization concepts

| Mechanism | Purpose |
| --- | --- |
| Mutex | Protect critical sections |
| Read-write lock | Allow concurrent readers and exclusive writers |
| Semaphore | Limit concurrent access or coordinate events |
| Condition variable | Wait for a condition to become true |
| Atomic | Provide indivisible operations with memory-ordering guarantees |
| Barrier | Wait until a group of tasks reaches a synchronization point |
| Message passing | Communicate without directly sharing mutable state |

### Memory ordering

Atomic operations do more than prevent torn updates. Their memory-ordering rules determine when writes performed by one thread become visible to another.

Common ordering concepts:

- Relaxed.
- Acquire.
- Release.
- Acquire-release.
- Sequential consistency.

Incorrect ordering can cause subtle concurrency bugs even when individual operations are atomic.

### Example (Go)

```go
ch := make(chan int)

go func() {
    ch <- 42
}()

x := <-ch
```

The goroutine sends a value through a channel, and the receiving operation obtains it.

### Asynchronous programming

Asynchronous programming allows a task to suspend while waiting for an operation, allowing other work to proceed.

Common abstractions:

- `async` / `await`.
- Futures and promises.
- Event loops.
- Callbacks.
- Coroutines.
- Nonblocking I/O.

**Async does not automatically mean parallel.** An asynchronous runtime can execute many tasks on one thread.

### Concurrency vs parallelism vs asynchrony

| Concept | Primary concern |
| --- | --- |
| Concurrency | Multiple computations making progress |
| Parallelism | Multiple computations executing simultaneously |
| Asynchrony | Non-blocking or deferred completion |
| Multithreading | Multiple threads of execution |
| Distributed computing | Computation across multiple machines or nodes |

### Strengths

- Better utilization of multicore processors.
- Responsive user interfaces and services.
- Efficient handling of I/O-bound workloads.
- Improved throughput for suitable workloads.

### Weaknesses

- Synchronization complexity.
- Race conditions and deadlocks.
- Difficult-to-reproduce bugs.
- Scheduling and communication overhead.
- More complicated debugging and testing.

**Languages:** Go, Erlang, Rust, Java, C++, C#, Kotlin, Swift, Clojure.

**Recall:** *Concurrency organizes independent work; parallelism executes work simultaneously.*

---

## 7.8 Reactive Programming

**Definition:** Reactive programming models computation as the propagation of changes and events through relationships between data producers and consumers.

Instead of repeatedly requesting updated values, components can subscribe to changes and react when new values become available.

### Core concepts

| Concept | Meaning |
| --- | --- |
| Observable | Source of a sequence of values or events |
| Observer | Consumer that reacts to emitted values |
| Subscription | Relationship between a producer and consumer |
| Operator | Transformation or combination applied to a stream |
| Stream | Sequence of events or values over time |
| Subject | Object that can act as both an observer and an observable |
| Scheduler | Controls when and where stream operations execute |
| Backpressure | Mechanism for handling mismatched producer and consumer rates |
| Hot observable | Emits independently of individual subscriptions |
| Cold observable | Typically begins producing separately for each subscription |

### Reactive pipeline

```text
        Event Source
             |
             v
          Stream
             |
             v
        Filter Events
             |
             v
      Transform Values
             |
             v
       Combine / Merge
             |
             v
          Observer
             |
             v
        Application
```

### Common operators

| Operator | Purpose |
| --- | --- |
| `map` | Transform emitted values |
| `filter` | Retain matching values |
| `merge` | Combine multiple streams |
| `concat` | Process streams sequentially |
| `debounce` | Wait for a quiet interval before emitting |
| `throttle` | Limit emission frequency |
| `distinct` | Suppress duplicate values |
| `take` | Consume a limited number of values |
| `switchMap` | Switch to a new inner stream |
| `combineLatest` | Combine the latest values from multiple streams |
| `retry` | Resubscribe after an error under defined conditions |

### Example (RxJS)

```javascript
observable
  .pipe(
    filter(x => x > 10),
    map(x => x * 2)
  )
  .subscribe(x => console.log(x));
```

### Event-driven vs reactive programming

**Event-driven programming**

- Responds to discrete events.
- Common in user interfaces and event loops.
- Often uses handlers and callbacks.

**Reactive programming**

- Models ongoing streams and relationships.
- Supports transformation, combination, and propagation.
- Often includes explicit stream lifecycle and backpressure semantics.

The two approaches overlap, but they are not identical.

### Reactive system characteristics

The Reactive Manifesto describes four desirable system properties:

1. **Responsive:** Responds in a timely manner.
2. **Resilient:** Remains responsive under failure.
3. **Elastic:** Adjusts resources to changing workloads.
4. **Message-driven:** Uses asynchronous message passing.

These are architectural characteristics, not a strict definition of every reactive programming library.

### Applications

- Real-time dashboards.
- User interfaces.
- Live notifications.
- Sensor and telemetry processing.
- Streaming data pipelines.
- Event-driven backend systems.

### Strengths

- Natural handling of asynchronous event streams.
- Composable transformations.
- Useful for real-time applications.
- Can simplify propagation of changing data.

### Weaknesses

- Complex stream lifecycles.
- Difficult debugging of asynchronous chains.
- Backpressure and error semantics require care.
- Excessive operators can reduce readability.

**Languages / Frameworks:** RxJS, Project Reactor, RxJava, Combine, ReactiveX, Elm.

**Recall:** *Represent changes as streams and react to their propagation.*

---

## 7.9 Dataflow Programming

**Definition:** Dataflow programming represents computation as a directed graph of operations. Data moves through edges, and operations execute when their required inputs become available.

### Core concepts

| Concept | Meaning |
| --- | --- |
| Node | Computational operation |
| Edge | Data dependency or communication path |
| Input | Data received by a node |
| Output | Data produced by a node |
| Dependency | Relationship determining when an operation can execute |
| Graph execution | Evaluation of nodes according to dependency readiness |
| Pipeline | Sequence of connected transformations |
| Dataflow scheduler | Determines when ready operations execute |

### Basic architecture

```text
       Input A       Input B
           \           /
            \         /
             v       v
            Operation 1
                 |
                 v
            Operation 2
                 |
             +---+---+
             |       |
             v       v
        Operation 3  Operation 4
             |       |
             +---+---+
                 |
                 v
               Output
```

### Execution models

**Static dataflow**

- Graph structure and dependencies are largely fixed.
- Execution follows a predefined dependency structure.

**Dynamic dataflow**

- Operations and dependencies may be created or modified during execution.

**Synchronous dataflow**

- Operations execute according to defined logical time steps.
- Common in signal processing and embedded control systems.

**Streaming dataflow**

- Data items continuously move through processing stages.

**Distributed dataflow**

- Nodes execute across multiple machines, with data exchanged between them.

### Example applications

**Machine learning**

```text
Input Tensor
     |
     v
Matrix Multiplication
     |
     v
Activation
     |
     v
Loss Calculation
     |
     v
Gradient Computation
     |
     v
Parameter Update
```

**Data engineering**

```text
Source
  |
  v
Extract
  |
  v
Transform
  |
  v
Validate
  |
  v
Load
```

### Examples of tools

- TensorFlow.
- Apache Beam.
- Apache Flink.
- Apache NiFi.
- LabVIEW.
- MATLAB Simulink.
- GNU Radio.
- PyTorch computational graphs.

### Dataflow vs control flow

| Dimension | Dataflow | Control flow |
| --- | --- | --- |
| Organization | Graph of data dependencies | Sequence and branches of instructions |
| Execution trigger | Input availability | Control-flow rules |
| Parallelism | Can emerge from independent nodes | Often explicitly structured |
| Main concern | Data movement and dependency | Instruction execution order |
| Common use | ML, pipelines, signal processing | General-purpose programming |

### Strengths

- Exposes independent operations for parallel execution.
- Makes dependencies explicit.
- Useful for pipeline processing.
- Fits numerical and streaming computation.

### Weaknesses

- Dynamic control flow may be less natural.
- Graph construction and scheduling have overhead.
- Debugging complex graphs can be difficult.
- Large graphs may be challenging to inspect.

**Examples:** TensorFlow, Apache Beam, LabVIEW, Simulink, Apache Flink.

**Recall:** *Computation is a graph of operations connected by data dependencies.*

---

## 7.10 Aspect-Oriented Programming (AOP)

**Definition:** Aspect-oriented programming separates cross-cutting concerns into modular units called aspects.

Cross-cutting concerns are behaviors that affect multiple parts of a program and are otherwise repeated across many components.

Examples:

- Logging.
- Authorization.
- Authentication checks.
- Transaction management.
- Metrics collection.
- Tracing.
- Auditing.

### Core concepts

| Concept | Meaning |
| --- | --- |
| Aspect | Module encapsulating a cross-cutting concern |
| Join point | A point in program execution where an aspect may apply |
| Pointcut | Rule selecting join points |
| Advice | Code executed at a selected join point |
| Weaving | Integration of aspects with application code |
| Target | Component affected by an aspect |
| Introduction | Adding members or interfaces to existing types through an aspect mechanism |

### Types of advice

- **Before:** Executes before the selected operation.
- **After returning:** Executes after successful completion.
- **After throwing:** Executes after an exception.
- **After:** Executes after completion, whether successful or exceptional, depending on the framework.
- **Around:** Wraps the selected operation and can control whether it proceeds.

### Conceptual example

```text
             Business Method
                    |
             Selected Join Point
                    |
                    v
              Logging Aspect
                    |
                    v
              Security Aspect
                    |
                    v
              Business Logic
                    |
                    v
                 Result
```

### Example (AspectJ)

```java
aspect Logging {
    before(): call(* *.save(..)) {
        System.out.println("Saving...");
    }
}
```

This conceptual example applies logging advice before matching `save` method calls.

### Weaving approaches

| Approach | Description |
| --- | --- |
| Compile-time | Aspects integrated during compilation |
| Post-compile | Aspects integrated into compiled artifacts |
| Load-time | Aspects integrated while classes are loaded |
| Runtime proxies | Framework intercepts calls through proxy objects |

### Strengths

- Separates cross-cutting concerns.
- Reduces repetitive implementation.
- Centralizes shared behavior.
- Can improve consistency across application components.

### Weaknesses

- Hidden execution behavior can make debugging difficult.
- Pointcut expressions may affect unintended operations.
- Runtime proxies can introduce overhead and limitations.
- Excessive use makes control flow less transparent.

### Modern alternatives and overlap

AOP ideas also appear in:

- Middleware.
- Decorators.
- Interceptors.
- HTTP filters.
- Dependency-injection frameworks.
- Compiler instrumentation.
- Observability agents.

Not every middleware or decorator system is formally aspect-oriented programming.

**Languages / Frameworks:** AspectJ, Spring AOP, PostSharp, various proxy and interceptor frameworks.

**Recall:** *Separate behavior that cuts across multiple modules.*

---

## 7.11 Array and Vector Programming

**Definition:** Array programming expresses operations over entire arrays, vectors, matrices, or higher-dimensional data structures rather than explicitly processing each element one at a time.

It is particularly important in numerical computing, scientific simulation, machine learning, and signal processing.

### Core concepts

**Vectorization**

Apply an operation to many elements as a single high-level operation.

**Broadcasting**

Allow operations between arrays with compatible but different shapes by logically expanding dimensions.

**Element-wise operations**

Apply an operation independently to corresponding elements.

**Reduction**

Combine multiple elements into a smaller result, such as a sum or maximum.

**Matrix operations**

Apply linear algebra operations such as matrix multiplication and transposition.

### Example (NumPy)

```python
import numpy as np

a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

print(a + b)
# [5 7 9]

print(a * b)
# [4 10 18]

print(np.sum(a))
# 6
```

### Vectorization vs explicit iteration

```text
Explicit iteration:

for each element:
    calculate result
    store result

Vectorized computation:

Result = Array Operation(Input)
```

Vectorization may allow optimized native loops, SIMD instructions, and accelerator execution. It does not guarantee that every operation is faster: allocation, memory bandwidth, data size, and implementation matter.

### Broadcasting example

```text
Matrix (3 x 3):

[1 2 3]
[4 5 6]
[7 8 9]

Vector (3):

[10 20 30]

Broadcast addition:

[11 22 33]
[14 25 36]
[17 28 39]
```

### Array programming languages and tools

- APL.
- J.
- MATLAB.
- GNU Octave.
- NumPy.
- Julia.
- R.
- Fortran array operations.
- TensorFlow and PyTorch tensor APIs.

### Applications

- Scientific computing.
- Linear algebra.
- Image processing.
- Machine learning.
- Numerical simulation.
- Financial modeling.
- Signal processing.

### Strengths

- Concise mathematical expressions.
- Potentially efficient native and SIMD implementations.
- Natural representation of numerical operations.
- Compatible with GPU and accelerator execution.

### Weaknesses

- Temporary arrays can consume memory.
- Broadcasting can hide large computational costs.
- Irregular data structures are less natural.
- Performance depends on memory layout and implementation.
- Debugging shape mismatches can be difficult.

**Recall:** *Express computation over entire arrays and tensors.*

---

## 7.12 Probabilistic Programming

**Definition:** Probabilistic programming represents statistical and probabilistic models as programs. Inference engines estimate distributions or unknown parameters based on observations and assumptions.

A probabilistic program describes uncertainty as part of the computational model.

### Core concepts

**Random variable**

A variable whose value is governed by a probability distribution.

**Probability distribution**

A mathematical description of possible outcomes and their probabilities.

Examples:

- Bernoulli.
- Binomial.
- Normal.
- Poisson.
- Exponential.
- Categorical.

**Prior distribution**

Represents beliefs or assumptions about unknown parameters before observing data.

**Likelihood**

Describes the probability of observed data given model parameters.

**Posterior distribution**

Represents updated beliefs about parameters after incorporating observations.

Bayes' theorem:

$$P(\theta \mid D)
=
\frac{P(D \mid \theta)P(\theta)}{P(D)}
$$

Where:

- $(\theta)$: Unknown parameters.
- $(D)$: Observed data.
- $(P(\theta))$: Prior.
- $(P(D \mid \theta))$: Likelihood.
- $(P(\theta \mid D))$: Posterior.

### Probabilistic program structure

```text
             Model
               |
       +-------+-------+
       |               |
     Prior          Likelihood
       |               |
       +-------+-------+
               |
          Observations
               |
               v
           Inference
               |
               v
       Posterior Distribution
               |
               v
      Prediction / Decision
```

### Example (Stan)

```stan
data {
    int N;
    array[N] real y;
}

parameters {
    real mu;
    real<lower=0> sigma;
}

model {
    y ~ normal(mu, sigma);
}
```

This model assumes observations are generated from a normal distribution with unknown mean and positive standard deviation. Stan performs inference over the model parameters.

### Inference methods

| Method | Description |
| --- | --- |
| MCMC | Samples from a target probability distribution |
| Metropolis-Hastings | MCMC algorithm using proposals and acceptance probabilities |
| Gibbs sampling | Samples parameters conditionally |
| Hamiltonian Monte Carlo | Uses gradient information to explore parameter space |
| NUTS | Adaptive HMC algorithm |
| Variational inference | Approximates a complex distribution with a simpler one |
| Importance sampling | Estimates expectations using weighted samples |
| Sequential Monte Carlo | Uses populations of weighted particles |

### Applications

- Bayesian statistics.
- Scientific modeling.
- Risk estimation.
- Medical research.
- Financial forecasting.
- Causal modeling.
- Decision-making under uncertainty.
- Probabilistic machine learning.

### Strengths

- Represents uncertainty explicitly.
- Separates model specification from inference algorithms.
- Supports Bayesian reasoning.
- Can provide uncertainty estimates rather than only point predictions.

### Weaknesses

- Inference can be computationally expensive.
- Model assumptions can be incorrect.
- Poorly conditioned models can be difficult to fit.
- Results require careful diagnostics and interpretation.
- Different inference algorithms have different convergence and approximation properties.

**Languages / Frameworks:** Stan, PyMC, NumPyro, Pyro, Turing.jl, WebPPL.

**Recall:** *Describe probabilistic models as programs and infer their unknowns.*

---

## 7.13 Event-Driven Programming

**Definition:** Event-driven programming structures application behavior around events. Components respond when events occur rather than executing only through a fixed sequential flow.

It is widely used in interactive applications, servers, user interfaces, and embedded systems.

### Core concepts

| Concept | Meaning |
| --- | --- |
| Event | An occurrence that may trigger application behavior |
| Event source | Component that produces an event |
| Event handler | Function executed in response to an event |
| Event loop | Mechanism that retrieves and dispatches events |
| Event queue | Stores pending events |
| Callback | Function invoked when a specific event or operation occurs |
| Dispatcher | Routes events to appropriate handlers |
| Event bus | Communication mechanism for publishing and subscribing to events |

### Event-driven architecture

```text
       User / System / Device
                 |
                 v
             Event Source
                 |
                 v
             Event Queue
                 |
                 v
            Event Dispatcher
                 |
          +------+------+ 
          |      |      |
          v      v      v
       Handler Handler Handler
          |      |      |
          +------+------+
                 |
                 v
          Application State
```

### Example (JavaScript)

```javascript
button.addEventListener("click", () => {
    console.log("Button clicked");
});
```

The handler executes when the corresponding event is dispatched.

### Event loop

A common event-loop architecture:

```text
         Event Queue
              |
              v
         Event Loop
              |
              v
       Execute Handler
              |
              v
        Return to Loop
```

Some runtimes also coordinate timers, asynchronous I/O completions, microtasks, and other queues.

### Event-driven vs reactive

| Event-driven | Reactive |
| --- | --- |
| Focuses on handling events | Focuses on propagation of changes and streams |
| Often uses callbacks and handlers | Often uses stream abstractions and operators |
| Events may be independent | Events may participate in data dependencies |
| Common in UI and server dispatch | Common in stream processing and reactive UI |

### Applications

- Graphical user interfaces.
- Web servers.
- Message brokers.
- Payment notifications.
- IoT systems.
- Embedded control systems.
- Real-time dashboards.

### Strengths

- Responsive applications.
- Loose coupling between event producers and consumers.
- Natural handling of external inputs.
- Supports asynchronous system architecture.

### Weaknesses

- Event ordering can become difficult to understand.
- Event loss and duplicate delivery require handling.
- Long-running handlers can block event loops.
- Debugging distributed event flows can be difficult.

**Languages / Frameworks:** JavaScript, Node.js, Python asyncio, Java, Qt, .NET.

**Recall:** *Events trigger handlers and drive application behavior.*

---

## 7.14 Stream and Pipeline Programming

**Definition:** Stream programming treats data as a sequence of elements processed through operations. Pipeline programming connects processing stages so that outputs from one stage become inputs to another.

These approaches are especially useful for large datasets, continuous data, and composable transformations.

### Core concepts

- Source.
- Transformation.
- Filtering.
- Mapping.
- Aggregation.
- Windowing.
- Sink.
- Buffering.
- Backpressure.
- Fault handling.

### Pipeline structure

```text
     Data Source
          |
          v
       Extract
          |
          v
       Validate
          |
          v
      Transform
          |
          v
       Aggregate
          |
          v
        Output
```

### Batch vs streaming

| Dimension | Batch processing | Stream processing |
| --- | --- | --- |
| Input | Finite dataset | Continuous or unbounded data |
| Execution | Processes collected data | Processes arriving events |
| Latency | Often higher | Can be low |
| State | Often job-scoped | May maintain ongoing state |
| Examples | Batch ETL | Live telemetry |

### Stream-processing concepts

**Windowing**

Group events into logical intervals.

- Tumbling windows: Fixed, non-overlapping intervals.
- Sliding windows: Overlapping intervals.
- Session windows: Groups events based on activity gaps.

**Event time**

Time when an event actually occurred.

**Processing time**

Time when the processing system handles an event.

**Watermark**

A mechanism for estimating how far event-time processing has progressed and managing late-arriving data.

**Exactly-once processing**

A guarantee that each logical event affects the final result once under a defined system model. This usually requires coordinated processing, state, and sink semantics; it should not be assumed merely because a framework advertises exactly-once support.

### Applications

- ETL pipelines.
- Financial transaction processing.
- Telemetry.
- Log processing.
- Fraud detection.
- Real-time analytics.
- IoT data processing.

### Tools

- Apache Kafka.
- Apache Flink.
- Apache Beam.
- Spark Structured Streaming.
- Kafka Streams.
- Unix pipes.
- RxJS.

### Strengths

- Composable processing stages.
- Supports large and continuous data volumes.
- Can enable low-latency processing.
- Allows independent scaling of pipeline stages.

### Weaknesses

- Ordering and late events complicate processing.
- Backpressure requires careful design.
- Distributed state and fault recovery are challenging.
- Pipeline debugging can be difficult.

**Recall:** *Transform data through connected processing stages.*

---

## 7.15 Generic and Parametric Programming

**Definition:** Generic programming expresses algorithms and data structures independently of particular concrete types, while preserving type checking and reusable implementation.

Parametric polymorphism allows code to operate uniformly over types supplied as parameters.

### Core concepts

| Concept | Meaning |
| --- | --- |
| Generic type | Type parameterized by other types |
| Generic function | Function operating over type parameters |
| Type parameter | Placeholder for a concrete type |
| Constraint | Requirement a type parameter must satisfy |
| Trait / Interface | Defines required operations or behavior |
| Template | Compile-time parameterized definition, commonly in C++ |
| Monomorphization | Generate specialized implementations for concrete types |
| Type erasure | Hide concrete type information behind a common representation |

### Example (Rust)

```rust
fn identity<T>(value: T) -> T {
    value
}
```

The function works with many types without requiring a separate implementation for each one.

### Generic constraints

```text
Generic Function
      |
      v
Type Parameter T
      |
      v
Required Constraints
      |
      v
Valid Concrete Types
```

A constrained generic operation can require a type to support comparison, serialization, arithmetic, or another defined capability.

### Forms of polymorphism

| Form | Description |
| --- | --- |
| Parametric | One implementation works across type parameters |
| Ad-hoc | Different implementations for different types |
| Subtype | A value is used through a compatible parent type or interface |
| Structural | Compatibility determined by supported structure |
| Nominal | Compatibility determined by declared type relationships |

### Languages and mechanisms

- C++ templates.
- Rust generics and traits.
- Java generics.
- C# generics.
- TypeScript generics.
- Haskell type classes.
- Swift generics and protocols.
- OCaml polymorphic types.

### Benefits

- Reusable implementations.
- Stronger compile-time checking.
- Reduced duplication.
- Potential for specialized optimization.
- More expressive APIs.

### Challenges

- Complex constraints can be difficult to understand.
- Compilation errors may become complicated.
- Monomorphization can increase binary size.
- Type erasure may introduce runtime indirection.
- Generic abstractions can become overengineered.

**Recall:** *Parameterize code over types while preserving constraints and correctness.*

---

## 7.16 Metaprogramming and Reflective Programming

**Definition:** Metaprogramming is the practice of writing programs that generate, inspect, transform, or manipulate other programs or their structures.

Reflection is the ability of a running program to inspect or interact with its own types, objects, or structure.

### Core concepts

| Concept | Meaning |
| --- | --- |
| Macro | Language mechanism for transforming or generating code |
| Reflection | Runtime or compile-time inspection of program structures |
| Annotation | Metadata associated with program elements |
| Decorator | Mechanism for wrapping or modifying behavior |
| Code generation | Automatic production of source or executable code |
| Compile-time evaluation | Execute computations during compilation |
| DSL | Domain-specific language designed for a particular problem |
| AST | Abstract syntax tree representing program structure |

### Metaprogramming levels

**Compile-time metaprogramming**

Code generation or transformation occurs during compilation.

Examples:

- C/C++ preprocessor macros.
- Rust procedural macros.
- C++ templates and `constexpr`.
- Template Haskell.

**Runtime metaprogramming**

A running program inspects or modifies program structures.

Examples:

- Python reflection.
- Java reflection.
- Dynamic proxies.
- Runtime decorators and metaclasses.

### Macro categories

- Textual macros.
- Declarative macros.
- Procedural macros.
- Hygienic macros.
- Compile-time function execution.

**Macro hygiene**

A hygienic macro system reduces unintended variable-name collisions and accidental capture between generated and surrounding code.

### Example applications

- Serialization code generation.
- ORM model generation.
- Dependency injection.
- Test generation.
- Compiler plugins.
- Domain-specific languages.
- API client generation.

### Strengths

- Reduces repetitive code.
- Enables domain-specific abstractions.
- Automates boilerplate.
- Can move work from runtime to compile time.

### Weaknesses

- Generated code may be difficult to debug.
- Excessive abstraction can obscure program behavior.
- Reflection can weaken encapsulation.
- Compile-time processing can increase build complexity.
- Unsafe code generation may introduce security vulnerabilities.

**Recall:** *Programs inspect, transform, or generate programs.*

---

## 7.17 Constraint-Based and Rule-Based Programming

**Definition:** Constraint-based programming specifies conditions that solutions must satisfy. A solver searches for assignments or configurations meeting those constraints.

It is closely related to logic programming but places greater emphasis on mathematical restrictions and solving mechanisms.

### Core concepts

**Variables**

Unknown values to be determined.

**Domains**

The allowed values for variables.

**Constraints**

Conditions restricting valid combinations of values.

**Constraint propagation**

Use known restrictions to reduce possible values before or during search.

**Search**

Explore remaining candidate assignments.

**Satisfiability**

Determine whether at least one assignment satisfies all constraints.

### Example: Scheduling

Suppose three tasks must be assigned to time slots.

```text
Variables:
    A, B, C

Domains:
    {Morning, Afternoon, Evening}

Constraints:
    A != B
    B != C
    A != C
```

A valid assignment is:

```text
A = Morning
B = Afternoon
C = Evening
```

### Constraint satisfaction problem (CSP)

A CSP is commonly represented as:

$CSP = (X, D, C)$

Where:

- $(X)$: Variables.
- $(D)$: Domains of possible values.
- $(C)$: Constraints.

### Important techniques

- Backtracking search.
- Constraint propagation.
- Arc consistency.
- Forward checking.
- Variable ordering heuristics.
- Domain ordering heuristics.
- SAT solving.
- SMT solving.

### SAT vs SMT

**SAT (Boolean satisfiability)**

Determines whether a Boolean formula has a satisfying assignment.

**SMT (Satisfiability Modulo Theories)**

Extends Boolean satisfiability with theories such as:

- Integer arithmetic.
- Real arithmetic.
- Bit vectors.
- Arrays.
- Uninterpreted functions.

### Applications

- Timetabling.
- Resource allocation.
- Configuration.
- Hardware verification.
- Scheduling.
- Automated planning.
- Formal verification.
- Optimization.

### Tools

- MiniZinc.
- Google OR-Tools.
- Z3.
- CVC5.
- Clingo.

**Recall:** *Specify constraints; let a solver find valid assignments.*

---

## 7.18 Logic, Functional, and Declarative Relationships

These paradigms are related but should not be treated as synonyms.

| Paradigm | Main abstraction | Typical expression |
| --- | --- | --- |
| Imperative | Instructions and state | Assignments, loops |
| Procedural | Procedures | Function calls |
| OOP | Objects | Methods and interfaces |
| Functional | Functions | Composition and transformation |
| Logic | Logical relationships | Facts and rules |
| Declarative | Desired results | Queries and specifications |
| Constraint-based | Restrictions | Variables and constraints |
| Reactive | Change propagation | Event streams |
| Dataflow | Dependencies | Graphs of operations |
| Array | Whole-array operations | Vectorized expressions |
| Probabilistic | Uncertain models | Distributions and inference |
| Concurrent | Independent computations | Tasks and synchronization |
| Event-driven | Event handling | Event dispatch and handlers |
| Stream | Continuous sequences | Transformations and windows |
| AOP | Cross-cutting concerns | Aspects and advice |

### Paradigms can be combined

A single application may use several paradigms simultaneously.

Example: A payment-processing service.

```text
                Payment System
                      |
        +-------------+-------------+
        |             |             |
        v             v             v
    Procedural       OOP         Functional
    Validation      Domain      Transformations
        |             |             |
        +-------------+-------------+
                      |
                      v
                Event-Driven
                Notifications
                      |
                      v
                 Concurrent
                 Processing
                      |
                      v
                Declarative
                SQL Queries
                      |
                      v
                Reactive
                Monitoring
```

Paradigms are complementary tools, not mutually exclusive categories.

---

## 7.19 Choosing a Programming Paradigm

Paradigm selection depends on the problem, language, runtime, team, performance constraints, and maintainability requirements.

| Problem domain | Useful paradigms |
| --- | --- |
| Embedded firmware | Imperative, procedural, state-machine-based |
| Operating systems | Imperative, procedural, concurrent |
| Enterprise applications | OOP, procedural, functional |
| Mathematical computation | Functional, array, declarative |
| Database queries | Declarative, logic |
| Machine learning | Array, dataflow, functional |
| Real-time event processing | Event-driven, stream, concurrent |
| Distributed systems | Actor, message-passing, event-driven |
| Rule engines | Logic, constraint-based |
| Scheduling | Constraint-based, optimization-oriented |
| UI applications | Event-driven, reactive, declarative |
| Scientific simulation | Array, functional, imperative |
| Security policy engines | Declarative, logic, constraint-based |

### Decision considerations

1. **State complexity:** How much mutable state is necessary?
2. **Concurrency:** Are operations independent or interdependent?
3. **Performance:** Are memory allocation, dispatch, or abstraction costs important?
4. **Correctness:** Can constraints, types, or immutable structures prevent errors?
5. **Domain representation:** Does the problem naturally fit objects, functions, rules, or dataflow graphs?
6. **Maintainability:** Can developers understand the resulting abstractions?
7. **Tooling:** Does the ecosystem support the selected paradigm?
8. **Interoperability:** Must the solution integrate with existing systems?

### Practical guideline

Use the simplest paradigm or combination of paradigms that expresses the problem clearly and satisfies the system's requirements.

---

## 7.20 Modern Paradigm Evolution and SOTA

Programming paradigms continue to evolve as hardware, type systems, distributed computing, security requirements, and application domains change.

The following are important modern directions and active research areas rather than a single universally accepted definition of state-of-the-art programming.

### 1. Multi-paradigm programming

Modern languages increasingly combine multiple approaches.

Examples:

- Rust: Imperative, functional, generic, concurrent.
- Python: Procedural, OOP, functional, asynchronous.
- Scala: OOP, functional, concurrent.
- Kotlin: OOP, functional, coroutine-based.
- C++: Imperative, procedural, OOP, generic, functional.
- Swift: OOP, protocol-oriented, functional, concurrent.

**Trend:** Choose the abstraction appropriate to each component instead of forcing an entire application into one paradigm.

### 2. Functional-core, imperative-shell architecture

Separate deterministic business logic from external effects.

```text
         External World
               |
               v
       Imperative Shell
               |
        Input / Output
               |
               v
        Functional Core
               |
       Pure Transformations
               |
               v
            Results
               |
               v
       Imperative Shell
               |
               v
         External World
```

Benefits:

- Easier unit testing.
- Reduced hidden state.
- Clearer effect boundaries.
- More predictable business logic.

### 3. Effect systems and algebraic effects

Effect systems describe or constrain the effects a computation may perform.

Potentially tracked effects include:

- State mutation.
- Exceptions.
- I/O.
- Asynchronous operations.
- Resource access.
- Nondeterminism.

Algebraic effects and handlers provide mechanisms for defining and interpreting computational effects separately from the code that requests them.

**Importance:** More explicit effect management can improve modularity, testability, and reasoning about program behavior.

### 4. Ownership, borrowing, and linear types

Ownership-oriented programming makes resource lifetime and access rules explicit.

Related concepts:

- Ownership.
- Borrowing.
- Lifetimes.
- Move semantics.
- Affine types.
- Linear types.
- Uniqueness types.

A linear value must be used exactly once under the type system's rules. An affine value may be used at most once.

These ideas help prevent:

- Use-after-free.
- Double-free.
- Certain data races.
- Invalid resource access.
- Accidental duplication of unique resources.

Rust is a prominent practical example of ownership and borrowing in a systems language.

### 5. Dependent and refinement types

**Dependent types** allow types to depend on values.

**Refinement types** restrict a type using logical predicates.

Conceptual examples:

```text
Vector<Integer, 10>
```

A vector with a statically represented length of 10.

```text
Integer where value > 0
```

A positive integer represented as an integer with an additional predicate.

Potential applications:

- Protocol correctness.
- Bounds safety.
- Mathematical software.
- Verified algorithms.
- Embedded systems.
- Security-critical software.

### 6. Gradual and advanced type systems

Important directions include:

- Gradual typing.
- Structural and nominal typing.
- Union and intersection types.
- Higher-kinded types.
- Existential and universal types.
- Row polymorphism.
- Refinement types.
- Type inference improvements.

Gradual typing allows typed and dynamically typed parts of a program to coexist, with defined rules for interaction.

### 7. Capability-oriented programming

Capability-based systems represent authority through explicit possession of capabilities rather than relying only on ambient global permissions.

Conceptually:

```text
Component A
    |
    +---- Has File Capability
    |
    +---- Has Network Capability
    |
    +---- No Database Capability
```

Benefits:

- Least-privilege design.
- Reduced ambient authority.
- Better isolation.
- More explicit security boundaries.

Capability concepts appear in secure runtimes, operating systems, distributed systems, and programming language research.

### 8. Actor-oriented and distributed programming

Modern distributed applications increasingly use:

- Isolated actors.
- Message passing.
- Supervision trees.
- Location-transparent communication.
- Event sourcing.
- Distributed state machines.
- Durable workflows.

Important challenge: Distributed systems introduce partial failure, message duplication, network partitions, and consistency requirements that local concurrency models cannot eliminate.

### 9. Data-oriented design

Data-oriented design organizes software around data layout, memory access patterns, and transformations rather than primarily around object hierarchies.

Important concepts:

- Data locality.
- Structure of Arrays (SoA).
- Array of Structures (AoS).
- Cache-aware processing.
- Batch processing.
- SIMD.
- Explicit data transformations.

It is particularly relevant to game engines, simulation, embedded systems, and high-performance computing.

### 10. Differentiable programming

Differentiable programming integrates automatic differentiation into program execution.

It allows gradients to be computed through supported computational operations.

Applications:

- Machine learning.
- Scientific computing.
- Physics simulation.
- Optimization.
- Inverse problems.
- Differentiable rendering.

Related approaches include differentiable functional programs and differentiable dataflow graphs.

### 11. Probabilistic and neurosymbolic programming

Emerging systems combine:

- Probabilistic models.
- Logical reasoning.
- Constraint solving.
- Neural computation.
- Symbolic program execution.

The goal is to combine learning from data with structured reasoning and explicit knowledge.

### 12. GPU and accelerator-oriented programming

Programming models increasingly express computation for heterogeneous hardware.

Important approaches:

- SIMD and SIMT.
- GPU kernels.
- Tensor computation.
- Parallel reductions.
- Data-parallel execution.
- Domain-specific accelerator languages.

Examples:

- CUDA.
- OpenCL.
- SYCL.
- Triton.
- OpenMP offloading.
- Metal.
- Vulkan compute.

### 13. Domain-specific languages (DSLs)

DSLs provide specialized abstractions for a particular problem domain.

Examples:

| Domain | DSL / Language |
| --- | --- |
| Database queries | SQL |
| Infrastructure | HCL |
| Hardware design | SystemVerilog |
| GPU kernels | Triton |
| Build systems | Bazel/Starlark |
| Regular patterns | Regex |
| Scientific modeling | Modelica |
| Formal verification | TLA+ |

A DSL can improve clarity and correctness by limiting the language to operations meaningful in its domain.

### 14. AI-assisted and generative programming

AI coding systems increasingly support:

- Code completion.
- Natural-language-to-code generation.
- Test generation.
- Refactoring.
- Program explanation.
- Bug detection.
- API integration.
- Code migration.
- Automated documentation.
- Agent-driven development workflows.

Emerging research directions:

- Program synthesis.
- Search-based code generation.
- Retrieval-augmented coding.
- Automated repair.
- Specification-driven generation.
- AI-assisted formal verification.
- Multi-agent software development.

**Important limitation:** Generated code is not automatically correct, secure, efficient, or compliant. It must be reviewed, tested, analyzed, and validated against explicit requirements.

### 15. Verified and proof-oriented programming

Formal methods increasingly integrate with programming languages and development workflows.

Approaches include:

- Refinement types.
- Dependent types.
- Hoare logic.
- Separation logic.
- Model checking.
- Theorem proving.
- Verified compilation.
- Proof-carrying code.
- Contract-based development.

The long-term objective is to make stronger correctness guarantees practical for more software systems.

---

## 7.21 Practical Mastery

### Exercise 1 — Implement the same problem using different paradigms

Problem: Calculate the sum of squares from 1 to N.

Implement using:

1. Imperative loop.
2. Procedural function.
3. Functional `map` and `fold`.
4. Array/vector operations.
5. Declarative SQL over a generated sequence, where supported.

Compare:

- Readability.
- State mutation.
- Memory allocation.
- Performance.
- Testability.

### Exercise 2 — Model a domain using OOP

Design a simple banking model.

Entities:

- Account.
- Customer.
- Transaction.
- Payment.
- Bank.

Practice:

- Encapsulation.
- Interfaces.
- Composition.
- Polymorphism.
- Inheritance only where appropriate.
- SOLID principles.

### Exercise 3 — Implement a functional pipeline

Input:

```text
[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

Operations:

1. Filter even values.
2. Square each value.
3. Calculate the sum.
4. Return the result without mutating the original collection.

### Exercise 4 — Build a logic program

Represent:

- People.
- Parent relationships.
- Sibling relationships.
- Ancestor relationships.

Write queries to determine:

- Parents.
- Children.
- Siblings.
- Grandparents.
- Ancestors.

### Exercise 5 — Build a concurrent program

Create a producer-consumer system.

```text
         Producer
             |
             v
           Queue
             |
             v
          Consumer
```

Investigate:

- Synchronization.
- Race conditions.
- Queue capacity.
- Backpressure.
- Shutdown behavior.
- Error propagation.

### Exercise 6 — Build a reactive pipeline

Create an event stream that:

1. Receives user input.
2. Filters invalid values.
3. Debounces rapid changes.
4. Transforms valid input.
5. Updates a result display.

### Exercise 7 — Implement a dataflow pipeline

Build a simple data-processing graph:

```text
       Input Dataset
             |
             v
        Validation
             |
             v
         Cleaning
             |
             v
       Transformation
             |
             v
        Aggregation
             |
             v
           Output
```

Identify independent nodes that could execute concurrently.

### Exercise 8 — Model constraints

Build a scheduling problem with:

- Multiple employees.
- Multiple time slots.
- Availability constraints.
- Work-hour limits.
- Conflict restrictions.

Use a constraint solver to find a valid assignment.

### Exercise 9 — Compare paradigms in a real application

Design a small payment-processing application using a combination of paradigms.

Consider:

- Procedural validation.
- OOP domain modeling.
- Functional transaction transformations.
- Concurrent request processing.
- Event-driven notifications.
- Declarative database queries.
- Reactive monitoring.

Explain why each paradigm is used.

---

## 7.22 Paradigm Mastery Checklist

- [ ] Explain imperative and declarative programming.
- [ ] Distinguish procedural from general imperative programming.
- [ ] Explain OOP and its commonly taught four principles.
- [ ] Distinguish inheritance, composition, and delegation.
- [ ] Explain static and dynamic polymorphism.
- [ ] Understand SOLID principles.
- [ ] Explain pure functions and referential transparency.
- [ ] Understand immutability and function composition.
- [ ] Explain map, filter, fold, and reduce.
- [ ] Understand functors, applicatives, and monads conceptually.
- [ ] Explain facts, rules, queries, and unification.
- [ ] Understand constraint satisfaction and logical inference.
- [ ] Distinguish concurrency, parallelism, and asynchrony.
- [ ] Understand threads, actors, CSP, and STM.
- [ ] Explain race conditions, data races, deadlocks, and starvation.
- [ ] Understand reactive streams and backpressure.
- [ ] Explain dataflow graphs and dependency-based execution.
- [ ] Understand aspect-oriented programming.
- [ ] Explain array programming and vectorization.
- [ ] Understand probabilistic programming and Bayesian inference.
- [ ] Explain event-driven and stream-processing models.
- [ ] Understand generic programming and parametric polymorphism.
- [ ] Explain metaprogramming and reflection.
- [ ] Recognize modern programming language and paradigm trends.
- [ ] Select and combine paradigms according to problem requirements.

---

## 7.23 Recall Questions

1. What is a programming paradigm?
2. What distinguishes imperative and declarative programming?
3. How does procedural programming extend imperative programming?
4. What are the four commonly taught principles of OOP?
5. What is the difference between composition and inheritance?
6. What is the diamond problem?
7. What distinguishes static and dynamic dispatch?
8. What makes a function pure?
9. What is referential transparency?
10. What is the difference between immutability and purity?
11. What are functors, applicatives, and monads?
12. How does unification work in logic programming?
13. What is backtracking?
14. How do CSP and SMT differ?
15. What distinguishes concurrency from parallelism?
16. Why is asynchronous programming not necessarily parallel?
17. What are race conditions and data races?
18. What are the differences between actors, threads, and CSP?
19. What is backpressure in reactive and stream processing?
20. How does dataflow programming expose parallelism?
21. What are join points, pointcuts, and advice?
22. What is vectorization?
23. What is broadcasting in array programming?
24. What is the difference between a prior and posterior distribution?
25. How does event-driven programming differ from reactive programming?
26. What is parametric polymorphism?
27. What is macro hygiene?
28. What are dependent and refinement types?
29. How do ownership and linear types support resource safety?
30. What is capability-oriented programming?
31. What is differentiable programming?
32. What are the advantages and risks of AI-assisted programming?
33. Why are multi-paradigm languages common?
34. How would you select a paradigm for a payment-processing, embedded, or distributed application?

--

**Key takeaway:** Programming paradigms are different ways of structuring computation. Mastery comes not from choosing one paradigm exclusively, but from understanding their assumptions, trade-offs, abstractions, and appropriate combinations.
