# 10 · OPERATING SYSTEMS

## 10.1 Foundations and Core Concepts

An **Operating System (OS)** is system software that manages hardware resources, provides abstractions for applications, and coordinates the execution of programs.

It acts as an intermediary between applications and computer hardware.

### Primary Responsibilities

1. **Process Management:** Create, schedule, execute, synchronize, and terminate processes.
2. **Memory Management:** Allocate, protect, map, and reclaim memory.
3. **File-System Management:** Organize persistent data into files and directories.
4. **Device Management:** Control hardware through device drivers.
5. **I/O Management:** Coordinate communication between software and peripheral devices.
6. **Security and Protection:** Enforce identities, permissions, isolation, and access control.
7. **Networking:** Provide communication abstractions and protocol interfaces.
8. **Resource Allocation:** Distribute CPU time, memory, storage, and devices.
9. **Error Handling:** Detect, report, and recover from system failures.
10. **User Interface:** Provide command-line, graphical, and programmatic interfaces.

### OS as an Abstraction Layer

```text
+--------------------------------------+
|          User Applications           |
|  Browser | Database | Editor | Games |
+--------------------------------------+
|       Libraries and Runtime          |
|  libc | JVM | .NET | Python Runtime  |
+--------------------------------------+
|          System Call Interface       |
+--------------------------------------+
|            Operating System          |
|                                      |
| Process Management                   |
| Memory Management                    |
| File Systems                         |
| Networking                           |
| Device Drivers                       |
| Security and Protection              |
+--------------------------------------+
|               Hardware               |
| CPU | RAM | SSD | GPU | NIC | Devices|
+--------------------------------------+
```

### Kernel vs Operating System

- **Kernel:** The privileged core responsible for essential resource management and hardware interaction.
- **Operating System:** The broader system, including the kernel, system libraries, utilities, services, drivers, and user interfaces.

An OS may include many components outside the kernel.

### Important OS Abstractions

| Hardware concept | OS abstraction |
|---|---|
| CPU | Process, thread, virtual CPU |
| Physical memory | Virtual address space |
| Storage device | File and directory |
| Network interface | Socket |
| Physical device | Device file or driver interface |
| Timer hardware | Clock and timer service |
| CPU privilege levels | User mode and kernel mode |

**Recall:** An OS makes hardware manageable by presenting consistent abstractions while enforcing resource sharing and protection.

---

## 10.2 Operating System Architectures

OS architecture describes how kernel components and system services are organized.

### 1. Monolithic Kernel

Most core operating-system services execute inside kernel space.

```text
+------------------------------+
|       User Applications     |
+------------------------------+
|         System Calls        |
+------------------------------+
|        Monolithic Kernel    |
|                              |
| Process Management           |
| Memory Management            |
| File Systems                 |
| Networking                   |
| Device Drivers               |
| IPC                          |
+------------------------------+
|           Hardware           |
+------------------------------+
```

**Advantages**
- Efficient communication between kernel subsystems.
- Low overhead for many internal operations.
- Direct access to kernel facilities.

**Disadvantages**
- A faulty kernel component can crash the entire system.
- Large trusted computing base.
- Complex maintenance and debugging.

Examples:
- Linux
- Traditional UNIX kernels
- FreeBSD kernel architecture

### 2. Microkernel

Only essential mechanisms remain in the kernel. Other services execute as separate user-space processes.

```text
+----------------------------------+
|          Applications            |
+----------------------------------+
| File Server | Network | Drivers  |
|       User-Space Services        |
+----------------------------------+
|           Microkernel            |
| Scheduling | IPC | Basic Memory  |
+----------------------------------+
|             Hardware             |
+----------------------------------+
```

**Advantages**
- Smaller kernel and reduced trusted computing base.
- Better fault isolation.
- Services can potentially be restarted independently.
- Useful for security-critical and safety-critical systems.

**Disadvantages**
- More communication between user space and kernel.
- IPC and context-switch overhead may affect performance.
- More complex service coordination.

Examples:
- MINIX 3
- QNX Neutrino
- seL4
- L4-family systems

### 3. Hybrid Kernel

Combines architectural ideas from monolithic and microkernel systems.

Some services that could be implemented in user space remain inside the kernel for performance or compatibility.

Examples:
- Windows NT family
- Apple XNU (Mach-derived hybrid architecture)

### 4. Modular Kernel

A kernel supports dynamically loadable components such as device drivers and file systems.

Linux supports loadable kernel modules.

Advantages:
- Extensibility.
- Reduced need to rebuild the entire kernel.
- Optional components can be loaded when needed.

A modular kernel is not necessarily a microkernel. Linux modules generally execute in kernel space.

### 5. Exokernel

An exokernel aims to provide minimal protection and resource multiplexing while allowing applications or library operating systems to manage abstractions more directly.

**Core idea:** Separate resource protection from high-level resource abstraction.

### 6. Unikernel

A specialized system image combines an application with only the necessary OS functionality.

Characteristics:
- Small deployment footprint.
- Reduced general-purpose OS overhead.
- Commonly used in specialized cloud and embedded environments.
- Often designed for a single application workload.

### Architecture Comparison

| Architecture | Main characteristic | Example |
|---|---|---|
| Monolithic | Most services in kernel space | Linux |
| Microkernel | Minimal kernel, external services | seL4, QNX |
| Hybrid | Mixed design | Windows NT, XNU |
| Modular | Dynamically loadable kernel components | Linux modules |
| Exokernel | Minimal abstraction, application-level control | Research systems |
| Unikernel | Specialized application-system image | MirageOS |

**Recall:** Kernel architecture involves trade-offs among performance, isolation, complexity, maintainability, and reliability.

---

## 10.3 Kernel Fundamentals

The **kernel** is the privileged component responsible for managing system resources.

### Kernel Responsibilities

- CPU scheduling.
- Process and thread management.
- Virtual memory.
- Interrupt handling.
- Device-driver coordination.
- System calls.
- Inter-process communication.
- Synchronization.
- Security enforcement.

### Kernel Space vs User Space

Modern protected operating systems separate execution into privilege domains.

```text
+--------------------------------------+
|              User Space              |
|                                      |
| Applications                         |
| Libraries                            |
| User Services                        |
|                                      |
| Restricted hardware access           |
+------------------+-------------------+
                   |
              System Calls
                   |
+------------------+-------------------+
|             Kernel Space             |
|                                      |
| Kernel Scheduler                     |
| Memory Manager                       |
| Device Drivers                       |
| File Systems                         |
| Networking                           |
|                                      |
| Privileged hardware access           |
+--------------------------------------+
                   |
+--------------------------------------+
|               Hardware               |
+--------------------------------------+
```

| Property | User Space | Kernel Space |
|---|---|---|
| Privilege | Restricted | Privileged |
| Hardware access | Through controlled interfaces | Direct or mediated |
| Memory access | Restricted address space | Kernel-managed access |
| Failure impact | Usually isolated to process | Can affect entire system |
| Typical execution | Applications | Kernel code and drivers |

### Kernel Mode

Kernel mode permits privileged operations such as:
- Configuring hardware.
- Managing page tables.
- Handling interrupts.
- Accessing protected memory.
- Controlling CPU execution state.

### User Mode

User mode restricts applications from directly executing privileged operations.

Applications request services through system calls.

### Privilege Rings

Some processor architectures implement privilege levels.

On x86:

- Ring 0: Most privileged.
- Ring 1 and Ring 2: Intermediate privilege levels, rarely used by general-purpose OS kernels.
- Ring 3: Least privileged, commonly used for applications.

ARM architectures use exception levels, such as EL0 and EL1, rather than x86 rings.

### Kernel Entry and Exit

```text
Application
    |
    | System call
    v
CPU switches privilege level
    |
    v
Kernel validates request
    |
    v
Kernel performs operation
    |
    v
Return value / error
    |
    v
CPU returns to user mode
    |
    v
Application continues
```

**Recall:** User mode protects the system from untrusted application behavior; kernel mode provides controlled access to privileged resources.

---

## 10.4 System Calls and APIs

A **system call** is a controlled mechanism through which a user-space program requests a kernel service.

Examples:
- Creating a process.
- Reading a file.
- Writing to a device.
- Allocating memory mappings.
- Creating network sockets.
- Waiting for events.

### System Call Categories

| Category | Typical operations |
|---|---|
| Process control | Create, execute, wait, terminate |
| File management | Open, read, write, close |
| Device management | Configure, read, write |
| Memory management | Map, unmap, protect |
| Information maintenance | Time, system information |
| Communication | Pipes, sockets, shared memory |
| Protection | Permissions, identities, access control |

### API vs System Call

An API is a software interface. A system call is a kernel-entry mechanism.

```text
Application
    |
    v
Library API
    |
    v
System Call Wrapper
    |
    v
System Call Interface
    |
    v
Kernel Implementation
```

A library function may:
- Invoke one system call.
- Invoke several system calls.
- Perform work entirely in user space.
- Cache results to avoid repeated kernel transitions.

### Common POSIX Interfaces

| Function | Purpose |
|---|---|
| `fork()` | Create a child process |
| `execve()` | Replace process image |
| `waitpid()` | Wait for a child process |
| `open()` | Open a file |
| `read()` | Read data |
| `write()` | Write data |
| `close()` | Close a file descriptor |
| `mmap()` | Map memory |
| `socket()` | Create a socket |
| `connect()` | Initiate a connection |
| `ioctl()` | Device-specific control |

### File Descriptors

A file descriptor is a process-local integer handle referring to an open resource in POSIX-like systems.

Common standard descriptors:

| Descriptor | Name | Purpose |
|---:|---|---|
| 0 | stdin | Standard input |
| 1 | stdout | Standard output |
| 2 | stderr | Standard error |

File descriptors may refer to:
- Regular files.
- Pipes.
- Sockets.
- Terminals.
- Device interfaces.

**Recall:** APIs provide programming abstractions; system calls cross the user/kernel boundary to request privileged services.

---

## 10.5 Boot Process and System Initialization

The **boot process** initializes hardware and loads the operating system.

### General Boot Sequence

```text
Power On
    |
    v
Firmware Initialization
(BIOS / UEFI)
    |
    v
Hardware Initialization
    |
    v
Bootloader
    |
    v
Kernel Loading
    |
    v
Kernel Initialization
    |
    v
Initial User-Space Process
    |
    v
System Services
    |
    v
Login / User Session
```

### 1. Firmware

BIOS or UEFI performs early hardware initialization and selects a boot device.

UEFI commonly supports:
- GPT partitioning.
- Secure Boot.
- Firmware drivers.
- Boot entries.
- EFI executable loading.

### 2. Bootloader

The bootloader loads the kernel and potentially an initial RAM filesystem.

Examples:
- GRUB.
- systemd-boot.
- U-Boot.
- Windows Boot Manager.

### 3. Kernel Initialization

The kernel:
- Initializes CPU subsystems.
- Sets up memory management.
- Initializes interrupt handling.
- Detects hardware.
- Loads or initializes drivers.
- Mounts an initial root filesystem.
- Starts the first user-space process.

### 4. Init System

The initial user-space process manages system initialization and services.

Linux examples:
- systemd.
- OpenRC.
- BusyBox init.
- SysVinit.

### 5. Service Initialization

Typical services include:
- Networking.
- Logging.
- Device management.
- Authentication.
- Time synchronization.
- Application services.

### Embedded Boot Process

Embedded systems often use:

```text
Reset Vector
    |
    v
Boot ROM
    |
    v
First-Stage Bootloader
    |
    v
Second-Stage Bootloader
    |
    v
Kernel / RTOS
    |
    v
Device Initialization
    |
    v
Main Application
```

The boot chain may also include secure boot verification, firmware authentication, and rollback protection.

**Recall:** Firmware initializes the platform, the bootloader loads the OS, and the kernel initializes the system before user-space services start.

---

## 10.6 Process Management

A **process** is an executing program instance with its own execution context and resource-management structures.

A program is passive executable code; a process is an active execution instance.

### Process Components

A process commonly includes:
- Virtual address space.
- Code and data segments.
- Heap.
- Stack.
- CPU register state.
- Program counter.
- Open file descriptors or handles.
- Security credentials.
- Scheduling information.
- Signal or exception state.

### Process Memory Layout

```text
High Addresses
+------------------------+
| Stack                  |
| Local variables        |
| Function call frames   |
+------------------------+
|          ↓             |
|                        |
|          ↑             |
+------------------------+
| Heap                   |
| Dynamic allocations    |
+------------------------+
| BSS                    |
| Uninitialized globals  |
+------------------------+
| Data                   |
| Initialized globals    |
+------------------------+
| Text / Code            |
| Executable instructions|
+------------------------+
Low Addresses
```

The diagram is conceptual; actual layouts depend on the architecture, ABI, runtime, and address-space randomization.

### Process States

```text
          admitted
 New --------------> Ready
                       |
                       | Scheduler dispatch
                       v
                    Running
                    /  |  \
       I/O wait    /   |   \ Exit
                  v    |    v
              Waiting  |  Terminated
                  |    |
          I/O completion
                  |
                  v
                Ready
```

Typical states:

| State | Meaning |
|---|---|
| New | Being created |
| Ready | Eligible for CPU execution |
| Running | Currently executing |
| Waiting / Blocked | Waiting for an event |
| Terminated | Execution finished |

Some operating systems expose additional states, such as stopped, suspended, or zombie.

### Process Control Block (PCB)

A PCB is a kernel-maintained data structure containing information needed to manage a process.

Typical fields:
- Process identifier.
- Process state.
- Program counter.
- CPU register context.
- Scheduling parameters.
- Memory-management information.
- Open-resource references.
- Accounting information.
- Security credentials.

### Process Creation

Process creation can involve:
1. Allocating a process identifier.
2. Creating kernel process structures.
3. Setting up an address space.
4. Initializing execution context.
5. Inheriting or assigning resources.
6. Making the process eligible for scheduling.

### POSIX Process Creation

The traditional UNIX model commonly uses:

- `fork()`: Creates a child process.
- `exec()`: Replaces the current process image.
- `wait()` / `waitpid()`: Waits for child termination.

Modern systems may use alternative process-creation mechanisms.

### Copy-on-Write (COW)

After `fork()`, the parent and child may initially share physical memory pages using copy-on-write.

A page is copied when one process attempts to modify a shared page.

```text
Before Modification

Parent --------+
               |
               v
         Shared Physical Page
               ^
               |
Child ---------+

After Child Writes

Parent ---------> Original Page

Child ----------> Copied Page
```

COW reduces the immediate cost of duplicating large address spaces.

### Zombie and Orphan Processes

- **Zombie:** A terminated child whose exit status has not yet been collected by its parent.
- **Orphan:** A child whose parent terminates before it.

A zombie is not actively executing, but its process-table entry remains until it is reaped.

### Process Context

The execution context includes the state necessary to resume execution, such as registers, instruction pointer, and relevant memory-management state.

**Recall:** A process is an isolated execution environment; its PCB and address space allow the OS to manage and resume it.

---

## 10.7 Thread Management

A **thread** is an execution unit within a process.

Threads in the same process generally share:
- Code.
- Global data.
- Heap.
- Open files and process resources.

Each thread generally has its own:
- Stack.
- Register state.
- Program counter.
- Thread-local storage.
- Scheduling state.

### Process vs Thread

| Property | Process | Thread |
|---|---|---|
| Address space | Usually separate | Shared within process |
| Resource ownership | Process-level | Uses process resources |
| Creation overhead | Usually higher | Usually lower |
| Communication | IPC required for isolated processes | Shared memory available |
| Failure isolation | Generally stronger | A faulty thread can corrupt its process |
| Context switching | May involve address-space changes | Often less expensive |
| Synchronization | IPC or shared resources | Locks and synchronization primitives |

### Multithreaded Process

```text
+----------------------------------+
|             Process              |
|                                  |
| Shared Code                      |
| Shared Heap                      |
| Shared Global Variables          |
|                                  |
| +----------+ +----------+        |
| | Thread 1 | | Thread 2 |        |
| | Stack    | | Stack    |        |
| | Registers| | Registers|        |
| +----------+ +----------+        |
|                                  |
| +----------+                     |
| | Thread 3 |                     |
| | Stack    |                     |
| | Registers|                     |
| +----------+                     |
+----------------------------------+
```

### Thread Implementations

| Model | Description |
|---|---|
| User-level threads | Managed by a user-space runtime |
| Kernel-level threads | Managed and scheduled by the OS |
| Many-to-one | Many user threads mapped to one kernel thread |
| One-to-one | Each user thread maps to a kernel thread |
| Many-to-many | Multiple user threads multiplexed over kernel threads |

### Thread Pools

A thread pool maintains reusable worker threads.

Benefits:
- Avoids repeated thread creation.
- Controls concurrency.
- Improves resource utilization.
- Supports task queues.

Potential problems:
- Oversized pools cause contention.
- Undersized pools limit throughput.
- Blocking tasks can exhaust workers.
- Unbounded queues can consume excessive memory.

### Thread-Local Storage

Thread-local storage provides per-thread variables, even when threads share a process.

Useful for:
- Per-thread error state.
- Temporary buffers.
- Request context.
- Runtime bookkeeping.

**Recall:** Processes provide resource and address-space isolation; threads provide multiple execution paths within a shared process.

---

## 10.8 CPU Scheduling

CPU scheduling determines which ready task receives processor time.

The scheduler attempts to balance:
- CPU utilization.
- Throughput.
- Response time.
- Waiting time.
- Fairness.
- Deadline satisfaction.
- Energy consumption.

### Scheduling Types

1. **Long-term scheduling:** Controls admission of jobs into the system.
2. **Medium-term scheduling:** Suspends and resumes processes or changes their residency.
3. **Short-term scheduling:** Selects the next task to execute on a CPU.

Modern general-purpose systems emphasize short-term scheduling and memory pressure management.

### Scheduling Criteria

| Metric | Meaning |
|---|---|
| CPU utilization | Fraction of time CPU is busy |
| Throughput | Jobs completed per unit time |
| Turnaround time | Completion time minus arrival time |
| Waiting time | Time spent waiting in ready queues |
| Response time | Time until first response |
| Deadline miss ratio | Fraction of deadlines missed |
| Fairness | Degree of equitable resource allocation |

### Scheduling Algorithms

#### 1. First-Come, First-Served (FCFS)

Processes execute in arrival order.

Advantages:
- Simple.
- Easy to implement.

Disadvantages:
- Convoy effect.
- Poor response time for short jobs behind long jobs.

#### 2. Shortest Job First (SJF)

Selects the process with the shortest expected CPU burst.

Advantages:
- Minimizes average waiting time under ideal assumptions.

Disadvantages:
- Requires burst-time estimation.
- Long tasks may starve.

#### 3. Shortest Remaining Time First (SRTF)

Preemptive form of SJF.

A running task can be preempted when a shorter remaining task arrives.

#### 4. Priority Scheduling

The highest-priority eligible task executes first.

Potential problem:
- Starvation of lower-priority tasks.

Possible mitigation:
- Aging: Gradually increase the priority of waiting tasks.

#### 5. Round Robin (RR)

Each process receives a fixed time quantum.

```text
Ready Queue
    |
    v
+----------+
| Process A|
+----------+
    |
 Time Quantum
    |
    v
+----------+
| Process B|
+----------+
    |
 Time Quantum
    |
    v
+----------+
| Process C|
+----------+
    |
    v
Repeat
```

Advantages:
- Responsive.
- Suitable for time-sharing.

Disadvantages:
- Very small quantum increases context-switch overhead.
- Very large quantum approaches FCFS behavior.

#### 6. Multilevel Queue

Processes are assigned to separate scheduling queues based on category.

Each queue may use a different scheduling algorithm.

#### 7. Multilevel Feedback Queue (MLFQ)

Processes can move between queues according to their observed behavior.

Typical behavior:
- Interactive tasks receive favorable treatment.
- CPU-intensive tasks may move to lower-priority queues.
- Aging can prevent starvation.

### Scheduling Comparison

| Algorithm | Preemptive | Main advantage | Main limitation |
|---|---|---|---|
| FCFS | No | Simplicity | Convoy effect |
| SJF | No | Low average waiting time | Burst prediction |
| SRTF | Yes | Short-job responsiveness | Starvation |
| Priority | Either | Importance-based scheduling | Starvation |
| Round Robin | Yes | Time-sharing fairness | Quantum selection |
| MLFQ | Yes | Adaptive behavior | Complex tuning |

### Context Switching

A context switch occurs when the CPU stops executing one task and begins executing another.

It may involve:
1. Saving registers.
2. Saving execution state.
3. Updating scheduler structures.
4. Selecting another task.
5. Restoring its state.

Context switching is necessary but introduces overhead.

### Linux Scheduling

Linux uses the Completely Fair Scheduler (CFS) for conventional fair scheduling, alongside newer scheduling infrastructure and policies.

Important concepts:
- Virtual runtime.
- Scheduling classes.
- Task priority.
- CPU affinity.
- Per-CPU run queues.
- Load balancing.

### Windows Scheduling

Windows uses priority-driven, preemptive scheduling with dynamic priority adjustments and processor affinity support.

### Recall

Scheduling is not simply about maximizing CPU usage. Interactive systems, batch systems, servers, and real-time systems have different scheduling objectives.

---

## 10.9 Inter-Process Communication (IPC)

IPC enables processes to exchange data and coordinate their execution.

### IPC Models

1. Shared memory.
2. Message passing.
3. Pipes.
4. Named pipes.
5. Message queues.
6. Signals.
7. Sockets.
8. Memory-mapped files.
9. Remote Procedure Calls (RPC).

### 1. Shared Memory

Multiple processes access a common memory region.

```text
+-----------+          +-----------+
| Process A |          | Process B |
+-----------+          +-----------+
      |                      |
      +----------+-----------+
                 |
                 v
       +-------------------+
       | Shared Memory     |
       | Common Data       |
       +-------------------+
```

Advantages:
- High performance for large data transfers.
- Avoids repeated copying through some kernel interfaces.

Disadvantages:
- Requires synchronization.
- Incorrect coordination can cause data corruption.
- Shared memory is difficult to secure safely.

### 2. Message Passing

Processes exchange messages through OS-managed communication mechanisms.

```text
+-----------+       Message       +-----------+
| Process A | ------------------> | Process B |
+-----------+                     +-----------+
```

Advantages:
- Clear communication boundaries.
- Easier isolation.
- Useful across machines.

Disadvantages:
- Serialization and copying overhead.
- Message ordering and failure handling require care.

### 3. Pipes

A pipe provides a byte-stream communication channel, commonly between related processes.

### 4. Named Pipes (FIFOs)

Named pipes provide pipe-based communication through a filesystem-visible name or equivalent namespace.

### 5. Message Queues

Messages are stored and retrieved through a queue abstraction.

Useful for:
- Producer-consumer systems.
- Event processing.
- Decoupled services.

### 6. Signals

Signals notify a process that an event has occurred.

Examples include:
- Termination requests.
- Interrupt notifications.
- Child-process state changes.

Signals are not general-purpose reliable message-passing mechanisms.

### 7. Sockets

Sockets provide communication endpoints.

Types include:
- Unix-domain sockets.
- TCP sockets.
- UDP sockets.
- Raw sockets, subject to privileges and platform restrictions.

### 8. Memory-Mapped Files

A file or device can be mapped into a process address space.

This supports:
- Shared-memory IPC.
- Efficient file access.
- Memory-mapped databases.
- Device interaction.

### IPC Comparison

| Mechanism | Data model | Typical use |
|---|---|---|
| Shared memory | Shared address region | High-throughput local IPC |
| Pipe | Byte stream | Parent-child communication |
| FIFO | Named byte stream | Local process communication |
| Message queue | Discrete messages | Asynchronous coordination |
| Signal | Event notification | Process control |
| Socket | Stream/datagram | Local and network communication |
| Memory-mapped file | Shared file-backed memory | Large data sharing |

**Recall:** Shared memory emphasizes performance but requires synchronization; message passing emphasizes communication boundaries and coordination.

---

## 10.10 Synchronization and Concurrency Control

Concurrency introduces the possibility of multiple execution contexts accessing shared state.

Synchronization ensures that operations occur safely and according to defined ordering constraints.

### Critical Section

A critical section is a region of code that accesses shared resources and requires coordinated execution.

### Race Condition

A race condition occurs when the outcome depends on the timing or ordering of concurrent operations.

Example:

```text
Shared counter = 10

Thread A: Read counter (10)
Thread B: Read counter (10)
Thread A: Add 1
Thread B: Add 1
Thread A: Write 11
Thread B: Write 11

Expected result: 12
Actual result:   11
```

### Data Race

A data race is a formal concurrency error involving conflicting memory accesses without the required synchronization. Its exact definition depends on the programming language memory model.

Not every race condition is a data race.

### Synchronization Primitives

| Primitive | Purpose |
|---|---|
| Mutex | Mutual exclusion |
| Semaphore | Controls access using permits |
| Spinlock | Busy-wait mutual exclusion |
| Read-write lock | Multiple readers or exclusive writer |
| Condition variable | Wait for a condition |
| Barrier | Wait until participants reach a point |
| Atomic operation | Indivisible operation on shared state |
| Event / notification | Signals occurrence of an event |

### Mutex

A mutex protects a critical section by allowing only one owner at a time.

### Semaphore

A semaphore maintains a permit count.

- Binary semaphore: Commonly used for signaling or exclusive access.
- Counting semaphore: Controls access to a limited number of resources.

Unlike a mutex, a semaphore does not inherently enforce ownership.

### Spinlock

A thread repeatedly checks whether a lock is available instead of sleeping.

Useful when:
- Critical sections are extremely short.
- Sleeping is unsuitable.
- Expected wait time is very small.

Poor choice when long waits are possible or the lock holder may be descheduled.

### Condition Variable

A condition variable allows a thread to sleep until a predicate may have changed.

Correct usage requires checking the predicate in a loop because spurious wakeups are possible and another thread may change the condition before the awakened thread proceeds.

### Atomic Operations

Atomic operations execute indivisibly with respect to other relevant accesses.

Examples:
- Atomic load.
- Atomic store.
- Atomic exchange.
- Compare-and-swap (CAS).
- Fetch-add.

### Deadlock

Deadlock occurs when tasks wait indefinitely for resources held by one another.

Four Coffman conditions:

1. Mutual exclusion.
2. Hold and wait.
3. No preemption.
4. Circular wait.

All four are necessary for the classical resource deadlock model.

### Livelock

Tasks remain active but continually interfere with one another, preventing useful progress.

### Starvation

A task is indefinitely denied access to a resource or execution opportunity.

### Priority Inversion

A high-priority task is blocked by a lower-priority task holding a required resource.

Priority inheritance and priority-ceiling protocols can mitigate this problem.

**Recall:** Synchronization protects shared state, while deadlock prevention and fairness mechanisms protect system progress.

---

## 10.11 Memory Management

Memory management controls allocation, mapping, protection, and reclamation of memory.

### Memory Hierarchy

```text
Fastest / Smallest
       |
       v
+------------------+
| CPU Registers    |
+------------------+
| L1 Cache         |
+------------------+
| L2 Cache         |
+------------------+
| L3 Cache         |
+------------------+
| Main Memory      |
+------------------+
| SSD / HDD        |
+------------------+
       |
       v
Slowest / Largest
```

### Memory Management Responsibilities

- Allocation and deallocation.
- Address translation.
- Memory protection.
- Virtual memory.
- Page replacement.
- Memory sharing.
- Memory-mapped I/O.
- Memory accounting.

### Logical, Virtual, and Physical Addresses

- **Logical address:** Address generated by a program or processor execution context, depending on architectural terminology.
- **Virtual address:** Address used within a process's virtual address space.
- **Physical address:** Address of a location in physical memory.

The Memory Management Unit (MMU) performs hardware-assisted address translation.

### Virtual Memory

Virtual memory provides each process with an abstraction of a private address space.

Benefits:
- Process isolation.
- Simplified memory allocation.
- Controlled sharing.
- Demand paging.
- Ability to use more virtual address space than available physical RAM.

```text
Process A Virtual Space       Process B Virtual Space
+-------------------+         +-------------------+
| Virtual Page 0    |         | Virtual Page 0    |
| Virtual Page 1    |         | Virtual Page 1    |
| Virtual Page 2    |         | Virtual Page 2    |
+-------------------+         +-------------------+
          |                             |
          v                             v
       Page Tables / MMU
          |
          v
+---------------------------------------+
|            Physical Memory            |
|                                       |
| Frame 0 | Frame 1 | Frame 2 | Frame 3 |
+---------------------------------------+
```

Different virtual addresses may map to the same physical page when shared memory is intentionally configured.

### Paging

Paging divides:
- Virtual memory into pages.
- Physical memory into frames.

A page table maps virtual pages to physical frames.

### Page Table

A page-table entry may contain:
- Physical frame number.
- Present/valid bit.
- Read/write permission.
- User/supervisor permission.
- Execute permission.
- Accessed bit.
- Dirty bit.
- Cache attributes.

### Translation Lookaside Buffer (TLB)

A TLB caches recent address translations.

Without a TLB, address translation may require multiple memory accesses to walk the page-table hierarchy.

### Page Fault

A page fault occurs when an access requires OS intervention or violates a memory mapping rule.

Possible causes:
- Page not currently resident.
- Copy-on-write page requiring duplication.
- Invalid address.
- Permission violation.

A page fault does not necessarily mean an application error.

### Demand Paging

Pages are loaded into physical memory when they are first needed.

Advantages:
- Reduces unnecessary loading.
- Improves memory utilization.
- Supports large virtual address spaces.

### Page Replacement Algorithms

| Algorithm | Principle |
|---|---|
| FIFO | Replace oldest loaded page |
| LRU | Replace least recently used page |
| Optimal | Replace page used farthest in future |
| Clock | Approximate LRU using reference bits |
| Working-set | Maintain recently active pages |

Optimal replacement is mainly a theoretical benchmark because future memory references are not generally known.

### Thrashing

Thrashing occurs when excessive paging activity prevents useful application progress.

Typical causes:
- Insufficient physical memory.
- Excessive multiprogramming.
- Poor locality.
- Working sets larger than available memory.

### Segmentation

Segmentation divides memory into logical regions such as code, data, and stack.

Paging is generally more common in modern general-purpose virtual-memory systems, though architectures and operating systems differ.

### Memory Allocation

Memory allocation can be:
- Static.
- Stack-based.
- Heap-based.
- Memory-mapped.
- Shared.
- Kernel-managed.

### Kernel Memory Allocators

Common allocator concepts include:
- Buddy allocation.
- Slab allocation.
- Slub allocation.
- Object caches.
- Per-CPU allocation caches.

**Recall:** Virtual memory separates the addresses used by applications from physical memory placement, enabling isolation, sharing, and flexible allocation.

---

## 10.12 Memory Allocation and Fragmentation

Fragmentation occurs when memory is available but cannot be used efficiently for a requested allocation.

### Internal Fragmentation

Allocated memory contains unused space inside the allocated block.

Example:

```text
Requested:  13 KB
Allocated:  16 KB

+----------------+
| Used: 13 KB    |
| Waste: 3 KB    |
+----------------+
```

### External Fragmentation

Free memory is divided into separated blocks, preventing a large contiguous allocation.

```text
+------+-----+------+-----+------+
| Used |Free | Used |Free | Used |
+------+-----+------+-----+------+
```

Total free memory may be sufficient, but no single free block is large enough.

### Allocation Strategies

- First fit.
- Best fit.
- Worst fit.
- Next fit.
- Buddy allocation.
- Slab allocation.

### Buddy Allocator

The buddy system divides memory into power-of-two-sized blocks and merges adjacent free buddies when possible.

### Slab Allocator

A slab allocator maintains caches of frequently used kernel objects.

Advantages:
- Fast allocation of common object sizes.
- Reduced fragmentation for kernel object allocation.
- Object reuse.

**Recall:** Internal fragmentation wastes space inside allocations; external fragmentation prevents efficient use of separated free regions.

---

## 10.13 Storage and File-System Management

A file system organizes persistent data and provides a logical interface to storage.

### File-System Responsibilities

- File creation and deletion.
- Directory management.
- Metadata management.
- Storage allocation.
- Access permissions.
- Consistency and recovery.
- Caching and buffering.
- Mounting and namespace management.

### File Concept

A file is a named abstraction representing stored data and associated metadata.

Common metadata:
- Name.
- Size.
- Type or format.
- Ownership.
- Permissions.
- Timestamps.
- Storage location or allocation references.

### Directory Structure

```text
/
├── bin/
├── etc/
├── home/
│   └── user/
├── var/
├── tmp/
├── dev/
├── proc/
└── usr/
```

### File-System Operations

- Create.
- Open.
- Read.
- Write.
- Seek.
- Close.
- Rename.
- Delete.
- Truncate.
- Synchronize.

### File Allocation Methods

#### 1. Contiguous Allocation

A file occupies consecutive storage blocks.

Advantages:
- Good sequential access.
- Efficient direct access.

Disadvantages:
- External fragmentation.
- Difficult file growth.

#### 2. Linked Allocation

Each block points to the next block.

Advantages:
- Easy file growth.
- No requirement for contiguous blocks.

Disadvantages:
- Poor random access.
- Pointer overhead.

#### 3. Indexed Allocation

An index structure stores references to the file's blocks.

Advantages:
- Supports direct access.
- Flexible allocation.

Disadvantages:
- Index metadata overhead.

### Inodes

UNIX-like file systems commonly use inodes to store file metadata and references to data blocks.

A filename is generally stored in a directory entry that maps a name to an inode number.

### Journaling

A journaling file system records intended metadata changes in a journal to support recovery after crashes.

Journaling modes differ in what data and metadata are protected.

### Copy-on-Write File Systems

Copy-on-write file systems write modified data to new locations rather than overwriting existing blocks in place.

Benefits can include:
- Snapshots.
- Checksums.
- Efficient rollback.
- Improved consistency properties.

Examples:
- ZFS.
- Btrfs.

### Common File Systems

| File system | Common context |
|---|---|
| ext4 | Linux |
| XFS | Linux servers |
| Btrfs | Linux, snapshots and COW |
| ZFS | Storage servers and integrity-focused systems |
| NTFS | Windows |
| APFS | Apple platforms |
| FAT32 | Removable and compatibility storage |
| exFAT | Flash storage and cross-platform media |

### Virtual File System (VFS)

VFS provides a common interface through which applications and kernel components interact with different file-system implementations.

```text
Applications
     |
     v
System Calls
     |
     v
Virtual File System
     |
     +--------+--------+--------+
     |        |        |        |
    ext4     XFS      NFS      tmpfs
     |        |        |        |
     +--------+--------+--------+
                  |
                  v
             Storage / RAM
```

### Mounting

Mounting attaches a file system to a directory in the system namespace.

### File-System Caching

Caching reduces storage latency by keeping frequently accessed data in memory.

Important concepts:
- Page cache.
- Buffer cache.
- Read-ahead.
- Write-back.
- Write-through.
- Flush and synchronization.

**Recall:** File systems transform raw storage into named, structured, permission-controlled data.

---

## 10.14 Device and I/O Management

The OS coordinates communication between applications and hardware devices.

### Device Categories

- Block devices.
- Character devices.
- Network devices.
- Input devices.
- Output devices.
- Virtual devices.

### Device Drivers

A device driver is software that provides a controlled interface to hardware.

Responsibilities:
- Device initialization.
- Command submission.
- Interrupt handling.
- Data transfer.
- Error handling.
- Power management.

### Device I/O Models

#### 1. Programmed I/O

The CPU directly controls the device and transfers data through programmed operations.

#### 2. Interrupt-Driven I/O

A device interrupts the CPU when it requires attention or completes an operation.

#### 3. Direct Memory Access (DMA)

DMA allows a device or DMA controller to transfer data between a device and memory with reduced CPU involvement.

```text
CPU
 |
 | Configure DMA transfer
 v
DMA Controller
 |
 | Transfer data
 v
+------------------+
| Main Memory      |
+------------------+
        ^
        |
     Device
```

DMA still requires coordination, memory ownership rules, and completion notification.

### I/O Buffering

Buffering temporarily stores data during transfers.

Types:
- Single buffering.
- Double buffering.
- Circular buffering.
- Ring buffers.

### I/O Scheduling

Storage schedulers may reorder requests to improve throughput or latency.

Traditional disk scheduling algorithms:
- FCFS.
- SSTF.
- SCAN.
- C-SCAN.
- LOOK.
- C-LOOK.

For SSDs, seek-based scheduling considerations differ because there are no mechanical disk heads.

### Device Abstraction

The OS provides consistent interfaces for different devices, reducing application dependence on hardware-specific details.

**Recall:** Drivers translate OS-level requests into device-specific operations; interrupts and DMA help coordinate efficient I/O.

---

## 10.15 Interrupts, Exceptions, and Traps

An interrupt or exception transfers CPU control to a handler that processes an event.

### Interrupt

An interrupt is generally an asynchronous event, often generated by hardware.

Examples:
- Timer expiration.
- Network packet arrival.
- Storage completion.
- Keyboard input.

### Exception

An exception is generally synchronous with instruction execution.

Examples:
- Division by zero.
- Invalid instruction.
- Page fault.
- Protection violation.

### Trap

A trap is a synchronous transfer of control, often intentionally generated by software or used for debugging and system-call mechanisms.

Terminology differs across processor architectures.

### Interrupt Handling

```text
Device Event
    |
    v
Interrupt Request
    |
    v
CPU Saves Relevant State
    |
    v
Interrupt Handler
    |
    v
Acknowledge / Schedule Deferred Work
    |
    v
Return or Resume Execution
```

### Interrupt Vector Table

An interrupt vector table maps interrupt or exception identifiers to handler entry points.

### Top Half and Bottom Half

Some operating systems divide interrupt handling into:

- Immediate work that must execute quickly.
- Deferred work that can execute later.

Linux provides mechanisms such as softirqs, tasklets in legacy contexts, and threaded interrupts.

### Interrupt Priority

Systems may prioritize interrupts to ensure urgent events are handled promptly.

### Timer Interrupts

Timer events help the OS:
- Maintain time.
- Trigger scheduling decisions.
- Enforce timeouts.
- Support periodic tasks.

**Recall:** Interrupts handle asynchronous hardware events; exceptions handle synchronous execution events; traps often provide intentional control transfers.

---

## 10.16 Networking in Operating Systems

The OS provides network abstractions and implements or coordinates networking protocols.

### Network Stack

```text
+---------------------------+
| Application               |
+---------------------------+
| Socket API                |
+---------------------------+
| Transport Layer           |
| TCP / UDP                 |
+---------------------------+
| Network Layer             |
| IP                        |
+---------------------------+
| Link Layer                |
| Ethernet / Wi-Fi          |
+---------------------------+
| Network Interface Driver  |
+---------------------------+
| NIC Hardware              |
+---------------------------+
```

### Socket Abstraction

A socket is an endpoint for communication.

Common socket types:
- Stream sockets.
- Datagram sockets.
- Unix-domain sockets.
- Raw sockets.

### TCP vs UDP

| Property | TCP | UDP |
|---|---|---|
| Connection model | Connection-oriented | Connectionless |
| Reliability | Reliable ordered byte stream | No inherent delivery guarantee |
| Flow control | Yes | No built-in flow control |
| Congestion control | Yes | No built-in congestion control |
| Message boundaries | Not preserved | Datagram boundaries preserved |
| Typical use | Web, databases, file transfer | DNS, real-time media, specialized protocols |

### Network I/O Models

- Blocking I/O.
- Nonblocking I/O.
- I/O multiplexing.
- Asynchronous I/O.
- Completion-based I/O.

### I/O Multiplexing

Interfaces such as `select()`, `poll()`, and `epoll()` allow a process to monitor multiple file descriptors.

Other platforms provide mechanisms such as `kqueue` and IOCP.

### Network Buffering

The OS maintains buffers for:
- Incoming packets.
- Outgoing packets.
- TCP retransmission.
- Socket send and receive queues.

### Network Namespaces

Some operating systems, including Linux, provide network namespaces to isolate network interfaces, routing tables, and related networking resources.

**Recall:** The OS network stack exposes sockets and coordinates transport, IP, link-layer processing, and device drivers.

---

## 10.17 Security and Protection

OS security protects system resources from unauthorized access and misuse.

### Security Objectives

- Confidentiality.
- Integrity.
- Availability.
- Authentication.
- Authorization.
- Accountability.
- Isolation.

### Protection Domains

A protection domain defines the resources and operations available to an execution context.

### Access Control

Common models:

1. Discretionary Access Control (DAC).
2. Mandatory Access Control (MAC).
3. Role-Based Access Control (RBAC).
4. Attribute-Based Access Control (ABAC).

### User and Group Permissions

UNIX-like systems commonly associate files with:
- Owner.
- Group.
- Other users.

Permissions include:
- Read.
- Write.
- Execute.

### Privilege Separation

Applications should operate with the minimum privileges required.

### Process Isolation

Virtual address spaces, privilege levels, and access controls prevent processes from freely accessing one another's resources.

### Kernel Hardening

Common techniques:
- Address Space Layout Randomization (ASLR).
- Data Execution Prevention (DEP/NX).
- Stack canaries.
- Control-Flow Integrity (CFI).
- Kernel address-space isolation.
- Signed kernel modules.
- Secure Boot.
- Kernel lockdown mechanisms.
- Mandatory access control.
- Sandboxing.

### Sandboxing

Sandboxing restricts application access to system resources.

Examples:
- Linux namespaces and seccomp.
- Containers.
- Windows AppContainer.
- macOS sandboxing.
- WebAssembly runtime isolation.

### Secure Boot

Secure Boot establishes a chain of trust by verifying boot components before execution.

### Trusted Execution Environments

A Trusted Execution Environment (TEE) provides an isolated execution region with hardware-assisted security properties.

Examples include:
- ARM TrustZone.
- Intel SGX.
- AMD SEV family.

Their security guarantees and threat models differ.

### Containers vs Virtual Machines

| Property | Container | Virtual Machine |
|---|---|---|
| Kernel | Shares host kernel in common implementations | Guest kernel |
| Isolation | OS-level | Hardware-virtualization-based |
| Startup | Usually fast | Usually slower |
| Resource overhead | Often lower | Usually higher |
| Compatibility | Depends on host kernel/ABI | Supports separate guest OS |
| Security boundary | Depends on configuration and kernel | Hypervisor and hardware boundary |

**Recall:** OS security combines isolation, authentication, authorization, least privilege, and defense in depth.

---

## 10.18 Virtualization

Virtualization creates software abstractions of computing resources.

### Virtual Machine

A virtual machine emulates or virtualizes a computer system, allowing a guest OS to execute in an isolated environment.

### Hypervisor

A hypervisor manages virtual machines.

#### Type 1 Hypervisor

Runs directly on hardware.

Examples:
- VMware ESXi.
- Microsoft Hyper-V architecture.
- Xen.

#### Type 2 Hypervisor

Runs as software on a host operating system.

Examples:
- VirtualBox.
- VMware Workstation.

### Virtualization Architecture

```text
+-------------------------------+
| Guest Application             |
+-------------------------------+
| Guest Operating System        |
+-------------------------------+
| Virtual Hardware              |
+-------------------------------+
| Hypervisor                    |
+-------------------------------+
| Physical Hardware             |
+-------------------------------+
```

### Full Virtualization

The guest OS runs in a virtualized hardware environment.

### Para-Virtualization

The guest OS is aware of virtualization and uses specialized interfaces to cooperate with the hypervisor.

### Hardware-Assisted Virtualization

Processor extensions support virtualization operations.

Examples:
- Intel VT-x.
- AMD-V.
- ARM virtualization extensions.

### Containers

Containers isolate processes using OS-level mechanisms rather than running a separate kernel for each container.

Linux technologies:
- Namespaces.
- cgroups.
- Capabilities.
- Seccomp.
- Overlay filesystems.

### Container Architecture

```text
+--------------------+  +--------------------+
| Container A        |  | Container B        |
| Application        |  | Application        |
| Libraries          |  | Libraries          |
+--------------------+  +--------------------+
          |                       |
          +-----------+-----------+
                      |
              Host OS Kernel
                      |
                 Hardware
```

### Virtualization vs Containers

Virtual machines virtualize hardware; containers isolate workloads using operating-system mechanisms.

**Recall:** Virtualization enables multiple operating-system environments; containers provide lightweight isolation while sharing a kernel in common implementations.

---

## 10.19 Power and Energy Management

Power management controls energy consumption while maintaining required performance and responsiveness.

### Main Techniques

- Dynamic Voltage and Frequency Scaling (DVFS).
- CPU idle states.
- CPU frequency governors.
- Device power states.
- Sleep and hibernation.
- Runtime power management.
- Thermal management.
- Workload consolidation.

### DVFS

DVFS changes processor voltage and frequency according to workload and power constraints.

Dynamic power is approximately:

\[
P_{\text{dynamic}} = \alpha C V^2 f
\]

Where:
- \(\alpha\): Switching activity factor.
- \(C\): Effective capacitance.
- \(V\): Supply voltage.
- \(f\): Frequency.

### CPU Idle States

Processors can enter low-power states when idle.

Deeper idle states generally save more energy but may increase wake-up latency.

### Thermal Management

The OS and firmware may reduce frequency or power when temperatures exceed safe operating limits.

### Battery Management

Mobile operating systems coordinate:
- Background activity.
- CPU scheduling.
- Display power.
- Radio usage.
- Device sleep states.

**Recall:** Energy management is a resource-allocation problem involving performance, temperature, latency, and battery life.

---

## 10.20 Real-Time Operating Systems (RTOS)

A Real-Time Operating System is designed to provide predictable timing behavior for tasks with timing constraints.

Real-time computing is concerned with the correctness of both results and their timing.

### Real-Time Categories

| Category | Meaning |
|---|---|
| Hard real-time | Missing a deadline is unacceptable |
| Firm real-time | Late results have no practical value |
| Soft real-time | Late results reduce quality but may remain useful |

### RTOS Characteristics

- Predictable scheduling.
- Bounded interrupt latency.
- Deterministic synchronization.
- Priority-based scheduling.
- Low scheduling overhead.
- Precise timer support.
- Controlled memory behavior.

### Task States

Typical states:
- Ready.
- Running.
- Blocked.
- Suspended.
- Terminated.

### Real-Time Scheduling

#### Rate Monotonic Scheduling (RMS)

A fixed-priority scheduling algorithm that assigns higher priority to tasks with shorter periods.

#### Earliest Deadline First (EDF)

A dynamic-priority algorithm that schedules the task with the nearest absolute deadline.

### Priority Inversion

A high-priority task may be blocked by a lower-priority task holding a shared resource.

RTOS designs may use:
- Priority inheritance.
- Priority ceiling.
- Bounded critical sections.

### Interrupt Latency

The time between an interrupt event and the beginning of its handling.

### Jitter

Variation in the timing of periodic events or task execution.

### WCET

Worst-Case Execution Time is an upper bound on the execution time of a task under specified assumptions.

### RTOS Examples

- FreeRTOS.
- Zephyr.
- ThreadX.
- QNX.
- VxWorks.
- RTEMS.
- PREEMPT_RT Linux configurations.

### General-Purpose OS vs RTOS

| Property | General-purpose OS | RTOS |
|---|---|---|
| Primary objective | Throughput and responsiveness | Timing predictability |
| Scheduling | General-purpose policies | Deadline/priority-oriented |
| Latency | Variable | Designed to be bounded |
| Memory behavior | May be dynamic | Often constrained or preallocated |
| Typical use | Desktops, servers | Control, embedded systems |

**Recall:** Real-time does not necessarily mean fast; it means meeting timing requirements predictably.

---

## 10.21 Embedded Operating Systems

Embedded operating systems operate within dedicated devices with limited resources or specialized hardware.

### Characteristics

- Limited memory and CPU.
- Hardware-specific drivers.
- Power constraints.
- Deterministic behavior requirements.
- Long deployment lifetimes.
- Restricted user interfaces.
- Specialized communication protocols.

### Embedded OS Categories

1. Bare-metal firmware.
2. RTOS.
3. Embedded Linux.
4. Specialized embedded operating systems.
5. Safety-certified operating environments.

### Bare-Metal vs RTOS

| Property | Bare-metal | RTOS |
|---|---|---|
| Scheduler | Application-defined or absent | OS-managed |
| Task coordination | Manual | OS primitives |
| Memory footprint | Very small | Larger |
| Complexity | Can grow rapidly | Structured task model |
| Timing | Application-dependent | Designed for predictable scheduling |

### Common Embedded Components

- Bootloader.
- Board Support Package (BSP).
- Hardware Abstraction Layer (HAL).
- Device drivers.
- Scheduler.
- Interrupt service routines.
- Communication stacks.
- Firmware update mechanism.

### Embedded Linux

Common in:
- Routers.
- Industrial gateways.
- Automotive infotainment.
- Smart appliances.
- IoT gateways.
- POS and payment terminals.

### Device Tree

A device tree describes hardware configuration to the kernel, commonly in ARM and other embedded Linux platforms.

### Firmware Update

Secure firmware updates should consider:
- Image authenticity.
- Integrity verification.
- Version control.
- Rollback protection.
- Power-failure recovery.
- Atomic installation.
- Recovery mode.

**Recall:** Embedded OS design is shaped by hardware constraints, lifecycle, reliability, timing, and security requirements.

---

## 10.22 Operating-System Reliability and Fault Tolerance

Reliability engineering focuses on maintaining system correctness and availability despite failures.

### Failure Categories

- Hardware failure.
- Software defects.
- Memory corruption.
- Device failure.
- Power loss.
- Network failure.
- Resource exhaustion.
- Configuration errors.
- Security incidents.

### Fault-Tolerance Techniques

- Redundancy.
- Watchdogs.
- Checkpointing.
- Recovery partitions.
- Restartable services.
- Journaling.
- Transactional updates.
- Health monitoring.
- Graceful degradation.
- Failover.

### Watchdog Timer

A watchdog monitors system progress and can trigger recovery when expected activity stops.

### Checkpointing

A checkpoint records enough state to resume or recover from a failure.

### Crash Consistency

Crash consistency concerns whether stored data remains valid and recoverable after an unexpected interruption.

### Atomic Updates

An update should either complete successfully or leave the system in a recoverable prior state.

### Reliability Metrics

| Metric | Meaning |
|---|---|
| MTBF | Mean Time Between Failures |
| MTTF | Mean Time To Failure |
| MTTR | Mean Time To Repair |
| Availability | Fraction of time system is operational |
| Failure rate | Frequency of failures |

For a simplified repairable system:

\[
A = \frac{MTBF}{MTBF + MTTR}
\]

This approximation assumes a suitable steady-state model and consistent metric definitions.

**Recall:** Reliability requires prevention, detection, containment, recovery, and verification.

---

## 10.23 OS Observability and Performance Analysis

Operating-system observability helps identify resource bottlenecks and abnormal behavior.

### Core Metrics

#### CPU
- Utilization.
- Load average.
- Context switches.
- Interrupt rate.
- Scheduler latency.
- CPU frequency.

#### Memory
- Used and available RAM.
- Page faults.
- Swap activity.
- Cache usage.
- Memory pressure.
- Allocation failures.

#### Storage
- IOPS.
- Throughput.
- Latency.
- Queue depth.
- Read/write errors.
- Filesystem utilization.

#### Network
- Throughput.
- Packet loss.
- Retransmissions.
- Socket states.
- Connection count.
- Interface errors.

### Linux Observability Tools

| Tool | Purpose |
|---|---|
| `top` | Process and CPU overview |
| `htop` | Interactive process monitoring |
| `ps` | Process information |
| `free` | Memory statistics |
| `vmstat` | System and memory statistics |
| `iostat` | Storage performance |
| `mpstat` | CPU statistics |
| `pidstat` | Per-process statistics |
| `sar` | Historical performance data |
| `strace` | System-call tracing |
| `perf` | Performance profiling |
| `dmesg` | Kernel messages |
| `journalctl` | System logs |
| `ss` | Socket statistics |
| `lsof` | Open files and resources |
| `ftrace` | Kernel tracing |
| `bpftrace` | Dynamic tracing using eBPF |

### Windows Observability

- Task Manager.
- Resource Monitor.
- Performance Monitor.
- Event Viewer.
- Process Explorer.
- Windows Performance Recorder.
- Windows Performance Analyzer.

### Performance Investigation Workflow

```text
Observe Symptom
      |
      v
Identify Resource Domain
      |
      v
Collect Measurements
      |
      v
Locate Bottleneck
      |
      v
Form Hypothesis
      |
      v
Apply Controlled Change
      |
      v
Benchmark Again
      |
      v
Verify Improvement
```

### Common Bottlenecks

- CPU saturation.
- Memory pressure.
- Excessive paging.
- Storage latency.
- Network congestion.
- Lock contention.
- Excessive context switching.
- Interrupt storms.
- Cache misses.

**Recall:** Measure before optimizing; distinguish CPU, memory, storage, network, and synchronization bottlenecks.

---

## 10.24 Modern Operating-System Frontiers

Operating systems continue to evolve around security, heterogeneous hardware, virtualization, energy efficiency, and increasingly automated resource management.

### 1. Rust in Operating Systems

Rust offers memory-safety properties that can reduce classes of memory-corruption vulnerabilities.

Potential benefits:
- Ownership-based memory management.
- Borrow checking.
- Safer concurrency.
- Explicit unsafe boundaries.
- Strong type-system guarantees.

Challenges:
- Kernel integration.
- Low-level hardware interfaces.
- Unsafe code auditing.
- Runtime and ABI compatibility.
- Legacy subsystem interoperability.

Linux has incorporated Rust support for selected kernel development, while other OS projects explore memory-safe kernel architectures.

### 2. Memory-Safe Kernel Engineering

A major direction is reducing vulnerabilities caused by:
- Use-after-free.
- Buffer overflows.
- Double frees.
- Data races.
- Invalid pointer operations.

Strategies include:
- Memory-safe languages.
- Static analysis.
- Runtime checking.
- Capability-based design.
- Formal verification.
- Safer subsystem interfaces.

### 3. Confidential Computing

Confidential computing aims to protect data while it is being processed, using hardware-assisted isolation and attestation.

Important concepts:
- Trusted Execution Environments.
- Memory encryption.
- Remote attestation.
- Secure boot chains.
- Confidential virtual machines.

### 4. Heterogeneous Computing

Modern systems combine:
- CPUs.
- GPUs.
- NPUs.
- DSPs.
- FPGAs.
- Specialized accelerators.

OS and runtime responsibilities increasingly include:
- Device discovery.
- Scheduling.
- Memory sharing.
- Power management.
- Workload placement.
- Accelerator isolation.

### 5. eBPF and Programmable Kernels

eBPF allows verified programs to execute in controlled kernel contexts.

Use cases:
- Network observability.
- Security monitoring.
- Performance tracing.
- Traffic control.
- Runtime diagnostics.

It enables programmable system behavior without requiring a custom kernel module for every use case.

### 6. Unikernels and Specialized Operating Environments

Unikernels and specialized runtime environments aim to reduce deployment size and attack surface for narrowly defined workloads.

Potential applications:
- Cloud services.
- Edge computing.
- Embedded workloads.
- Security-sensitive services.

### 7. Microkernel and Capability-Based Security

Capability-based systems aim to provide fine-grained authority over resources.

Important ideas:
- Least authority.
- Explicit capability passing.
- Strong isolation.
- Small trusted computing base.
- Verifiable security boundaries.

### 8. Formal Verification

Formal methods aim to prove properties of OS components.

Examples of target properties:
- Memory safety.
- Isolation.
- Access-control correctness.
- Absence of certain classes of concurrency errors.
- Functional correctness.

Projects such as seL4 demonstrate that formal verification can be applied to production-oriented kernel designs, although the proof scope and assumptions must always be considered.

### 9. Persistent Memory and New Storage Architectures

Emerging memory and storage designs challenge the traditional distinction between volatile memory and persistent storage.

Research and engineering topics include:
- Persistent-memory programming.
- Crash consistency.
- Durable transactions.
- Memory-mapped persistent data.
- Storage-class memory concepts.

### 10. Cloud-Native Operating Environments

Modern operating systems increasingly support:
- Container workloads.
- Lightweight virtual machines.
- Workload isolation.
- Resource quotas.
- Cluster orchestration.
- Immutable infrastructure.
- Automated recovery.

### 11. Agent-Assisted System Administration

AI-assisted tools can help administrators:
- Interpret system telemetry.
- Correlate logs and metrics.
- Identify likely bottlenecks.
- Suggest configuration changes.
- Summarize incidents.
- Generate diagnostic workflows.

However, autonomous system-level agents require strict controls:
- Least privilege.
- Human approval for high-impact operations.
- Auditable actions.
- Policy enforcement.
- Sandboxing.
- Rollback mechanisms.
- Protection against prompt injection and malicious telemetry.

### 12. Agentized OS and Cognitive Resource Management

A research direction is integrating AI-driven planning into system management.

Potential responsibilities:
- Workload placement.
- Resource allocation.
- Power optimization.
- Adaptive scheduling.
- Predictive maintenance.
- Failure diagnosis.
- Application-aware optimization.

This should be understood as an emerging design direction rather than an established general-purpose OS architecture.

**Recall:** Modern OS research is increasingly concerned with memory safety, isolation, heterogeneous hardware, confidential execution, formal verification, and intelligent resource management.

---

## 10.25 Practical Laboratory and Mastery

Theoretical knowledge becomes useful when connected to real system behavior.

### Laboratory 1 — Process Inspection

Explore:
- Process IDs.
- Parent-child relationships.
- Process states.
- CPU and memory usage.
- Open file descriptors.

Linux tools:
- `ps`
- `top`
- `htop`
- `/proc`

### Laboratory 2 — Thread Inspection

Explore:
- Thread creation.
- Thread IDs.
- Thread scheduling.
- Shared memory.
- Thread-local storage.

Tools:
- `ps -T`
- `/proc/<pid>/task`
- `top -H`

### Laboratory 3 — System Calls

Trace a simple application and identify:
- File operations.
- Memory mappings.
- Process creation.
- Network calls.
- Error returns.

Tool:
- `strace`

### Laboratory 4 — Memory Management

Investigate:
- Virtual memory maps.
- Resident memory.
- Page faults.
- Shared libraries.
- Memory mappings.

Tools:
- `pmap`
- `/proc/<pid>/maps`
- `vmstat`

### Laboratory 5 — File-System Exploration

Explore:
- Inodes.
- File permissions.
- Mount points.
- Filesystem types.
- Disk usage.
- Open file handles.

Tools:
- `stat`
- `df`
- `du`
- `findmnt`
- `lsof`

### Laboratory 6 — I/O and Device Management

Investigate:
- Device files.
- Driver messages.
- Interrupt statistics.
- Block-device behavior.
- DMA concepts.

Tools:
- `lsblk`
- `dmesg`
- `/proc/interrupts`
- `iostat`

### Laboratory 7 — Scheduling and Performance

Explore:
- CPU utilization.
- Scheduling priority.
- Context switches.
- CPU affinity.
- Load averages.

Tools:
- `nice`
- `renice`
- `taskset`
- `pidstat`
- `perf`

### Laboratory 8 — IPC

Implement or inspect:
- Pipes.
- Named pipes.
- Shared memory.
- Unix-domain sockets.
- TCP sockets.

Compare latency, throughput, and synchronization requirements.

### Laboratory 9 — Virtualization and Containers

Explore:
- Virtual machines.
- Container namespaces.
- cgroups.
- Filesystem layers.
- Resource limits.
- Process isolation.

Tools:
- KVM.
- QEMU.
- Docker or Podman.
- `unshare`
- `nsenter`

### Laboratory 10 — Embedded OS

Explore:
- Bootloader stages.
- Device trees.
- UART console.
- GPIO.
- Interrupt handling.
- RTOS tasks.
- Timer-driven scheduling.

Tools and platforms:
- QEMU.
- Zephyr.
- FreeRTOS.
- Embedded Linux.
- Renode.

### Mastery Checklist

- [ ] Explain the difference between kernel and operating system.
- [ ] Compare monolithic, microkernel, and hybrid architectures.
- [ ] Explain user mode and kernel mode.
- [ ] Describe system calls and their execution path.
- [ ] Explain bootloader and kernel initialization.
- [ ] Differentiate processes and threads.
- [ ] Explain process states and context switching.
- [ ] Compare CPU scheduling algorithms.
- [ ] Explain IPC mechanisms.
- [ ] Identify race conditions and synchronization problems.
- [ ] Explain virtual memory, paging, and page faults.
- [ ] Compare internal and external fragmentation.
- [ ] Explain file-system structures and allocation methods.
- [ ] Describe device drivers, interrupts, and DMA.
- [ ] Explain OS networking abstractions.
- [ ] Understand OS security and protection mechanisms.
- [ ] Compare containers and virtual machines.
- [ ] Explain RTOS scheduling and timing constraints.
- [ ] Use OS observability tools to investigate bottlenecks.
- [ ] Understand modern OS research directions.

---

## 10.26 Key Concepts — Quick Revision

| Concept | Essential meaning |
|---|---|
| Operating System | Resource manager and abstraction layer |
| Kernel | Privileged core of the OS |
| System Call | Controlled request for kernel service |
| Process | Isolated execution instance |
| Thread | Execution unit within a process |
| PCB | Process-management information structure |
| Scheduler | Selects tasks for CPU execution |
| Context Switch | Switches CPU execution context |
| IPC | Communication between processes |
| Mutex | Mutual-exclusion synchronization |
| Semaphore | Permit-count synchronization |
| Deadlock | Indefinite circular resource waiting |
| Virtual Memory | Abstract address space |
| Paging | Divides memory into pages and frames |
| TLB | Cache for address translations |
| Page Fault | Exception requiring memory-management handling |
| File System | Persistent-data organization |
| Inode | UNIX-like file metadata structure |
| VFS | Common interface to filesystem implementations |
| Device Driver | Software interface to hardware |
| Interrupt | Asynchronous event notification |
| Exception | Synchronous execution event |
| DMA | Device-assisted memory transfer |
| Hypervisor | Virtual-machine manager |
| Container | OS-level isolated workload |
| RTOS | Predictable timing-oriented OS |
| Secure Boot | Verification of boot components |
| eBPF | Verified programmable kernel execution technology |

**Core principle:** An operating system coordinates computation, memory, storage, devices, communication, and security while providing controlled abstractions over hardware.

---

## 10.27 Transition to the Next Topic

**Next: 11 · CONCURRENCY & PARALLELISM**

Operating systems provide the mechanisms for process and thread execution, scheduling, synchronization, and resource sharing. Concurrency and parallelism examine these mechanisms more deeply, including:

- Concurrent execution models.
- Multithreading and task scheduling.
- Synchronization and atomic operations.
- Memory models and happens-before relationships.
- Deadlocks, livelocks, and starvation.
- Lock-free and wait-free algorithms.
- Parallel programming models.
- CPU, GPU, and heterogeneous execution.
- Performance, scalability, and distributed coordination.