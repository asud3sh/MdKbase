# 11 · CONCURRENCY & PARALLELISM

Concurrency and parallelism are fundamental concepts in modern computing. They explain how multiple tasks make progress, how processors execute work simultaneously, how shared resources are coordinated, and how systems achieve scalability and performance.

Concurrency is primarily concerned with **managing multiple tasks whose execution overlaps in time**. Parallelism is concerned with **executing multiple tasks simultaneously**.

These concepts are essential in operating systems, multicore processors, distributed systems, networking, databases, embedded systems, real-time applications, and high-performance computing.

---

## 11.1 Foundations of Concurrency and Parallelism

### Concurrency

**Definition:** The ability of a system to manage multiple tasks that make progress during overlapping periods.

Tasks may execute:

- Interleaved on a single CPU core.
- Simultaneously on multiple CPU cores.
- Across multiple processors or machines.

Example:

```text
Single CPU core:

Time -------------------------------------------------->

Task A:  A1 ---- A2          A3 ---- A4
Task B:        B1 ---- B2
Task C:                    C1 ---- C2

Tasks progress through interleaved execution.
```

Concurrency does not require simultaneous execution.

### Parallelism

**Definition:** The simultaneous execution of multiple computational tasks.

Example:

```text
Multiple CPU cores:

Time -------------------------------------------------->

Core 1:  A1 ---- A2 ---- A3 ---- A4
Core 2:  B1 ---- B2 ---- B3 ---- B4
Core 3:  C1 ---- C2 ---- C3 ---- C4

Tasks execute simultaneously.
```

### Concurrency vs Parallelism

| Property | Concurrency | Parallelism |
| --- | --- | --- |
| Main concern | Managing multiple tasks | Simultaneous execution |
| Requires multiple cores | No | Usually |
| Execution | Interleaved or simultaneous | Simultaneous |
| Primary benefit | Responsiveness and structure | Performance and throughput |
| Main challenges | Coordination and shared state | Coordination, synchronization, data partitioning |
| Example | Web server handling many connections | Parallel matrix multiplication |

**Important:** A parallel program is concurrent, but a concurrent program is not necessarily parallel.

### Sequential Execution

Tasks execute one after another.

```text
Task A:  A1 ---- A2 ---- A3
Task B:                       B1 ---- B2
Task C:                                      C1 ---- C2
```

### Multitasking

The operating system manages multiple processes or threads.

Types:

- Preemptive multitasking.
- Cooperative multitasking.
- Time-sharing.
- Multiprogramming.

### Multithreading

A process contains multiple execution threads sharing its address space and resources.

### Multiprocessing

Multiple processes execute independently, potentially across multiple processor cores.

### Concurrency Abstraction Levels

| Level | Description |
| --- | --- |
| Instruction-level | Independent machine instructions overlap |
| Data-level | Same operation applied to multiple data elements |
| Task-level | Independent tasks execute concurrently |
| Thread-level | Multiple threads execute |
| Process-level | Multiple processes execute |
| Distributed-level | Tasks execute across networked machines |

### Why Concurrency Matters

- Responsive user interfaces.
- High-throughput web servers.
- Network services.
- Database transaction processing.
- Parallel scientific computing.
- Real-time control.
- Background processing.
- Efficient use of multicore processors.
- Scalable distributed applications.

**Recall:** Concurrency manages multiple tasks; parallelism executes work simultaneously.

---

## 11.2 Processes, Threads and Execution Models

### Process

A process is an executing program with its own virtual address space and operating-system-managed resources.

Processes provide isolation between applications.

### Thread

A thread is an execution sequence within a process.

Threads in the same process commonly share:

- Code.
- Global data.
- Heap.
- Open file descriptors.
- Process resources.

Each thread has its own:

- Stack.
- Registers.
- Program counter.
- Thread-local storage.
- Scheduling state.

### Process vs Thread

| Property | Process | Thread |
| --- | --- | --- |
| Address space | Usually independent | Shared within process |
| Resource ownership | Own process resources | Uses process resources |
| Creation cost | Generally higher | Generally lower |
| Communication | IPC mechanisms | Shared memory |
| Isolation | Stronger | Weaker |
| Failure impact | Often isolated | Can affect entire process |
| Context switching | May involve address-space changes | Often lighter |

### User-Level Threads

Threads managed by a runtime or user-space library.

Advantages:

- Low creation overhead.
- Fast scheduling.
- Custom scheduling policies.
- Can support very large numbers of logical tasks.

Limitations:

- Runtime must coordinate with the OS.
- Blocking operations can affect execution depending on the threading model.
- Parallelism depends on how the runtime maps tasks to kernel execution contexts.

### Kernel-Level Threads

Threads managed and scheduled by the operating system.

Advantages:

- Can execute in parallel across CPU cores.
- OS can schedule individual threads.
- Blocking one thread need not block other threads in the process.

Limitations:

- Kernel scheduling overhead.
- Context-switching cost.
- Resource consumption.

### Threading Models

**Many-to-One (N:1)**

Many user threads map to one kernel thread.

```text
User Threads:
 T1    T2    T3    T4
  \     |    |    /
   \    |    |   /
    +-----------+
    | One Kernel|
    |   Thread  |
    +-----------+
```

Characteristics:

- User-space scheduling.
- Low overhead.
- No true multicore parallelism through that single kernel thread.
- Blocking operations can block all mapped threads.

**One-to-One (1:1)**

Each user thread maps to a kernel thread.

```text
T1 -------- K1
T2 -------- K2
T3 -------- K3
T4 -------- K4
```

Characteristics:

- Supports parallel execution.
- Kernel manages scheduling.
- Higher resource overhead than purely user-managed threads.

**Many-to-Many (M:N)**

Many user-level tasks are multiplexed over multiple kernel threads.

```text
User Tasks:
 T1   T2   T3   T4   T5   T6
  \   |   /     \   |   /
   \  |  /       \  |  /
    K1             K2
```

Characteristics:

- Flexible scheduling.
- Potentially large task counts.
- Parallel execution over multiple kernel threads.
- More complex runtime implementation.

### Fibers and Coroutines

**Fiber**

- A lightweight execution context, often scheduled cooperatively in user space.

**Coroutine**

- A function or execution unit that can suspend and resume its execution.

Coroutines are useful for:

- Asynchronous I/O.
- State machines.
- Cooperative scheduling.
- Structured concurrency.

### Green Threads

Threads implemented and scheduled by a language runtime rather than directly corresponding one-to-one with operating-system threads.

Examples and related models:

- Go goroutines.
- Erlang processes.
- Java virtual threads.
- Runtime-managed lightweight tasks.

The implementation and scheduling semantics differ across languages.

### Event-Driven Execution

An event loop processes events and dispatches callbacks or resumable tasks.

```text
          +----------------+
          |   Event Queue  |
          +-------+--------+
                  |
                  v
          +----------------+
          |   Event Loop   |
          +-------+--------+
                  |
          +-------+--------+
          |       |        |
          v       v        v
        Task A  Task B   Task C
          |       |        |
          +-------+--------+
                  |
                  v
          Wait for next event
```

Useful for:

- Network servers.
- GUI applications.
- Asynchronous runtimes.
- High-concurrency I/O services.

---

## 11.3 Thread Lifecycle and Scheduling

### Thread States

A simplified thread lifecycle:

```text
        +------+
        | New  |
        +--+---+
           |
           v
        +------+
        |Ready |
        +--+---+
           |
           v
       +---------+
       | Running |
       +----+----+
            |
      +-----+------+
      |            |
      v            v
  +---------+  +-----------+
  | Waiting |  |Terminated |
  +----+----+  +-----------+
       |
       v
    +------+
    |Ready |
    +------+
```

Actual states and transitions depend on the OS and runtime.

### Thread Scheduling

The scheduler determines which runnable thread receives processor time.

Important scheduling dimensions:

- Priority.
- Fairness.
- CPU affinity.
- Workload characteristics.
- Deadline constraints.
- Resource availability.
- Interactive responsiveness.

### Preemptive Scheduling

The scheduler can interrupt a running thread and select another runnable thread.

Advantages:

- Better responsiveness.
- Supports time-sharing.
- Prevents one ordinary thread from monopolizing a CPU indefinitely.

### Cooperative Scheduling

A task voluntarily yields execution.

Advantages:

- Simpler task switching.
- Reduced scheduling complexity.
- Predictable cooperative control flow.

Limitations:

- A task that fails to yield can delay others.
- Blocking operations can stall the execution context.

### Time Slicing

A thread receives a bounded execution interval, or time slice, before the scheduler may choose another runnable thread.

### CPU Affinity

Constrains a thread or process to run on selected CPU cores.

Potential benefits:

- Improved cache locality.
- Reduced migration.
- More predictable execution.

Potential drawbacks:

- Reduced scheduling flexibility.
- Uneven CPU utilization.
- Poor affinity decisions can reduce performance.

### Work Stealing

An idle worker takes tasks from another worker's queue.

```text
Worker 1 Queue: [A, B, C, D]
Worker 2 Queue: [E]
Worker 3 Queue: []

Worker 3 steals D from Worker 1.

Worker 1 Queue: [A, B, C]
Worker 2 Queue: [E]
Worker 3 Queue: [D]
```

Used by:

- Fork-join runtimes.
- Parallel task schedulers.
- Some language runtimes.
- Parallel frameworks.

### Scheduling Policies

| Policy | Description | Typical Use |
| --- | --- | --- |
| FIFO | Execute tasks in arrival order | Simple task queues |
| Round Robin | Rotate among runnable tasks | Time-sharing |
| Priority | Prefer higher-priority tasks | OS and real-time scheduling |
| Work Stealing | Workers steal available tasks | Parallel runtimes |
| Deadline-based | Prioritize deadline requirements | Real-time systems |
| Fair Scheduling | Distribute execution fairly | General-purpose workloads |

---

## 11.4 Race Conditions and Shared-State Problems

### Shared State

Shared state is data accessible by multiple concurrent execution contexts.

Examples:

- Global variables.
- Shared objects.
- Database records.
- Shared memory.
- Device registers.
- Common counters.

### Race Condition

A race condition occurs when the correctness of a program depends on the timing or ordering of concurrent operations.

Example:

```text
Initial counter = 0

Thread A: Read counter (0)
Thread B: Read counter (0)
Thread A: Add 1
Thread B: Add 1
Thread A: Write counter (1)
Thread B: Write counter (1)

Expected result: 2
Actual result:   1
```

This is a lost-update race.

### Data Race

A data race occurs when multiple threads access the same memory location concurrently, at least one access is a write, and the accesses are not properly synchronized under the language's memory model.

A data race can cause undefined behavior in languages such as C and C++.

**Distinction:**

- Race condition is a broader correctness problem caused by execution ordering.
- Data race is a specific unsynchronized memory-access problem.

### Atomicity

An operation is atomic if it appears indivisible to other execution contexts.

Example:

```text
Non-atomic:
Read → Modify → Write

Atomic:
      [Operation]
```

### Lost Update

Two operations read the same old value and overwrite each other's updates.

### Check-Then-Act Race

A program checks a condition and later acts on it, but another thread changes the condition in between.

Example:

```text
if (resource_available) {
    use_resource();
}
```

Without synchronization, availability may change after the check.

### Time-of-Check to Time-of-Use (TOCTOU)

A security-relevant race in which a condition is checked and the resource changes before it is used.

Common examples:

- File path validation.
- Permission checks.
- Temporary file handling.
- Shared resource access.

### Reentrancy

A function is reentrant if it can be safely entered again before a previous invocation has completed.

This often requires:

- No unsafe shared mutable state.
- Local or independently managed state.
- Safe handling of external resources.
- Appropriate synchronization where sharing is unavoidable.

### Thread Safety

A component is thread-safe if it behaves correctly when accessed concurrently under its documented usage contract.

Thread safety may be achieved through:

- Immutable data.
- Locks.
- Atomic operations.
- Thread-local state.
- Message passing.

---

## 11.5 Critical Sections and Mutual Exclusion

### Critical Section

A section of code that accesses shared state or resources and must satisfy specific concurrency constraints.

### Critical-Section Requirements

1. **Mutual Exclusion:** At most one execution context enters the protected section at a time.
2. **Progress:** If no execution context is inside the critical section and contenders exist, selection of the next entrant should not be postponed indefinitely by unrelated execution contexts.
3. **Bounded Waiting:** A waiting execution context should not be bypassed indefinitely by others.

These are classical correctness requirements. Practical implementations also need to account for fairness, scheduling, and memory ordering.

### Mutex

A mutual exclusion lock that protects a critical section.

```text
lock(mutex)

    critical_section()

unlock(mutex)
```

Properties:

- Usually has ownership semantics.
- The thread that locks it is expected to unlock it.
- Contending threads may block or use adaptive spinning.
- May support priority inheritance or other policies.

### Spinlock

A lock in which a thread repeatedly checks until the lock becomes available.

```text
while (lock_is_held) {
    spin();
}
acquire_lock();
```

Advantages:

- Avoids sleeping and wake-up overhead.
- Useful for very short critical sections.

Disadvantages:

- Wastes CPU cycles while waiting.
- Poor for long waits.
- Can perform badly under oversubscription.

### Read-Write Lock

Allows:

- Multiple concurrent readers.
- A single writer with exclusive access.

```text
Readers:  R1  R2  R3
             \ | /
              LOCK
                |
              Data

Writer:       W1
```

Useful when reads greatly outnumber writes.

Trade-offs:

- More complex than mutexes.
- Writer starvation may occur in some implementations.
- Overhead can exceed benefits for short operations.

### Recursive Mutex

Allows the owning thread to acquire the same mutex multiple times, with a corresponding number of unlock operations required.

Useful in limited situations, but can hide lock-structure problems.

### Timed Mutex

Attempts to acquire a lock within a specified time limit.

### Lock Granularity

**Coarse-Grained Locking**

- One lock protects a large region or object graph.
- Simpler but may reduce concurrency.

**Fine-Grained Locking**

- Multiple locks protect smaller regions.
- Can improve concurrency.
- Increases complexity and deadlock risk.

### Lock Contention

Occurs when multiple execution contexts compete for the same lock.

High contention can cause:

- Blocking.
- Scheduling overhead.
- Cache-line bouncing.
- Reduced throughput.
- Tail-latency spikes.

### Lock Convoy

A situation where multiple threads queue behind a lock holder, and scheduling or wake-up overhead delays progress even after the lock becomes available.

---

## 11.6 Semaphores, Monitors and Condition Variables

### Semaphore

A synchronization primitive represented by a counter.

Operations:

- `wait()` / P: decrement when possible; otherwise block.
- `signal()` / V: increment and potentially wake a waiter.

### Binary Semaphore

A semaphore whose value is restricted to zero or one.

Can coordinate access or signaling, but does not necessarily provide mutex ownership semantics.

### Counting Semaphore

Controls access to a resource pool containing a limited number of identical resources.

Example: connection pool with five available connections.

```text
Semaphore count = 5

Task A acquires: count = 4
Task B acquires: count = 3
Task C acquires: count = 2
Task D releases: count = 3
```

### Mutex vs Semaphore

| Property | Mutex | Semaphore |
| --- | --- | --- |
| Main purpose | Mutual exclusion | Resource counting or signaling |
| Ownership | Usually owned by locking thread | Generally no owner |
| Counter | Binary state | Integer count |
| Typical use | Protect shared data | Limit concurrent access |
| Release | Owner normally releases | A different context may signal |

### Condition Variable

Allows threads to wait until a condition becomes true.

Typical pattern:

```text
lock(mutex)

while (!condition) {
    wait(condition_variable, mutex)
}

use_shared_state()

unlock(mutex)
```

The wait operation atomically releases the mutex while sleeping and reacquires it before returning.

**Why use a loop?**

- Spurious wake-ups may occur.
- Another thread may consume the condition before the awakened thread proceeds.
- The condition must be checked again while holding the lock.

### Monitor

A high-level synchronization construct that combines:

- Shared state.
- Mutual exclusion.
- Operations on that state.
- Condition variables or equivalent waiting mechanisms.

### Barrier

A synchronization point where participants wait until all required participants arrive.

```text
Thread A ---- Work A ----+
                         |
Thread B ---- Work B ----+---- Barrier ---- Continue
                         |
Thread C ---- Work C ----+
```

Useful in iterative parallel algorithms.

### Latch

A synchronization primitive that allows threads to wait until a counter reaches zero.

Unlike a reusable barrier, a basic latch is generally one-shot.

### Semaphore, Mutex, Monitor and Barrier

| Primitive | Main Purpose |
| --- | --- |
| Mutex | Protect critical sections |
| Semaphore | Resource counting and signaling |
| Condition Variable | Wait for a condition |
| Monitor | Encapsulate synchronized state |
| Barrier | Synchronize phases |
| Latch | Wait for a fixed set of events |

---

## 11.7 Deadlocks, Livelocks and Starvation

### Deadlock

A state where a group of execution contexts cannot progress because each waits for a resource or event that another member of the group must provide.

### Four Necessary Conditions

All four Coffman conditions must hold for a classical resource deadlock:

1. **Mutual Exclusion:** At least one resource is non-shareable.
2. **Hold and Wait:** A process holds resources while waiting for others.
3. **No Preemption:** Resources cannot be forcibly taken away.
4. **Circular Wait:** A circular dependency exists among waiting processes.

### Deadlock Example

```text
Thread A:
    Holds Resource 1
    Waits for Resource 2

Thread B:
    Holds Resource 2
    Waits for Resource 1

        +---------+
        | Thread A|
        +----+----+
             |
       waits for R2
             |
             v
        +---------+
        | Thread B|
        +----+----+
             |
       waits for R1
             |
             +------> Thread A
```

### Deadlock Handling

**Prevention**

- Design the system so at least one necessary condition cannot hold.

Examples:

- Enforce a global resource acquisition order.
- Avoid holding one lock while requesting another.
- Use non-blocking acquisition where appropriate.

**Avoidance**

- Grant requests only when the resulting state remains safe.

**Detection**

- Identify cycles or resource-allocation dependencies.

**Recovery**

- Abort selected operations.
- Release resources.
- Roll back transactions.
- Restart affected tasks.

### Banker's Algorithm

A deadlock-avoidance algorithm that checks whether resource allocation leaves the system in a safe state.

Important structures:

- Available resources.
- Maximum demand.
- Current allocation.
- Remaining need.

$Need = Max - Allocation$

A state is safe if there exists an ordering in which every process can obtain its remaining required resources, finish, and release its resources.

### Wait-For Graph

A directed graph representing which process waits for another process.

For a single-instance resource model, a cycle indicates deadlock.

For multiple resource instances, a cycle alone is not always sufficient to prove deadlock.

### Livelock

Threads remain active but repeatedly react to one another without making useful progress.

Example:

- Two threads repeatedly release and retry resources in response to each other.

### Starvation

A thread waits indefinitely because other threads continually receive resources or execution opportunities.

Possible causes:

- Unfair scheduling.
- Priority imbalance.
- Lock acquisition policies.
- Continuous resource contention.

### Priority Inversion

A high-priority task is blocked by a lower-priority task holding a required resource.

A medium-priority task may prevent the lower-priority task from running and releasing that resource.

Mitigations:

- Priority inheritance.
- Priority ceiling protocols.
- Short critical sections.
- Careful lock design.

### Comparison

| Problem | Main Characteristic |
| --- | --- |
| Deadlock | Tasks cannot progress |
| Livelock | Tasks execute but make no useful progress |
| Starvation | A task is indefinitely denied resources |
| Priority Inversion | High-priority task waits on lower-priority work |

---

## 11.8 Inter-Process Communication (IPC)

IPC allows processes or independent execution contexts to exchange information and coordinate work.

### IPC Mechanisms

| Mechanism | Characteristics | Typical Use |
| --- | --- | --- |
| Anonymous Pipe | Usually unidirectional byte stream | Parent-child communication |
| Named Pipe (FIFO) | Named byte stream | Unrelated local processes |
| Message Queue | Structured messages | Asynchronous communication |
| Shared Memory | Shared memory region | High-throughput local communication |
| Socket | Local or network communication | Client-server systems |
| Signal | Asynchronous notification | Event handling |
| Semaphore | Synchronization | Resource coordination |
| Memory-Mapped File | Shared file-backed memory | Data sharing and persistence |

### Pipes

A pipe transfers bytes between connected processes.

```text
Process A
    |
    v
  Pipe
    |
    v
Process B
```

Characteristics:

- Commonly used in Unix pipelines.
- Often unidirectional.
- Requires coordination of readers and writers.
- Data is treated as a byte stream.

### Named Pipes

A FIFO has a filesystem-visible name and can connect unrelated local processes.

### Message Queues

Processes send and receive discrete messages.

Advantages:

- Message boundaries are preserved.
- Supports asynchronous communication.
- Can decouple sender and receiver.

Considerations:

- Queue limits.
- Message ordering.
- Serialization.
- Failure handling.

### Shared Memory

Multiple processes map the same memory region.

Advantages:

- High throughput.
- Avoids repeated message copying in suitable designs.
- Useful for large data transfers.

Challenges:

- Synchronization.
- Memory ownership.
- Buffer lifecycle.
- Cache coherence.
- Access control.

### Unix Domain Sockets

Provide local inter-process communication through a socket interface.

Useful for:

- Local services.
- Daemons.
- Database clients.
- Service management.

### Network Sockets

Enable communication between processes over a network.

Common types:

- TCP stream sockets.
- UDP datagram sockets.
- Raw sockets, subject to platform privileges and restrictions.

### IPC Selection

Choose based on:

- Data volume.
- Latency.
- Process boundaries.
- Reliability.
- Message semantics.
- Local versus remote communication.
- Security requirements.
- Backpressure requirements.

---

## 11.9 Memory Models and Memory Ordering

Modern processors and compilers may reorder operations when the language and hardware memory models permit it.

Concurrent software needs explicit rules for visibility and ordering.

### Memory Model

Defines the guarantees governing how memory operations appear to different threads.

A memory model specifies:

- Ordering constraints.
- Atomicity.
- Visibility.
- Synchronization.
- Permitted compiler and hardware reordering.

### Compiler and CPU Reordering

A compiler may transform operations while preserving single-threaded observable behavior.

A CPU may execute independent operations out of order and make their effects visible under architecture-specific rules.

These optimizations can affect concurrent programs unless synchronization establishes the required ordering.

### Happens-Before Relationship

A relation that establishes ordering between operations.

If operation A happens-before operation B, the memory model guarantees the required visibility and ordering from A to B.

Common sources:

- Mutex unlock followed by a successful lock of the same mutex.
- Release operation observed by an acquire operation.
- Thread creation and joining rules.
- Language-defined synchronization primitives.

### Sequential Consistency

A strong model in which operations appear to execute in a single global order consistent with each thread's program order.

It is intuitive but may constrain optimization and performance.

### Relaxed Memory Ordering

Allows more reordering and requires programmers to establish only the necessary synchronization.

### Acquire and Release Semantics

**Release**

- Publishes prior writes to an appropriate synchronization relationship.

**Acquire**

- Ensures subsequent reads and writes observe operations published through the corresponding synchronization relationship.

Conceptual example:

```text
Producer Thread:

write(data)
store(flag = 1, release)


Consumer Thread:

if load(flag, acquire) == 1:
    read(data)
```

If the acquire operation observes the release publication, the consumer can safely observe the prior data write under the relevant language memory model.

### Memory Barriers / Fences

Operations that constrain the ordering of memory accesses.

Types and guarantees vary by architecture and programming language.

### Atomic Operations

Operations that appear indivisible with respect to concurrent access.

Examples:

- Atomic load.
- Atomic store.
- Atomic exchange.
- Compare-and-swap.
- Fetch-and-add.
- Atomic increment.

### Compare-and-Swap (CAS)

An atomic operation that compares a memory location with an expected value and updates it only if the comparison succeeds.

Conceptually:

```text
CAS(location, expected, desired)

if location == expected:
    location = desired
    return success
else:
    return failure
```

Used in:

- Lock-free algorithms.
- Concurrent counters.
- Atomic state transitions.
- Non-blocking data structures.

### ABA Problem

A CAS operation may observe a value that changed from A to B and back to A.

The value appears unchanged, even though the underlying state has changed.

Mitigations:

- Version counters.
- Tagged pointers.
- Hazard pointers.
- Epoch-based reclamation.
- Appropriate ownership models.

### Language Memory Models

Examples:

- C and C++ memory models.
- Java Memory Model.
- Rust atomic and synchronization semantics.
- Go memory model.
- .NET memory model.

The details differ. Correct concurrent code must follow the memory model of its implementation language.

---

## 11.10 Lock-Free and Wait-Free Programming

Non-blocking algorithms aim to make progress without relying on conventional blocking locks.

### Blocking Algorithms

A thread may wait for another thread to release a lock or resource.

### Lock-Free Algorithms

A system is lock-free if, under its progress guarantees, some thread always makes progress in a finite number of steps, even if individual threads may starve.

### Wait-Free Algorithms

A system is wait-free if every participating operation completes within a bounded number of its own steps.

### Obstruction-Free Algorithms

An operation completes if it eventually executes in isolation without interference from other operations.

### Progress Guarantees

| Guarantee | Meaning |
| --- | --- |
| Blocking | Progress may depend on another thread releasing a resource |
| Obstruction-free | Progress when executing alone |
| Lock-free | System-wide progress |
| Wait-free | Per-operation bounded progress |

### Lock-Free Stack

A conceptual stack can use an atomic pointer to its head.

```text
Initial:

HEAD
 |
 v
[A] -> [B] -> [C] -> NULL

Push [X]:

HEAD
 |
 v
[X] -> [A] -> [B] -> [C] -> NULL
```

A CAS operation attempts to update the head.

### Memory Reclamation

Removing a node from a concurrent structure does not automatically make it safe to free the node.

Other threads may still hold references.

Techniques:

- Hazard pointers.
- Epoch-based reclamation.
- Read-copy-update (RCU).
- Reference counting.
- Garbage collection.

### Hazard Pointers

Threads publish pointers to objects they may access. Reclamation is delayed until no hazard pointer protects an object.

### Epoch-Based Reclamation

Objects are reclaimed only after all threads have passed through a safe epoch boundary.

### RCU — Read-Copy-Update

A synchronization technique optimized for read-heavy workloads.

Typical pattern:

1. Readers access data with minimal synchronization.
2. Writers create or update a copy.
3. Writers publish the new version.
4. Old versions are reclaimed after a grace period.

Common in operating-system kernels and read-heavy systems.

### Trade-offs

Lock-free programming can improve progress guarantees, but it is not automatically faster.

Challenges:

- Memory reclamation.
- ABA.
- Cache contention.
- Complex correctness reasoning.
- Debugging difficulty.
- Starvation of individual threads.

---

## 11.11 Parallel Programming Models

Parallel programming divides work among multiple execution units.

### Data Parallelism

The same operation is applied to different parts of a dataset.

Example:

```text
Input: [1, 2, 3, 4, 5, 6, 7, 8]

Worker 1: [1, 2]
Worker 2: [3, 4]
Worker 3: [5, 6]
Worker 4: [7, 8]

Each worker applies the same operation.
```

### Task Parallelism

Different tasks execute concurrently.

Example:

```text
Task A: Read input
Task B: Process data
Task C: Write output
```

### Pipeline Parallelism

Work is divided into sequential stages, with different items processed in different stages simultaneously.

```text
Input
  |
  v
+--------+
| Stage 1|  Read
+---+----+
    |
    v
+--------+
| Stage 2|  Transform
+---+----+
    |
    v
+--------+
| Stage 3|  Validate
+---+----+
    |
    v
+--------+
| Stage 4|  Write
+---+----+
    |
    v
 Output
```

### Divide and Conquer

A problem is divided into smaller subproblems, solved independently, and combined.

Example:

- Parallel merge sort.
- Parallel tree traversal.
- Parallel matrix multiplication.

### Fork-Join Model

A task forks parallel subtasks and later joins their results.

```text
              Main Task
                  |
               Fork
             /  |  \
            v   v   v
           A    B    C
            \   |   /
               Join
                 |
                 v
             Main Task
```

### MapReduce

A programming model for processing large datasets.

**Map**

- Transforms input records into intermediate key-value pairs.

**Shuffle**

- Groups values by key.

**Reduce**

- Aggregates values for each key.

```text
Input Data
    |
    v
   MAP
    |
    v
Intermediate Key-Value Pairs
    |
    v
  SHUFFLE
    |
    v
Grouped Values
    |
    v
  REDUCE
    |
    v
Final Results
```

### Bulk Synchronous Parallel (BSP)

A model in which computation proceeds through supersteps:

1. Local computation.
2. Communication.
3. Synchronization barrier.

Useful for graph algorithms and distributed parallel computation.

### Parallel Programming Model Comparison

| Model | Main Idea | Typical Workloads |
| --- | --- | --- |
| Data Parallel | Same operation over partitions | Arrays, tensors |
| Task Parallel | Different tasks execute concurrently | Services, applications |
| Pipeline | Work flows through stages | Media processing |
| Fork-Join | Spawn tasks and combine results | Sorting, recursive algorithms |
| MapReduce | Map, group, reduce | Large-scale data |
| BSP | Compute, communicate, synchronize | Graph processing |

---

## 11.12 Parallel Algorithms and Decomposition

### Problem Decomposition

A parallel algorithm divides a problem into independent or partially independent units.

Common strategies:

- Data decomposition.
- Functional decomposition.
- Recursive decomposition.
- Domain decomposition.
- Pipeline decomposition.

### Task Granularity

The size of work assigned to an individual task.

**Fine-Grained Tasks**

- Small tasks.
- More scheduling and coordination overhead.
- Greater flexibility.

**Coarse-Grained Tasks**

- Larger tasks.
- Less scheduling overhead.
- Potentially lower load balance.

### Load Balancing

Distributes work so processing units remain effectively utilized.

**Static Load Balancing**

- Work assigned before execution.

**Dynamic Load Balancing**

- Work assigned or redistributed during execution.

### Load Imbalance

Occurs when some workers finish much earlier than others.

Consequences:

- Idle processors.
- Reduced throughput.
- Longer completion time.

### Granularity vs Overhead

A parallel task should perform enough useful work to justify:

- Task creation.
- Scheduling.
- Synchronization.
- Communication.
- Data movement.

### Work and Span

**Work (T₁)**

- Total amount of computation performed by a program.

**Span (T∞)**

- Length of the longest dependency chain, assuming unlimited processors.

A lower bound on execution time using \(P\) processors is:

$$
T_P \geq \max\left(\frac{T_1}{P}, T_\infty\right)
$$

This highlights two limitations:

- Total work.
- Critical-path dependencies.

### Parallelism

$$
Parallelism = \frac{T_1}{T_\infty}
$$

This estimates the average available parallelism of an algorithm.

### Example: Parallel Sum

Sequential:

$$
S = \sum_{i=1}^{n} x_i
$$

Parallel reduction:

```text
             x1 x2 x3 x4 x5 x6 x7 x8
              \ /   \ /   \ /   \ /
               +     +     +     +
                \   /       \   /
                  +           +
                   \         /
                        +
                        |
                        S
```

A tree reduction can reduce the dependency depth from \(O(n)\) to \(O(\log n)\), assuming sufficient parallel resources.

---

## 11.13 Parallel Performance and Scalability

### Speedup

Measures how much faster a parallel implementation executes compared with a sequential implementation.

$$
Speedup(P) = \frac{T_1}{T_P}
$$

Where:

- $($T_1)$: Sequential execution time.
- $(T_P)$: Execution time using $(P)$ processors.

### Linear Speedup

$$
Speedup(P)=P
$$

An idealized case in which performance improves proportionally to processor count.

### Superlinear Speedup

Occurs when measured speedup exceeds the processor count.

Possible reasons:

- Better cache utilization.
- Reduced memory pressure.
- Algorithmic differences.
- Measurement effects.

It does not mean processors perform more than their physical computational capacity.

### Sublinear Speedup

Occurs when speedup is lower than the number of processors.

Common causes:

- Serial work.
- Synchronization overhead.
- Communication overhead.
- Load imbalance.
- Memory contention.
- Resource sharing.

### Efficiency

$Efficiency(P)=\frac{Speedup(P)}{P}$

### Amdahl's Law

Models speedup when a fraction of a workload remains serial.

$Speedup(P)=\frac{1}{S+\frac{1-S}{P}}$

Where:

- $(S)$: Serial fraction.
- $(P)$: Number of processors.

As $(P)$ increases, the serial portion limits total speedup.

### Gustafson's Law

Models scaling by increasing the problem size as more processors become available.

$Speedup(P)=P-S(P-1)$

Where:

- $(S)$: Serial fraction of execution time on the parallel system.
- $(P)$: Number of processors.

### Strong Scaling

Keep the total problem size fixed while increasing processor count.

Question: How much faster can the same problem execute?

### Weak Scaling

Increase problem size proportionally with processor count.

Question: Can execution time remain approximately constant as the system grows?

### Scaling Comparison

| Concept | Problem Size | Main Goal |
| --- | --- | --- |
| Strong Scaling | Fixed | Reduce execution time |
| Weak Scaling | Grows with processors | Maintain execution time |
| Amdahl's Law | Fixed-workload model | Understand serial limits |
| Gustafson's Law | Scaled-workload model | Understand larger workloads |

### Parallel Overhead

Sources include:

- Task creation.
- Thread scheduling.
- Synchronization.
- Communication.
- Data copying.
- Cache coherence.
- Memory allocation.
- Load balancing.

### Cost-Optimality

A parallel algorithm is cost-optimal when its total processor-time cost is within a constant factor of the best sequential work for the problem.

Conceptually:

$$P \times T_P = O(T_1)$$

### Scalability Factors

- Problem decomposition.
- Parallel fraction.
- Memory bandwidth.
- Interconnect bandwidth.
- Communication latency.
- Synchronization frequency.
- Task granularity.
- Data locality.
- Processor count.
- Software runtime overhead.

---

## 11.14 CPU-Level Parallelism

Modern CPUs exploit several forms of parallelism internally.

### Instruction-Level Parallelism (ILP)

Multiple independent instructions are executed or overlapped.

Techniques:

- Pipelining.
- Superscalar execution.
- Out-of-order execution.
- Register renaming.
- Speculative execution.

### Data-Level Parallelism (DLP)

One instruction processes multiple data elements.

Technologies:

- SIMD.
- Vector instructions.
- GPU execution.
- Vector processors.

### Thread-Level Parallelism (TLP)

Multiple independent threads execute on different cores or hardware contexts.

### Simultaneous Multithreading (SMT)

Allows multiple hardware threads to share resources within one physical core.

Benefits:

- Better utilization when one thread stalls.
- Improved throughput for suitable workloads.

Trade-offs:

- Resource contention.
- Shared caches and execution units.
- Variable per-thread performance.

### Hyper-Threading

Intel's branding for certain SMT implementations.

### Out-of-Order Execution

Allows independent instructions to execute when their operands and resources are available, rather than strictly following instruction order.

### Speculative Execution

Executes predicted paths before control-flow outcomes are confirmed.

### Parallelism Comparison

| Type | Parallelized Unit |
| --- | --- |
| ILP | Instructions |
| DLP | Data elements |
| TLP | Threads |
| Process-level | Processes |
| Distributed-level | Nodes or machines |

---

## 11.15 Asynchronous Programming and Event Loops

Asynchronous programming enables an operation to suspend while waiting for an event or external resource, allowing other work to proceed.

### Synchronous Execution

An operation completes before the caller continues.

```text
Request
   |
   v
Wait for result
   |
   v
Continue
```

### Asynchronous Execution

The caller can initiate an operation and continue with other work before the result is available.

```text
Start Operation
      |
      v
Register Completion
      |
      v
Do Other Work
      |
      v
Receive Completion
      |
      v
Continue Result Processing
```

### Blocking I/O

A thread waits until an I/O operation completes.

### Non-Blocking I/O

An operation returns without waiting for the requested operation to complete.

The caller may retry, poll, or wait for readiness or completion notification.

### Asynchronous I/O

The system or runtime manages an operation and notifies the application when it completes or reaches a relevant state.

### Readiness vs Completion

**Readiness-Based I/O**

- Notifies that an operation can likely proceed without blocking.
- The application performs the operation.

Examples:

- `epoll`.
- `kqueue`.
- `poll`.

**Completion-Based I/O**

- Notifies that an initiated operation has completed.

Examples:

- Windows I/O Completion Ports.
- Certain asynchronous storage interfaces.
- `io_uring` completion queues.

### Event Loop

A loop that waits for and dispatches events.

```text
+---------------------+
| Register Operations |
+----------+----------+
           |
           v
+---------------------+
| Wait for Events     |
+----------+----------+
           |
           v
+---------------------+
| Dispatch Handlers   |
+----------+----------+
           |
           v
+---------------------+
| Process Completions |
+----------+----------+
           |
           +---------> Repeat
```

### Callback-Based Programming

A callback is a function invoked when an event or operation completes.

Challenges:

- Nested callbacks.
- Error propagation.
- Complex control flow.
- Resource cleanup.
- Cancellation.

### Futures and Promises

Represent a value that may become available in the future.

- Future: A handle to a result that may not yet exist.
- Promise: An object or mechanism used to complete a future.

### Async / Await

Language constructs that make asynchronous control flow easier to express.

Conceptually:

```text
result = await asynchronous_operation()
process(result)
```

The `await` operation suspends the current asynchronous task rather than necessarily blocking the underlying OS thread.

### Cancellation

Allows an asynchronous operation or task to be stopped or abandoned.

Important concerns:

- Cooperative cancellation.
- Resource cleanup.
- Partial completion.
- Cancellation safety.
- Timeouts.

### Backpressure

A mechanism for preventing producers from overwhelming consumers.

Examples:

- Bounded queues.
- Flow control.
- Demand signaling.
- Rate limiting.
- Reactive streams.

### Structured Concurrency

Organizes concurrent tasks into explicit parent-child scopes.

Principles:

- Child tasks have bounded lifetimes.
- Parent tasks coordinate completion.
- Errors propagate through defined relationships.
- Cancellation can be coordinated.
- Resource ownership is clearer.

### Asynchronous vs Multithreaded Programming

| Property | Asynchronous | Multithreaded |
| --- | --- | --- |
| Main goal | Avoid blocking while waiting | Execute multiple threads |
| Parallel execution | Not required | Possible |
| Thread count | Can use few threads | Usually multiple threads |
| Best fit | I/O-bound workloads | CPU-bound and mixed workloads |
| Main complexity | Lifecycle and cancellation | Synchronization and shared state |

Asynchronous programming and multithreading can be combined.

---

## 11.16 Concurrency in Programming Languages

Different languages provide different abstractions and guarantees for concurrent programming.

### C

Common mechanisms:

- POSIX threads.
- C11 threads.
- C11 atomics.
- Mutexes.
- Condition variables.
- Semaphores through platform APIs.

Key concerns:

- Data races.
- Undefined behavior.
- Memory ordering.
- Manual resource management.

### C++

Common mechanisms:

- `std::thread`.
- `std::jthread`.
- `std::mutex`.
- `std::shared_mutex`.
- `std::condition_variable`.
- `std::atomic`.
- Futures and promises.
- Parallel algorithms.

Modern C++ also supports stop tokens and cooperative cancellation through relevant facilities.

### Rust

Concurrency features:

- Threads.
- Channels.
- Mutexes.
- Read-write locks.
- Atomics.
- Async runtimes.
- Ownership and borrowing.

Rust's type system helps prevent many data races in safe code.

Important concepts:

- `Send`.
- `Sync`.
- Ownership.
- Borrowing.
- Interior mutability.
- `Arc`.
- `Mutex`.
- `RwLock`.

Unsafe code and external interfaces still require careful reasoning.

### Python

Common mechanisms:

- `threading`.
- `multiprocessing`.
- `asyncio`.
- `concurrent.futures`.
- Queue-based communication.

The traditional CPython Global Interpreter Lock (GIL) has historically limited parallel execution of Python bytecode within one interpreter in conventional builds.

Modern Python versions also provide optional free-threaded builds. Their availability, compatibility, and performance characteristics depend on the Python version and extensions being used.

### Java

Common mechanisms:

- `Thread`.
- Executors.
- Fork/Join framework.
- Concurrent collections.
- Locks.
- Atomics.
- CompletableFuture.
- Virtual threads.

The Java Memory Model defines visibility and ordering guarantees.

### Go

Concurrency features:

- Goroutines.
- Channels.
- Select.
- Mutexes.
- Atomic operations.
- Context-based cancellation.

Go emphasizes lightweight concurrent tasks and communication through channels, while shared memory and locks remain available.

### JavaScript and TypeScript

Common mechanisms:

- Event loop.
- Promises.
- Async/await.
- Web Workers.
- Worker Threads in Node.js.
- SharedArrayBuffer and Atomics where supported.

A typical JavaScript execution context runs a single main thread, while worker mechanisms allow additional execution contexts.

### Erlang and Elixir

Features:

- Lightweight processes.
- Message passing.
- Actor model.
- Supervision trees.
- Fault isolation.

### Language Comparison

| Language | Common Concurrency Model |
| --- | --- |
| C | Threads and atomics |
| C++ | Threads, futures, atomics, parallel algorithms |
| Rust | Ownership-based threads and async |
| Python | Threads, processes, async |
| Java | Threads, executors, virtual threads |
| Go | Goroutines and channels |
| JavaScript | Event loop and workers |
| Erlang / Elixir | Actor-style processes and message passing |

---

## 11.17 Concurrency Frameworks and Runtimes

### POSIX Threads (Pthreads)

A standard threading API widely used on Unix-like systems.

Features:

- Thread creation and joining.
- Mutexes.
- Condition variables.
- Read-write locks.
- Thread attributes.
- Thread-specific data.

### OpenMP

An API for shared-memory parallel programming.

Features:

- Compiler directives.
- Parallel regions.
- Work sharing.
- Reductions.
- Synchronization.
- Task parallelism.

Commonly used in scientific computing and numerical applications.

### MPI — Message Passing Interface

A standard programming model and API for communication among processes, especially in distributed-memory systems.

Features:

- Point-to-point communication.
- Collective communication.
- Broadcast.
- Scatter and gather.
- Reduction.
- Communicators.

### Intel oneAPI and TBB

Libraries and toolchains for parallel programming across CPU and accelerator environments.

oneTBB provides:

- Task-based parallelism.
- Concurrent containers.
- Parallel algorithms.
- Work-stealing task scheduling.

### CUDA

NVIDIA's parallel computing platform and programming model.

Key concepts:

- Kernels.
- Threads.
- Thread blocks.
- Grids.
- Warps.
- Shared memory.
- Streams.
- Synchronization.

### OpenCL

A cross-platform framework for heterogeneous parallel computing.

Targets may include:

- CPUs.
- GPUs.
- DSPs.
- Other accelerators.

### SYCL

A C++-based programming model for heterogeneous computing.

### Rayon

A Rust data-parallelism library providing parallel iterators and work-stealing execution.

### Tokio

An asynchronous Rust runtime providing:

- Task scheduling.
- Async I/O.
- Timers.
- Synchronization primitives.
- Networking support.

### Go Runtime

Manages:

- Goroutine scheduling.
- Stack growth.
- Network polling.
- Garbage collection.
- Runtime coordination.

### Framework Comparison

| Framework | Main Model | Common Domain |
| --- | --- | --- |
| Pthreads | OS threads | Systems programming |
| OpenMP | Shared-memory parallelism | HPC |
| MPI | Message passing | Clusters |
| TBB / oneTBB | Task parallelism | CPU parallel workloads |
| CUDA | GPU parallelism | NVIDIA accelerators |
| OpenCL | Heterogeneous parallelism | Cross-platform accelerators |
| SYCL | C++ heterogeneous parallelism | Accelerators |
| Rayon | Data parallelism | Rust |
| Tokio | Async tasks | Rust networking |
| Go Runtime | Goroutines | Concurrent services |

---

## 11.18 Distributed Concurrency and Parallelism

Concurrency extends beyond one computer to systems containing multiple networked machines.

### Distributed Execution

Tasks execute across multiple independent nodes.

```text
              +------------------+
              | Coordinator      |
              +--------+---------+
                       |
             +---------+---------+
             |         |         |
             v         v         v
          +------+  +------+  +------+
          |Node 1|  |Node 2|  |Node 3|
          +------+  +------+  +------+
             |         |         |
             +---------+---------+
                       |
                       v
                 Aggregated Result
```

### Message Passing

Processes exchange data through network messages rather than directly accessing shared memory.

### Actor Model

An actor:

- Owns private state.
- Receives messages.
- Processes messages sequentially within its actor semantics.
- Sends messages to other actors.
- May create additional actors.

### Distributed Task Scheduling

A coordinator or distributed scheduler assigns tasks to available workers.

Challenges:

- Network latency.
- Node failures.
- Duplicate execution.
- Task retries.
- Load balancing.
- Data locality.
- Partial results.
- Coordination overhead.

### Distributed Locks

Coordinate access to shared resources across machines.

Challenges:

- Network partitions.
- Lease expiration.
- Clock uncertainty.
- Failure detection.
- Split-brain behavior.

A distributed lock requires a carefully defined failure and fencing model; a simple timeout alone does not guarantee safe ownership.

### Distributed Barriers

All participating nodes wait until the required participants reach a synchronization point.

### Distributed Reduction

Combines results from multiple nodes.

Examples:

- Global sum.
- Average.
- Minimum and maximum.
- Model parameter aggregation.

### Fault Tolerance

Distributed parallel systems must handle:

- Worker crashes.
- Network failures.
- Lost messages.
- Duplicate messages.
- Delayed responses.
- Partial completion.

### Idempotency

An operation is idempotent if repeating it produces the same intended result as performing it once.

Idempotency is useful for safe retries in distributed task execution.

### Exactly-Once Processing

Exactly-once behavior is generally an end-to-end application property built from mechanisms such as:

- Durable state.
- Deduplication.
- Transactional processing.
- Idempotent operations.
- Consistent offset management.

It should not be assumed merely because a messaging system advertises exactly-once delivery or processing semantics.

---

## 11.19 Concurrency in Databases and Transaction Processing

Databases use concurrency control to allow multiple transactions to execute safely.

### Transaction

A transaction is a logical unit of database work.

### ACID Properties

| Property | Meaning |
| --- | --- |
| Atomicity | All-or-nothing behavior |
| Consistency | Preserves database invariants |
| Isolation | Controls interaction among concurrent transactions |
| Durability | Committed changes survive failures under the system's guarantees |

### Transaction Isolation

Controls the anomalies that concurrent transactions may observe.

Common isolation levels:

- Read Uncommitted.
- Read Committed.
- Repeatable Read.
- Serializable.

Actual semantics vary by database implementation.

### Concurrency Anomalies

**Dirty Read**

- A transaction reads uncommitted data from another transaction.

**Non-Repeatable Read**

- Re-reading a row returns a different value because another transaction committed an update.

**Phantom Read**

- Repeating a predicate query returns a different set of rows due to concurrent changes.

**Lost Update**

- One transaction overwrites another transaction's update.

### Lock-Based Concurrency Control

Databases use locks to protect rows, tables, pages, or other resources.

Common lock modes:

- Shared lock.
- Exclusive lock.
- Intent lock.
- Update lock.

### Two-Phase Locking (2PL)

A transaction has two phases:

1. Growing phase: acquire locks.
2. Shrinking phase: release locks.

Strict two-phase locking retains exclusive locks until commit or rollback.

### Optimistic Concurrency Control

Assumes conflicts are relatively uncommon.

Typical stages:

1. Read.
2. Compute.
3. Validate.
4. Commit or abort.

### Multi-Version Concurrency Control (MVCC)

Maintains multiple versions of data so readers and writers can often proceed with reduced blocking.

Benefits:

- Consistent snapshots.
- Improved read concurrency.
- Reduced reader-writer blocking.

Trade-offs:

- Version storage.
- Vacuuming or garbage collection.
- Transaction visibility complexity.
- Long-running transaction effects.

### Serializable Snapshot Isolation

An approach that provides serializable transaction behavior while allowing snapshot-based concurrency, using conflict detection and transaction aborts where necessary.

### Database Deadlocks

Transactions may acquire locks in conflicting orders.

The database detects or prevents deadlocks by:

- Building wait relationships.
- Choosing a victim transaction.
- Rolling back and retrying.

### Connection Pools

Maintain a bounded collection of reusable database connections.

Benefits:

- Reduced connection setup cost.
- Controlled database concurrency.
- Resource management.

A pool that is too small can limit throughput; one that is too large can overwhelm the database.

---

## 11.20 Real-Time Concurrency

Real-time systems are judged not only by the correctness of their results but also by whether those results are produced within required timing constraints.

### Real-Time Task

A task with timing requirements.

Attributes:

- Release time.
- Execution time.
- Deadline.
- Period.
- Priority.
- Response time.

### Hard Real-Time

A missed deadline constitutes system failure under the specified requirements.

Examples:

- Safety-critical control.
- Certain flight-control functions.
- Critical medical devices.

### Soft Real-Time

A missed deadline reduces quality or performance but does not necessarily constitute catastrophic failure.

Examples:

- Multimedia streaming.
- Interactive media.
- Some communication services.

### Firm Real-Time

A result delivered after its deadline has little or no value, but occasional deadline misses may be tolerated.

### Scheduling Algorithms

**Rate Monotonic Scheduling (RMS)**

- Fixed-priority scheduling.
- Shorter-period tasks receive higher priority.

**Earliest Deadline First (EDF)**

- Dynamic-priority scheduling.
- The task with the nearest absolute deadline receives priority.

**Least Laxity First (LLF)**

- Prioritizes the task with the least remaining slack time.

### Response Time

A simplified response-time model:

$$
R = C + B + I
$$

Where:

- $(C)$: Execution time.
- $(B)$: Blocking time.
- $(I)$: Interference from other tasks.

Real-time analysis requires accounting for scheduling, preemption, interrupts, resource access, and platform-specific timing behavior.

### Jitter

Variation in the timing of task execution or event arrival.

Low jitter is important in:

- Motor control.
- Industrial automation.
- Audio processing.
- Communication systems.

### Priority Inversion

A high-priority task may be delayed by a lower-priority task holding a required resource.

Mitigations:

- Priority inheritance.
- Priority ceiling.
- Bounded critical sections.
- Appropriate resource protocols.

### Interrupt Latency

Time between an interrupt event and the start of its handler.

### Context-Switch Latency

Time required to switch execution from one task to another.

### Worst-Case Execution Time (WCET)

An upper bound on the execution time of a task under specified assumptions.

WCET analysis is essential for hard real-time scheduling and system assurance.

---

## 11.21 GPU and Accelerator Parallelism

Accelerators provide specialized execution models for parallel workloads.

### GPU Parallelism

GPUs execute large numbers of lightweight threads or work-items.

### SIMT

Single Instruction, Multiple Threads.

Groups of threads execute related instructions over different data elements.

### Warp / Wavefront

A hardware execution group.

The terminology and width vary by GPU architecture.

### Thread Blocks and Workgroups

Groups of GPU threads that can cooperate through synchronization and shared memory, subject to platform constraints.

### GPU Synchronization

Mechanisms include:

- Thread-block barriers.
- Atomic operations.
- Memory fences.
- Events.
- Stream synchronization.
- Kernel boundaries.

Synchronization scope matters. A barrier inside a workgroup does not automatically synchronize every thread on the entire GPU.

### GPU Memory Transfer

Data may need to move between host memory and device memory.

Potential bottlenecks:

- Transfer latency.
- Interconnect bandwidth.
- Memory allocation.
- Synchronization.
- Data format conversion.

### Kernel Fusion

Combines multiple GPU operations into a single kernel to reduce:

- Launch overhead.
- Intermediate memory traffic.
- Temporary allocations.

### Accelerator Parallelism Challenges

- Data dependencies.
- Workgroup sizing.
- Memory coalescing.
- Warp divergence.
- Register pressure.
- Occupancy.
- Host-device transfers.
- Synchronization overhead.

---

## 11.22 Concurrency Testing, Debugging and Verification

Concurrent programs are difficult to test because failures may depend on rare execution schedules.

### Common Problems

- Race conditions.
- Deadlocks.
- Livelocks.
- Starvation.
- Memory-ordering errors.
- Use-after-free.
- Double-free.
- Data corruption.
- Missed notifications.
- Incorrect cancellation.
- Resource leaks.

### Stress Testing

Executes a workload repeatedly under heavy contention to expose timing-sensitive failures.

### Deterministic Testing

Attempts to control scheduling and event order to make failures reproducible.

### Schedule Exploration

Systematically explores possible thread interleavings or synchronization schedules.

### Thread Sanitizer (TSan)

Detects many data races during instrumented execution.

Limitations:

- Not every race is detectable.
- Instrumentation changes runtime behavior.
- Supported platforms and language features vary.

### Address Sanitizer (ASan)

Detects memory errors such as:

- Out-of-bounds access.
- Use-after-free.
- Some stack lifetime errors.

It is not a general concurrency correctness detector.

### Undefined Behavior Sanitizer (UBSan)

Detects selected forms of undefined behavior.

### Helgrind

A Valgrind tool for detecting synchronization-related errors and potential data races in supported environments.

### rr

A record-and-replay debugging tool for supported Linux applications.

### Loom

A Rust testing tool for exploring possible concurrent execution interleavings in selected code.

### Model Checking

Explores system states to verify properties such as:

- Mutual exclusion.
- Deadlock freedom.
- Safety.
- Liveness.
- Protocol correctness.

### Linearizability

A correctness condition for concurrent objects.

Each operation should appear to take effect at a single instant between its invocation and response, while respecting real-time ordering of non-overlapping operations.

Useful for reasoning about:

- Concurrent queues.
- Concurrent maps.
- Atomic data structures.
- Shared service abstractions.

### Safety and Liveness

**Safety**

- Something bad never happens.

Examples:

- No two threads enter a mutually exclusive critical section simultaneously.
- No invalid state transition occurs.

**Liveness**

- Something good eventually happens.

Examples:

- A waiting thread eventually progresses.
- A request eventually completes under stated assumptions.

### Testing Strategy

1. Define concurrency invariants.
2. Identify shared state.
3. Document synchronization rules.
4. Test high-contention cases.
5. Use sanitizers and race detectors.
6. Explore alternative schedules.
7. Verify cancellation and error paths.
8. Measure performance separately from correctness.
9. Repeat tests under varied system loads.
10. Review unsafe code and memory reclamation.

---

## 11.23 Concurrency Performance Optimization

### Reduce Shared Mutable State

Prefer:

- Immutable data.
- Ownership transfer.
- Thread-local state.
- Message passing.
- Read-mostly data structures.

### Minimize Lock Duration

- Avoid blocking I/O while holding locks.
- Perform independent computation outside critical sections.
- Keep critical sections bounded.
- Avoid unnecessary nested locks.

### Reduce Lock Contention

- Partition shared data.
- Use per-thread counters.
- Batch updates.
- Use read-write locks when justified.
- Consider lock-free structures only when necessary.

### Improve Work Distribution

- Use work stealing.
- Partition data evenly.
- Avoid overly fine-grained tasks.
- Use dynamic scheduling for irregular workloads.

### Avoid Oversubscription

Oversubscription occurs when too many runnable software threads compete for available hardware execution contexts.

Possible effects:

- Context-switch overhead.
- Cache disruption.
- Increased latency.
- Reduced throughput.

### Reduce False Sharing

Place frequently written independent variables on separate cache lines where measurement shows this is beneficial.

### Batch Operations

Combine small operations into larger units to reduce:

- Synchronization.
- Scheduling.
- Communication.
- System-call overhead.

### Data Locality

Keep related computation and data close to the processing unit that uses them.

### NUMA Awareness

- Allocate memory near the CPU that accesses it.
- Avoid unnecessary remote memory traffic.
- Pin workers carefully.
- Consider first-touch allocation policies.

### Measure Before Optimizing

Important measurements:

- Throughput.
- Average latency.
- Tail latency.
- CPU utilization.
- Lock contention.
- Context switches.
- Cache misses.
- Memory bandwidth.
- Task queue depth.

### Tail Latency

The latency experienced by the slowest fraction of requests.

Common percentiles:

- p50.
- p90.
- p95.
- p99.
- p99.9.

A system with good average latency may still have poor tail latency under contention.

---

## 11.24 Practical Concurrency Patterns

### Producer-Consumer

Producers generate work and consumers process it.

```text
+-----------+       +-------------+       +-----------+
| Producer  | ----> | Bounded Queue| ----> | Consumer  |
+-----------+       +-------------+       +-----------+
```

Important concerns:

- Queue capacity.
- Blocking behavior.
- Backpressure.
- Shutdown signaling.
- Failure handling.

### Thread Pool

A fixed or dynamically managed collection of worker threads processes submitted tasks.

Benefits:

- Reuses threads.
- Controls concurrency.
- Reduces thread creation overhead.

### Worker Pool

A task distribution pattern where workers consume tasks from a shared or partitioned queue.

### Pipeline

A sequence of stages where different tasks process different items concurrently.

### Barrier Synchronization

All participants wait until a phase is complete.

### Read-Copy-Update

Optimizes read-heavy access by allowing readers to access published data while writers prepare replacements.

### Actor Pattern

Encapsulates state and processes messages through an actor's mailbox.

### Bulkhead Pattern

Isolates resource pools or execution domains so failure or saturation in one area does not overwhelm the entire system.

### Circuit Breaker

Stops or limits requests to an unhealthy dependency after failures cross a configured threshold.

Although often used in distributed systems, it is also relevant to concurrent service design.

### Rate Limiting

Controls the rate at which tasks or requests enter a system.

### Backpressure

Prevents producers from generating work faster than consumers can process it.

---

## 11.25 Practical Tools and Laboratory Work

### Linux Concurrency Tools

| Tool | Purpose |
| --- | --- |
| `top` / `htop` | Process and thread monitoring |
| `ps -L` | Inspect process threads |
| `pidstat` | Per-process and per-thread statistics |
| `perf` | CPU profiling and hardware counters |
| `strace` | System-call tracing |
| `ltrace` | Library-call tracing |
| `taskset` | CPU affinity |
| `chrt` | Scheduling policy and priority |
| `numactl` | NUMA policy and topology |
| `gdb` | Multithreaded debugging |
| `rr` | Record-and-replay debugging |
| `bpftrace` | Dynamic tracing |
| `trace-cmd` | Linux tracing |
| `ftrace` | Kernel tracing |

### Concurrency Testing Tools

| Tool | Main Purpose |
| --- | --- |
| ThreadSanitizer | Data-race detection |
| AddressSanitizer | Memory-error detection |
| Helgrind | Synchronization and race analysis |
| Valgrind | Dynamic analysis |
| Loom | Rust concurrency schedule exploration |
| CDSChecker | C/C++ concurrency model checking |
| CHESS-style exploration | Systematic schedule exploration |

### Parallel Computing Tools

| Tool | Purpose |
| --- | --- |
| OpenMP | Shared-memory parallelism |
| MPI | Distributed-memory parallelism |
| OpenCL | Heterogeneous computing |
| CUDA | NVIDIA GPU computing |
| SYCL | Heterogeneous C++ computing |
| oneTBB | Task parallelism |
| Rayon | Rust data parallelism |
| Dask | Parallel and distributed Python |
| Ray | Distributed task and actor execution |
| Apache Spark | Distributed data processing |

### Suggested Practical Labs

**Lab 1 — Sequential vs Concurrent Execution**

- Implement independent tasks.
- Compare sequential and concurrent execution.
- Observe scheduling and interleaving.

**Lab 2 — Process vs Thread**

- Create multiple processes and threads.
- Compare memory sharing.
- Observe resource usage and creation overhead.

**Lab 3 — Race Condition**

- Implement a shared counter.
- Run multiple workers.
- Observe incorrect results without synchronization.
- Correct the implementation with a mutex and atomic operations.

**Lab 4 — Mutex and Condition Variable**

- Implement a producer-consumer queue.
- Use a mutex and condition variables.
- Handle empty and full queue conditions.

**Lab 5 — Semaphore**

- Limit the number of concurrent workers.
- Simulate a bounded resource pool.
- Observe blocking and wake-up behavior.

**Lab 6 — Deadlock**

- Create a controlled lock-ordering problem.
- Observe deadlock.
- Correct it using a consistent lock hierarchy.

**Lab 7 — Thread Pool**

- Implement or use a worker pool.
- Submit many tasks.
- Measure throughput and queue delay.

**Lab 8 — Parallel Reduction**

- Sum a large array sequentially and in parallel.
- Compare execution time.
- Investigate task granularity and reduction overhead.

**Lab 9 — False Sharing**

- Compare independently updated counters stored close together and separately aligned.
- Measure cache-coherence effects.

**Lab 10 — Async I/O**

- Build a small asynchronous network client or server.
- Compare blocking and non-blocking approaches.
- Observe event-loop behavior.

**Lab 11 — Lock-Free Data Structure**

- Study an atomic stack or queue.
- Examine CAS and the ABA problem.
- Investigate safe memory reclamation.

**Lab 12 — Parallel Performance**

- Measure speedup and efficiency across different worker counts.
- Identify serial bottlenecks.
- Compare strong and weak scaling.

**Lab 13 — GPU Parallelism**

- Implement a vector operation using a GPU framework.
- Compare CPU and GPU execution.
- Include data-transfer overhead in measurements.

**Lab 14 — Distributed Task Processing**

- Split a dataset across workers.
- Aggregate results.
- Introduce worker failures and retries.
- Test idempotency.

---

## 11.26 Current Research and State-of-the-Art Directions

### Structured Concurrency

Makes task lifetimes, cancellation, and error propagation explicit.

Research and ecosystem development focus on:

- Safer task scopes.
- Cancellation propagation.
- Resource ownership.
- Structured error handling.
- Runtime integration.

### Virtual Threads and Lightweight Tasks

Modern runtimes increasingly support large numbers of lightweight concurrent execution contexts.

Examples:

- Java virtual threads.
- Go goroutines.
- Erlang processes.
- Runtime-managed fibers.

The key challenge is efficient scheduling, blocking integration, and resource management.

### Free-Threaded Language Runtimes

Language runtimes are evolving beyond global interpreter locks or single-thread execution constraints.

Important research areas:

- Object synchronization.
- Memory reclamation.
- Atomic reference counting.
- Extension compatibility.
- Per-object locking.
- Parallel garbage collection.

### Async Runtime Optimization

Current development focuses on:

- Efficient event notification.
- Work stealing.
- Low-overhead task scheduling.
- Cancellation safety.
- I/O completion.
- Backpressure.
- Structured concurrency.

### io_uring and Kernel I/O Evolution

Linux asynchronous I/O continues to evolve around submission and completion queues.

Important considerations:

- Kernel-version support.
- Security restrictions.
- Buffer management.
- Polling modes.
- Completion semantics.
- Workload-specific performance.

### eBPF and Programmable Kernel Infrastructure

eBPF enables constrained programs to execute within selected kernel subsystems.

Applications:

- Observability.
- Networking.
- Security monitoring.
- Performance analysis.
- Traffic management.

It is not unrestricted kernel programming: verification, helper availability, program types, and security policies constrain execution.

### NUMA-Aware Scheduling

As systems grow to many cores and memory nodes, data locality becomes increasingly important.

Research directions:

- Memory-aware scheduling.
- Dynamic task placement.
- NUMA-aware allocation.
- Cache-aware work stealing.
- Memory-tiering policies.

### Heterogeneous Parallel Computing

Combines CPUs, GPUs, NPUs, FPGAs, and specialized accelerators.

Challenges:

- Workload partitioning.
- Scheduling across device types.
- Memory transfer.
- Unified programming abstractions.
- Synchronization.
- Power management.

### Persistent Memory and Disaggregated Memory

Explores memory architectures that separate conventional memory from storage or distribute memory resources across systems.

Research areas:

- Remote memory access.
- Memory pooling.
- Failure recovery.
- Data consistency.
- Latency-aware scheduling.

### Near-Data and In-Memory Computing

Moves computation closer to stored data to reduce data movement.

Potential applications:

- Graph analytics.
- Database processing.
- AI inference.
- Large-scale scientific workloads.

### Parallelism for AI Workloads

Modern AI training and inference rely on several forms of parallelism:

- Data parallelism.
- Tensor parallelism.
- Pipeline parallelism.
- Expert parallelism.
- Sequence parallelism.
- Distributed parameter and optimizer state.

Important challenges:

- Accelerator utilization.
- Communication overhead.
- Collective operations.
- Memory capacity.
- Fault tolerance.
- Scheduling.

### Fault-Tolerant Parallel Runtime Systems

Focus on:

- Worker recovery.
- Task replay.
- Checkpointing.
- Deterministic execution.
- Distributed state reconstruction.
- Resilient scheduling.

### Formal Verification of Concurrent Systems

Important directions:

- Model checking.
- Separation logic.
- Linearizability proofs.
- Verified synchronization primitives.
- Memory-model verification.
- Refinement and compositional reasoning.

---

## 11.27 Key Equations and Concepts — Quick Reference

| Concept | Formula / Principle |
| --- | --- |
| Speedup | $(T_1/T_P)$ |
| Efficiency | $(Speedup/P)$ |
| Amdahl's Law | $(1/(S+(1-S)/P))$ |
| Gustafson's Law | $(P-S(P-1))$ |
| Parallelism | $(T_1/T_\infty)$ |
| Work lower bound | $(T_P \geq T_1/P)$ |
| Critical-path lower bound | $(T_P \geq T_\infty)$ |
| Task response time | Execution + blocking + interference |
| Remaining resources | Maximum demand − allocation |
| Strong scaling | Fixed problem size |
| Weak scaling | Problem size grows with processors |
| Lock-free | System-wide progress guarantee |
| Wait-free | Bounded progress for every operation |
| Happens-before | Synchronization-defined ordering |
| Linearizability | Operations appear atomic in a legal real-time order |

### Important Distinctions

| Concept A | Concept B |
| --- | --- |
| Concurrency | Parallelism |
| Process | Thread |
| User thread | Kernel thread |
| Preemptive | Cooperative |
| Race condition | Data race |
| Mutex | Semaphore |
| Mutex | Spinlock |
| Deadlock | Livelock |
| Deadlock | Starvation |
| Lock-free | Wait-free |
| Blocking I/O | Non-blocking I/O |
| Readiness | Completion |
| Future | Promise |
| Async task | OS thread |
| Data parallelism | Task parallelism |
| Strong scaling | Weak scaling |
| Cache coherence | Memory consistency |
| Safety | Liveness |
| Shared memory | Message passing |

---

## 11.28 Mastery Checklist

### Foundations

- [ ] Explain concurrency and parallelism.
- [ ] Distinguish processes, threads, and lightweight tasks.
- [ ] Understand user-level and kernel-level threading.
- [ ] Explain thread scheduling and lifecycle.
- [ ] Understand event-driven execution.

### Synchronization

- [ ] Understand critical sections and mutual exclusion.
- [ ] Explain mutexes, spinlocks, semaphores, and condition variables.
- [ ] Understand monitors, barriers, and latches.
- [ ] Identify race conditions and data races.
- [ ] Understand deadlock, livelock, starvation, and priority inversion.

### Memory and Atomicity

- [ ] Understand atomic operations and compare-and-swap.
- [ ] Explain memory ordering and happens-before.
- [ ] Understand acquire/release semantics.
- [ ] Identify the ABA problem.
- [ ] Understand lock-free and wait-free progress guarantees.
- [ ] Explain safe memory reclamation.

### Parallel Programming

- [ ] Understand data, task, and pipeline parallelism.
- [ ] Explain fork-join and MapReduce.
- [ ] Understand work, span, and task granularity.
- [ ] Understand load balancing and work stealing.
- [ ] Calculate speedup and efficiency.
- [ ] Apply Amdahl's and Gustafson's laws.
- [ ] Distinguish strong and weak scaling.

### Asynchronous Programming

- [ ] Understand event loops and callbacks.
- [ ] Explain futures, promises, and async/await.
- [ ] Distinguish blocking, non-blocking, and asynchronous I/O.
- [ ] Understand readiness and completion models.
- [ ] Explain cancellation and backpressure.
- [ ] Understand structured concurrency.

### Distributed and Real-Time Systems

- [ ] Understand message passing and the actor model.
- [ ] Explain distributed task scheduling.
- [ ] Understand distributed coordination and failure handling.
- [ ] Explain idempotency and retry safety.
- [ ] Understand real-time scheduling and WCET.
- [ ] Explain priority inversion and jitter.

### Practical Engineering

- [ ] Use threads and synchronization primitives.
- [ ] Implement producer-consumer and worker-pool patterns.
- [ ] Detect races with appropriate tools.
- [ ] Debug deadlocks and synchronization failures.
- [ ] Measure parallel speedup and contention.
- [ ] Understand GPU and accelerator synchronization.
- [ ] Apply profiling before optimizing.

---

## 11.29 Recall — The Big Picture

Concurrency and parallelism explain how systems manage and execute multiple units of work.

```text
                  Multiple Tasks
                       |
             +---------+---------+
             |                   |
             v                   v
         Concurrency          Parallelism
             |                   |
       Manage overlapping    Execute tasks
          execution          simultaneously
             |                   |
             +---------+---------+
                       |
                       v
              Scheduling and Runtime
                       |
                       v
              Synchronization
                       |
                       v
             Shared State / Messages
                       |
                       v
             Correctness and Safety
                       |
                       v
              Performance and Scale
```

Concurrency introduces challenges involving shared state, synchronization, scheduling, memory ordering, and resource ownership.

Parallelism introduces additional challenges involving task decomposition, data partitioning, communication, load balancing, and scalability.

Asynchronous programming helps systems remain responsive while waiting for external events. Distributed execution extends concurrency across machines. Real-time systems add explicit timing requirements.

The central engineering challenge is not simply executing more tasks at once. It is ensuring that concurrent tasks remain correct, make progress, use resources efficiently, and behave predictably under load.

**The central principle:**

> Concurrency is the structure of overlapping work; parallelism is the simultaneous execution of work. Reliable concurrent systems require explicit coordination, well-defined memory semantics, measurable progress guarantees, and careful control of resource contention.
