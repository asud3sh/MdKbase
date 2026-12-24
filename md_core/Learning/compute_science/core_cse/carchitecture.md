# 9 · COMPUTER ARCHITECTURE

Computer architecture describes the organization, design, behavior, and implementation of computer systems. It explains how software instructions are translated into hardware operations, how processors execute instructions, how memory and storage are organized, and how hardware components communicate.

It connects programming languages, compilers, operating systems, digital logic, and physical hardware.

---

## 9.1 Foundations of Computer Architecture

### Computer Architecture vs Computer Organization

**Computer Architecture**

- Defines the programmer-visible properties of a computer system.
- Includes instruction sets, registers, addressing modes, data types, memory models, and execution behavior.
- Describes *what* a computer does.

**Computer Organization**

- Describes how architectural features are implemented internally.
- Includes pipelines, caches, buses, control units, execution units, and physical interconnections.
- Describes *how* a computer does it.

| Concept | Architecture | Organization |
| --- | --- | --- |
| Instruction set | Defines available instructions | Defines how instructions execute |
| Registers | Defines visible registers | Defines physical implementation |
| Memory | Defines address space and semantics | Defines cache and memory hierarchy |
| Arithmetic | Defines operations and data types | Defines ALU and execution units |
| Performance | Defines architectural capabilities | Determines implementation efficiency |

### Computer System Abstraction

A computer system can be understood through multiple abstraction layers:

```text
+--------------------------------------+
| Applications                         |
+--------------------------------------+
| Programming Languages                |
+--------------------------------------+
| Compiler / Interpreter               |
+--------------------------------------+
| Instruction Set Architecture (ISA)   |
+--------------------------------------+
| Microarchitecture                    |
+--------------------------------------+
| Digital Logic                        |
+--------------------------------------+
| Transistors and Semiconductor        |
+--------------------------------------+
```

Each layer provides an abstraction over the implementation beneath it.

### Stored-Program Concept

The stored-program architecture stores both instructions and data in memory.

The processor:

1. Fetches an instruction.
2. Decodes its meaning.
3. Executes the required operation.
4. Stores or forwards the result.
5. Continues with the next instruction unless control flow changes.

This is the foundation of most general-purpose computing systems.

### Major Computer Components

| Component | Responsibility |
| --- | --- |
| CPU | Executes instructions |
| ALU | Performs arithmetic and logic |
| Control Unit | Coordinates instruction execution |
| Registers | Provide fast internal storage |
| Cache | Reduces memory access latency |
| RAM | Stores active programs and data |
| ROM / Flash | Stores firmware and persistent instructions |
| Storage | Provides long-term data persistence |
| I/O Controller | Manages peripheral communication |
| System Interconnect | Connects system components |
| GPU / Accelerator | Executes specialized parallel workloads |

### Von Neumann Architecture

A traditional stored-program model in which instructions and data share a common memory and communication path.

```text
          +----------------------+
          |         CPU          |
          |                      |
          |  +------+  +------+  |
          |  | ALU  |  |  CU  |  |
          |  +------+  +------+  |
          |     Registers        |
          +----------+-----------+
                     |
             System Interconnect
                     |
          +----------+-----------+
          |                      |
     +---------+           +---------+
     | Memory  |           |   I/O   |
     +---------+           +---------+
```

**Advantages**

- Simple and flexible design.
- Programs can be stored and modified in memory.
- Supports general-purpose computation.

**Limitations**

- Instruction and data transfers compete for memory bandwidth.
- Memory latency can limit processor performance.
- Known as the Von Neumann bottleneck.

### Harvard Architecture

Uses physically or logically separate instruction and data memories and pathways.

```text
           +----------------+
           |      CPU       |
           +-------+--------+
                   |
          +--------+--------+
          |                 |
   Instruction Path     Data Path
          |                 |
   +-------------+    +-------------+
   | Code Memory |    | Data Memory |
   +-------------+    +-------------+
```

**Advantages**

- Instruction fetch and data access can occur simultaneously.
- Different memory technologies and widths can be used.
- Useful in DSPs and microcontrollers.

**Modified Harvard Architecture**

- Uses a unified main memory but separate instruction and data caches.
- Common in modern processors.

---

## 9.2 Number Systems and Data Representation

Computers represent information using binary states.

### Number Systems

| System | Base | Digits |
| --- | ---: | --- |
| Binary | 2 | 0, 1 |
| Octal | 8 | 0–7 |
| Decimal | 10 | 0–9 |
| Hexadecimal | 16 | 0–9, A–F |

### Binary Representation

A binary number represents a sum of powers of two.

\[
1011_2 = 1(2^3)+0(2^2)+1(2^1)+1(2^0)=11_{10}
\]

### Binary Units

| Unit | Size |
| --- | ---: |
| Bit | 1 binary digit |
| Nibble | 4 bits |
| Byte | 8 bits |
| Word | Architecture-dependent |
| Kilobyte (KB) | 1,000 bytes |
| Kibibyte (KiB) | 1,024 bytes |
| Megabyte (MB) | 1,000,000 bytes |
| Mebibyte (MiB) | 1,048,576 bytes |
| Gigabyte (GB) | 1,000,000,000 bytes |
| Gibibyte (GiB) | 1,073,741,824 bytes |

### Signed Integer Representation

#### Sign-Magnitude

The most significant bit represents the sign; remaining bits represent magnitude.

- `0` indicates positive.
- `1` indicates negative.
- Has positive and negative zero.
- Rarely used for general-purpose integer arithmetic.

#### One's Complement

Negative values are represented by inverting every bit.

- Has two representations of zero.
- Requires special handling in arithmetic.

#### Two's Complement

The standard representation for signed integers in most modern general-purpose processors.

To calculate the negative representation:

1. Invert all bits.
2. Add one.

For an (n)-bit signed integer:

$$
Range = -2^{n-1} \text{ to } 2^{n-1}-1
$$

For 8 bits:

$$
-128 \text{ to } 127
$$

**Advantages**

- Single representation of zero.
- Efficient addition and subtraction.
- Simplifies hardware arithmetic.

### Unsigned Integers

For an (n)-bit unsigned integer:

$$
Range = 0 \text{ to } 2^n-1
$$

Overflow occurs when a result exceeds the representable range.

### Floating-Point Representation

Most modern systems use IEEE 754 floating-point formats.

A floating-point number is represented conceptually as:

$$
(-1)^s \times 1.f \times 2^{e-bias}
$$

Where:

- $(s)$: sign bit.
- $(f)$: fraction/significand field.
- $(e)$: stored exponent.
- (bias): exponent bias.

Common formats:

| Format | Total Bits | Typical Use |
| --- | ---: | --- |
| Binary16 | 16 | ML and graphics |
| Bfloat16 | 16 | Machine learning |
| Binary32 | 32 | Single precision |
| Binary64 | 64 | Double precision |
| Binary128 | 128 | Extended precision |

**Important properties**

- Finite precision.
- Rounding errors.
- Positive and negative zero.
- Infinity.
- NaN (Not a Number).
- Subnormal numbers.

Floating-point arithmetic is not generally associative:

$(a+b)+c \neq a+(b+c)$

This matters in numerical computing, parallel reductions, financial calculations, and compiler optimization.

### Character Encoding

| Encoding | Description |
| --- | --- |
| ASCII | Traditional 7-bit character encoding |
| Extended ASCII | Informal family of 8-bit encodings |
| Unicode | Universal character repertoire |
| UTF-8 | Variable-length Unicode encoding |
| UTF-16 | Unicode encoding using 16-bit code units |
| UTF-32 | Fixed-width 32-bit code units |

**UTF-8**

- Uses one to four bytes per Unicode code point.
- ASCII-compatible.
- Widely used in modern software and web systems.

### Endianness

Defines the byte order used to represent multi-byte values in memory.

**Big-endian**

- Most significant byte stored first.

**Little-endian**

- Least significant byte stored first.

Example: storing `0x12345678`.

```text
Address:       A0   A1   A2   A3

Big-endian:    12   34   56   78
Little-endian: 78   56   34   12
```

**Why it matters**

- Network protocols.
- Binary file formats.
- Embedded systems.
- Cross-platform data exchange.
- Memory inspection and debugging.

Network byte order conventionally uses big-endian representation for multi-byte protocol fields.

### Data Alignment and Padding

Processors and ABIs often impose alignment requirements on data.

Example:

```c
struct Example {
    char a;
    int b;
};
```

A compiler may insert padding between fields to align `b`.

```text
Byte offset:

0       1   2   3   4   5   6   7
+-------+---+---+---+---------------+
|   a   | Padding |       b         |
+-------+---+---+---+---------------+
```

Actual layout depends on the ABI, compiler, and target architecture.

**Key concepts**

- Alignment.
- Padding.
- Structure layout.
- Packed structures.
- Cache-line alignment.
- False sharing.

---

## 9.3 Digital Logic and Boolean Foundations

Digital processors are constructed from logic circuits that operate on discrete electrical states.

### Logic Levels

A digital circuit typically interprets voltage ranges as logical values:

- LOW: logical 0.
- HIGH: logical 1.

The exact voltage thresholds depend on the technology and interface standard.

### Boolean Algebra

Boolean variables take values:

$$
A \in \{0,1\}
$$

Fundamental operations:

| Operation | Symbol | Meaning |
| --- | --- | --- |
| AND | $(A \cdot B)$ | True if both are true |
| OR | $(A+B)$ | True if at least one is true |
| NOT | $(\overline{A})$ | Inverts value |
| XOR | $(A \oplus B)$ | True if inputs differ |
| NAND | $(\overline{AB})$ | Inverted AND |
| NOR | $(\overline{A+B})$ | Inverted OR |

### Logic Gates

<text> </text>

```text
AND:                     OR:

A ----\                  A ----\
       AND ---- Y               OR ----- Y
B ----/                  B ----/


NOT:

A -------- NOT -------- Y


XOR:

A ----\
       XOR ------------ Y
B ----/
```

### Truth Tables

| A | B | AND | OR | XOR | NAND | NOR |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |

### Combinational Logic

Output depends only on current input values.

Examples:

- Adders.
- Multiplexers.
- Decoders.
- Encoders.
- Comparators.
- Arithmetic logic units.

### Sequential Logic

Output depends on current inputs and stored state.

Examples:

- Latches.
- Flip-flops.
- Counters.
- Registers.
- Finite-state machines.

### Latches and Flip-Flops

**Latch**

- Level-sensitive storage element.
- Output may change while the enable signal is active.

**Flip-Flop**

- Edge-triggered storage element.
- Commonly updates on a clock edge.

Common types:

- SR flip-flop.
- D flip-flop.
- JK flip-flop.
- T flip-flop.

### Registers

A register is a collection of flip-flops used to store a multi-bit value.

Examples:

- General-purpose registers.
- Program counter.
- Instruction register.
- Status register.
- Stack pointer.

### Combinational vs Sequential Logic

| Property | Combinational | Sequential |
| --- | --- | --- |
| Output depends on | Current inputs | Inputs and state |
| Memory | No internal state | Stores state |
| Clock | Usually unnecessary | Often clock-driven |
| Examples | ALU, mux | Registers, counters |

### Timing Concepts

- Clock period: time between consecutive clock edges.
- Clock frequency: number of cycles per second.
- Propagation delay: time for a signal to propagate through a circuit.
- Setup time: time input must remain stable before a clock edge.
- Hold time: time input must remain stable after a clock edge.
- Clock skew: difference in clock arrival times across circuit elements.
- Metastability: uncertain temporary state caused by timing violations, especially in asynchronous interfaces.

---

## 9.4 Instruction Set Architecture (ISA)

An Instruction Set Architecture defines the interface between software and processor hardware.

It specifies the instructions and architectural behavior visible to programs.

### ISA Components

- Instruction formats.
- Opcodes.
- Registers.
- Data types.
- Addressing modes.
- Memory access rules.
- Exception behavior.
- Privilege levels.
- Atomic operations.
- Memory consistency model.

### Instruction Categories

| Category | Purpose | Examples |
| --- | --- | --- |
| Data Transfer | Move data | LOAD, STORE, MOV |
| Arithmetic | Numeric operations | ADD, SUB, MUL |
| Logical | Boolean operations | AND, OR, XOR |
| Comparison | Compare values | CMP, TEST |
| Control Flow | Change execution path | JMP, CALL, RET |
| Shift / Rotate | Bit manipulation | SHL, SHR, ROL |
| Floating Point | Floating-point operations | FADD, FMUL |
| Atomic | Synchronization | CAS, AMO |
| System | Privileged operations | SYSCALL, CSR operations |

### Instruction Format

A simplified instruction can contain:

```text
+----------+----------+----------+----------+
|  Opcode  | Operand1 | Operand2 | Operand3 |
+----------+----------+----------+----------+
```

The exact instruction encoding depends on the ISA.

### Instruction Execution Cycle

```text
        +----------------+
        |     FETCH      |
        +-------+--------+
                |
                v
        +----------------+
        |     DECODE     |
        +-------+--------+
                |
                v
        +----------------+
        |     EXECUTE    |
        +-------+--------+
                |
                v
        +----------------+
        | MEMORY ACCESS  |
        +-------+--------+
                |
                v
        +----------------+
        | WRITE BACK     |
        +-------+--------+
                |
                v
          Next Instruction
```

Not every instruction uses every stage. Modern processors overlap many instructions through pipelining.

### Instruction Set Design Principles

- Simplicity and regularity.
- Efficient encoding.
- Efficient execution.
- Compatibility.
- Compiler friendliness.
- Power efficiency.
- Extensibility.

### CISC — Complex Instruction Set Computer

CISC architectures provide relatively complex instruction sets, often including instructions that perform multiple lower-level operations.

Characteristics:

- Variable-length instruction formats are common.
- Many addressing modes.
- Complex instruction semantics.
- Historically strong emphasis on code density.

Examples:

- x86.
- x86-64.

Modern x86 processors commonly translate complex instructions into simpler internal micro-operations.

### RISC — Reduced Instruction Set Computer

RISC architectures generally emphasize simpler, regular instructions and a load/store model.

Characteristics:

- Register-oriented operations.
- Separate load and store instructions.
- Regular instruction formats in many designs.
- Large register files in common implementations.
- Compiler-friendly instruction selection.

Examples:

- ARM.
- RISC-V.
- MIPS.
- Power ISA.

**Important:** Modern RISC and CISC processors have converged in many microarchitectural techniques. The distinction is primarily about ISA design philosophy, not a guarantee of performance.

### CISC vs RISC

| Feature | CISC | RISC |
| --- | --- | --- |
| Instruction complexity | Often more complex | Generally simpler |
| Instruction length | Often variable | Often regular or fixed |
| Memory operations | May be integrated into instructions | Usually explicit load/store |
| Decoding | Can be complex | Often more regular |
| Examples | x86-64 | ARM, RISC-V |

---

## 9.5 CPU Architecture

The Central Processing Unit executes program instructions and coordinates system operations.

### Main CPU Components

```text
+------------------------------------------------+
|                     CPU                        |
|                                                |
|  +-------------+       +-------------------+   |
|  | Control Unit|       | Register File     |   |
|  +-------------+       +-------------------+   |
|                                                |
|  +-------------+       +-------------------+   |
|  |     ALU     |       | Floating Point    |   |
|  |             |       | Unit (FPU)        |   |
|  +-------------+       +-------------------+   |
|                                                |
|  +------------------------------------------+  |
|  | Load / Store Units and Execution Units   |  |
|  +------------------------------------------+  |
|                                                |
|  +------------------------------------------+  |
|  | Cache Interface / Interconnect           |  |
|  +------------------------------------------+  |
+------------------------------------------------+
```

### Arithmetic Logic Unit (ALU)

Performs:

- Integer addition and subtraction.
- Bitwise operations.
- Comparisons.
- Shifts and rotations.
- Address calculations.

### Floating-Point Unit (FPU)

Performs floating-point operations:

- Addition.
- Subtraction.
- Multiplication.
- Division.
- Square root.
- Floating-point conversions.

### Control Unit

Responsible for coordinating instruction execution.

Functions:

- Instruction decoding.
- Control signal generation.
- Execution sequencing.
- Exception coordination.
- Pipeline control.

### CPU Registers

Registers are small, high-speed storage locations inside the processor.

| Register | Purpose |
| --- | --- |
| Program Counter (PC) | Address of next instruction or current control-flow position |
| Instruction Register (IR) | Holds an instruction in simple CPU models |
| Stack Pointer (SP) | Points to the current stack position |
| General-Purpose Registers | Store operands and results |
| Status Register | Stores condition and control flags |
| Base / Index Registers | Assist address calculations |
| Floating-Point Registers | Store floating-point values |
| Vector Registers | Store packed data for SIMD operations |

Some architectures do not expose a conventional instruction register as an architectural register.

### Condition Flags

Common flags include:

- Zero flag.
- Carry flag.
- Sign or negative flag.
- Overflow flag.
- Parity flag.

They support comparisons, arithmetic, and conditional control flow.

### CPU Cores and Threads

**Core**

- A physical processing unit capable of executing instruction streams.

**Hardware Thread**

- A logical execution context exposed by a processor.
- Multiple hardware threads may share execution resources.

**Simultaneous Multithreading (SMT)**

- Allows multiple hardware threads to share one physical core's resources.
- Can improve utilization when one thread is stalled.
- Does not guarantee twice the performance.

---

## 9.6 CPU Performance Fundamentals

### Clock Frequency

Clock frequency represents the number of clock cycles per second.

$$
Frequency = \frac{1}{Clock\ Period}
$$

Example:

$$
3GHz = 3 \times 10^9 \text{ cycles/second}
$$

Higher clock frequency does not automatically mean higher performance.

### Instructions Per Cycle (IPC)

IPC measures the average number of instructions completed per clock cycle.

$$
IPC = \frac{Instructions\ Retired}{Clock\ Cycles}
$$

### Cycles Per Instruction (CPI)

$$
CPI = \frac{Clock\ Cycles}{Instructions\ Executed}
$$

For a simple single-issue model:

$$
IPC \approx \frac{1}{CPI}
$$

For modern out-of-order processors, aggregate IPC can exceed 1.

### CPU Execution Time

$$
CPU\ Time = Instruction\ Count \times CPI \times Clock\ Cycle\ Time
$$

Or:

$$
CPU\ Time =
\frac{Instruction\ Count \times CPI}{Clock\ Frequency}
$$

### Amdahl's Law

Describes the maximum theoretical speedup when only part of a program is improved.

$$
Speedup =
\frac{1}{(1-P)+\frac{P}{S}}
$$

Where:

- $(P)$: fraction of execution time improved.
- $(S)$: speedup of the improved portion.

Even extremely fast optimization of a small fraction of a workload has limited overall impact.

### CPU Performance Factors

- Clock frequency.
- IPC.
- Instruction count.
- Cache hit rate.
- Branch prediction accuracy.
- Memory latency.
- Memory bandwidth.
- Pipeline efficiency.
- Parallelism.
- Power and thermal constraints.
- Compiler optimization.

### Benchmarking Concepts

**Latency**

- Time required to complete an operation.

**Throughput**

- Number of operations completed per unit of time.

**Bandwidth**

- Amount of data transferred per unit of time.

**Benchmark considerations**

- Warm-up and initialization.
- Input distribution.
- Cache state.
- Compiler flags.
- CPU frequency scaling.
- Thermal throttling.
- Background processes.
- Measurement variance.
- Correctness verification.

---

## 9.7 Instruction Pipelining

Pipelining overlaps the execution of multiple instructions by dividing instruction processing into stages.

### Classic Five-Stage Pipeline

| Stage | Name | Responsibility |
| --- | --- | --- |
| IF | Instruction Fetch | Fetch instruction |
| ID | Instruction Decode | Decode and read operands |
| EX | Execute | Perform operation |
| MEM | Memory Access | Read or write memory |
| WB | Write Back | Store result |

### Pipeline Diagram

```text
Cycle       1    2    3    4    5    6    7

Instr 1    IF   ID   EX   MEM  WB
Instr 2         IF   ID   EX   MEM  WB
Instr 3              IF   ID   EX   MEM  WB
Instr 4                   IF   ID   EX   MEM  WB
Instr 5                        IF   ID   EX   MEM  WB
```

After the pipeline fills, ideally one instruction completes per cycle in this simplified model.

### Pipeline Hazards

A hazard prevents an instruction from executing in its intended cycle.

#### Structural Hazard

Occurs when multiple instructions need the same hardware resource simultaneously.

Example:

- Two instructions require a single memory port.

Solutions:

- Duplicate resources.
- Multi-ported structures.
- Scheduling.
- Stalling.

#### Data Hazard

Occurs when an instruction depends on the result of another instruction.

Types:

| Hazard | Meaning |
| --- | --- |
| RAW | Read After Write |
| WAR | Write After Read |
| WAW | Write After Write |

**RAW Example**

```text
I1: R1 = R2 + R3
I2: R4 = R1 + R5
```

Instruction 2 needs the result produced by instruction 1.

Solutions:

- Forwarding / bypassing.
- Pipeline stalls.
- Instruction scheduling.
- Register renaming for certain dependencies.

#### Control Hazard

Occurs when the processor encounters a branch or other control-flow instruction whose next execution path is uncertain.

Solutions:

- Branch prediction.
- Speculative execution.
- Branch target buffers.
- Pipeline flushing.

### Pipeline Stalling

A stall inserts idle cycles when a required value or resource is unavailable.

```text
Cycle       1    2    3    4    5    6

Instr 1    IF   ID   EX   MEM  WB
Instr 2         IF   ID   --   EX   MEM
```

### Pipeline Flushing

Instructions fetched along an incorrect speculative path are discarded.

### Superscalar Execution

A superscalar processor can issue or execute multiple instructions in one clock cycle using multiple execution resources.

### Out-of-Order Execution

Instructions may execute in an order different from the program's original instruction order when dependencies and architectural rules permit.

Typical stages:

1. Decode.
2. Rename registers.
3. Dispatch.
4. Issue ready operations.
5. Execute.
6. Retire in architectural order.

### Register Renaming

Maps architectural registers to physical registers to remove false dependencies.

- Removes WAR dependencies.
- Removes WAW dependencies.
- Does not remove true RAW dependencies.

### Reorder Buffer (ROB)

Tracks in-flight instructions and supports precise architectural state updates.

- Instructions can execute out of order.
- Results are committed in program order.
- Exceptions can be handled precisely.

---

## 9.8 Branch Prediction and Speculative Execution

### Branch Prediction

Predicts the outcome and destination of control-flow instructions before the outcome is known.

**Static prediction**

- Uses fixed rules.
- Does not rely on runtime history.

**Dynamic prediction**

- Uses execution history.
- Adapts to observed behavior.

### Prediction Structures

| Structure | Purpose |
| --- | --- |
| Branch History Table | Stores branch behavior history |
| Branch Target Buffer | Predicts branch destinations |
| Return Address Stack | Predicts return targets |
| Pattern History Table | Tracks branch patterns |
| Global History Register | Tracks recent branch outcomes |

### One-Bit Predictor

Predicts the same outcome as the previous execution.

### Two-Bit Saturating Predictor

Uses four states:

```text
Strongly Not Taken
        |
        v
Weakly Not Taken
        |
        v
Weakly Taken
        |
        v
Strongly Taken
```

The prediction usually changes direction only after multiple contradictory observations.

### Speculative Execution

The processor executes instructions before knowing whether the predicted control path is correct.

**Benefits**

- Reduces branch-related stalls.
- Improves instruction-level parallelism.
- Increases resource utilization.

**Risks**

- Incorrect predictions waste work.
- Speculative microarchitectural state can create side channels.
- Security vulnerabilities can arise when secret-dependent behavior influences observable microarchitectural effects.

### Spectre and Meltdown

Major examples demonstrating that architectural correctness does not necessarily prevent information leakage through microarchitectural side channels.

**Spectre**

- Exploits speculative execution and prediction behavior to expose information through side channels.

**Meltdown**

- Exploited transient execution behavior in affected processors to expose protected data under specific conditions.

Mitigations include:

- Hardware updates.
- Microcode updates.
- Compiler transformations.
- Operating-system isolation.
- Speculation barriers where appropriate.
- Restricting sensitive data exposure.

---

## 9.9 Memory Hierarchy

Computer memory is organized into levels with different capacities, speeds, and costs.

### Memory Hierarchy

```text
           Fastest / Smallest
                   |
              +---------+
              |Registers|
              +---------+
                   |
              +---------+
              | L1 Cache|
              +---------+
                   |
              +---------+
              | L2 Cache|
              +---------+
                   |
              +---------+
              | L3 Cache|
              +---------+
                   |
              +---------+
              |   RAM   |
              +---------+
                   |
              +---------+
              | SSD /   |
              | Storage |
              +---------+
                   |
              +---------+
              |Archive  |
              +---------+
                   |
           Slowest / Largest
```

### Memory Types

| Memory | Volatile | Relative Speed | Typical Role |
| --- | --- | --- | --- |
| Registers | Yes | Extremely high | CPU operands |
| SRAM Cache | Yes | Very high | CPU cache |
| DRAM | Yes | High | Main memory |
| NAND Flash | No | Lower | SSD and embedded storage |
| ROM | No | Application-dependent | Firmware |
| Magnetic Storage | No | Lower | Persistent storage |

### SRAM

Static Random Access Memory:

- Commonly used for CPU caches.
- Does not require periodic refresh.
- Typically faster and more expensive per bit than DRAM.

### DRAM

Dynamic Random Access Memory:

- Commonly used as main memory.
- Stores information using capacitive cells.
- Requires periodic refresh.
- Offers high density.

### Memory Latency and Bandwidth

**Latency**

- Time required to complete an individual memory access.

**Bandwidth**

- Amount of data transferred per unit of time.

A system can have high memory bandwidth but still experience significant latency for dependent accesses.

### Locality of Reference

Programs tend to access memory according to recurring patterns.

**Temporal Locality**

- Recently accessed data is likely to be accessed again.

**Spatial Locality**

- Nearby memory locations are likely to be accessed.

**Sequential Locality**

- Instructions and data are often accessed in sequence.

Caches exploit these properties.

---

## 9.10 CPU Cache Architecture

A cache stores copies of frequently or recently accessed memory blocks.

### Cache Levels

| Cache | Typical Characteristics |
| --- | --- |
| L1 | Smallest, fastest, often split into instruction and data caches |
| L2 | Larger, slower than L1 |
| L3 | Larger still, often shared among multiple cores |

Actual cache organization varies by processor.

### Cache Hit and Miss

**Cache Hit**

- Requested data is found in the cache.

**Cache Miss**

- Requested data is not found and must be retrieved from another memory level.

### Cache Hit Rate

$$
Hit\ Rate = \frac{Cache\ Hits}{Total\ Accesses}
$$

$$
Miss\ Rate = 1-Hit\ Rate
$$

### Average Memory Access Time (AMAT)

For a simple two-level model:

$$
AMAT = Hit\ Time + Miss\ Rate \times Miss\ Penalty
$$

For multiple levels, calculate each level's effective miss penalty recursively.

### Cache Mapping

#### Direct-Mapped Cache

Each memory block maps to exactly one cache line.

Advantages:

- Simple.
- Fast lookup.

Disadvantages:

- Conflict misses can be frequent.

#### Fully Associative Cache

A memory block can occupy any cache line.

Advantages:

- Flexible placement.
- Fewer conflict misses.

Disadvantages:

- More complex lookup hardware.

#### Set-Associative Cache

A memory block maps to one set but can occupy any line within that set.

Common examples:

- 2-way.
- 4-way.
- 8-way.
- Higher associativity.

### Cache Replacement Policies

| Policy | Description |
| --- | --- |
| LRU | Evict least recently used |
| FIFO | Evict oldest entry |
| Random | Select an entry randomly |
| Pseudo-LRU | Approximate LRU with less hardware |

### Cache Write Policies

**Write-Through**

- Writes update cache and lower memory level.

**Write-Back**

- Writes update cache first.
- Modified data is written to lower memory when evicted.

**Write Allocate**

- A write miss brings the block into cache.

**No-Write Allocate**

- A write miss bypasses cache and writes to a lower level.

### Cache Miss Types

| Type | Explanation |
| --- | --- |
| Compulsory | First access to a block |
| Capacity | Cache cannot hold the working set |
| Conflict | Multiple blocks compete for the same set |
| Coherence | Another agent's write invalidates a cached copy |

### Cache Coherence

Ensures that multiple cached copies of shared data remain consistent under the system's memory model.

Common protocols:

- MESI.
- MOESI.
- Directory-based coherence.
- Snooping-based coherence.

### MESI Protocol

Four common states:

| State | Meaning |
| --- | --- |
| Modified | Cache has the only modified copy |
| Exclusive | Cache has the only clean copy |
| Shared | Multiple caches may hold clean copies |
| Invalid | Cache line is not valid |

### False Sharing

Occurs when independent variables used by different threads occupy the same cache line.

Even if threads modify different variables, cache coherence traffic can reduce performance.

Mitigations:

- Padding.
- Alignment.
- Data layout changes.
- Per-thread data structures.

---

## 9.11 Main Memory Architecture

### DRAM Organization

DRAM is organized into structures such as:

- Channels.
- DIMMs or memory modules.
- Ranks.
- Banks.
- Rows.
- Columns.

A memory controller coordinates access to DRAM.

### DRAM Access Concepts

**Row Activation**

- Opens a row in a DRAM bank.

**Column Access**

- Selects data within an activated row.

**Precharge**

- Prepares a bank for a different row access.

### Memory Channels

Multiple channels can increase available memory bandwidth when configured and populated appropriately.

### NUMA — Non-Uniform Memory Access

In NUMA systems, memory access latency depends on which processor or socket owns the memory region.

```text
+----------------+       +----------------+
| CPU / Node 0   |-------| CPU / Node 1   |
|                |       |                |
| Local Memory 0 |       | Local Memory 1 |
+----------------+       +----------------+
```

**Local memory**

- Memory attached to the current node.

**Remote memory**

- Memory attached to another node.

NUMA-aware applications attempt to keep computation close to the memory they use.

### Memory Protection

Hardware and operating systems enforce memory access permissions.

Common concepts:

- User and kernel address spaces.
- Read/write/execute permissions.
- Page tables.
- Protection keys.
- Memory Management Unit.
- Privilege levels.

---

## 9.12 Virtual Memory and Address Translation

Virtual memory provides each process with an abstraction of a private address space.

### Virtual vs Physical Address

**Virtual Address**

- Address generated by software and used by a process.

**Physical Address**

- Address used to access physical memory.

The Memory Management Unit (MMU) translates virtual addresses into physical addresses.

### Address Translation

```text
             CPU
              |
        Virtual Address
              |
              v
       +--------------+
       |     TLB      |
       +------+-------+
              |
       TLB Hit | TLB Miss
              |      |
              |      v
              |  Page Table Walk
              |      |
              +------+
              |
              v
       Physical Address
              |
              v
          Main Memory
```

### Paging

Memory is divided into fixed-size blocks.

- Virtual pages.
- Physical frames.
- Page tables.
- Page offsets.

### Page Table

Stores mappings between virtual pages and physical frames, along with permission and status information.

### Translation Lookaside Buffer (TLB)

A cache of recent address translations.

**TLB hit**

- Translation is found directly.

**TLB miss**

- Hardware or software performs a page-table walk.

### Page Fault

Occurs when an access requires operating-system intervention, for example:

- The page is not currently mapped.
- The page is not resident in physical memory.
- Access violates permissions.
- Copy-on-write handling is required.

Not all page faults indicate invalid access or disk I/O.

### Demand Paging

Pages are loaded into memory when they are first needed.

### Copy-on-Write

Multiple processes initially share pages. A private copy is created when one process attempts to modify a shared page.

### Huge Pages

Use larger page sizes to reduce translation overhead in suitable workloads.

### Memory-Mapped Files

Map file contents into a process's virtual address space.

Applications include:

- Database storage.
- Shared-memory communication.
- File processing.
- Executable loading.

---

## 9.13 Input / Output Architecture

I/O architecture defines how processors communicate with external devices.

### I/O Devices

- Keyboard.
- Display.
- Network adapter.
- Storage controller.
- Sensor.
- Printer.
- Camera.
- Payment terminal peripherals.
- GPIO devices.

### Memory-Mapped I/O (MMIO)

Device registers are mapped into the processor's address space.

The CPU accesses hardware registers using memory operations.

```text
CPU
 |
 | Read / Write
 v
Memory-Mapped Address
 |
 v
Device Register
 |
 v
Hardware Device
```

### Port-Mapped I/O

Uses a separate I/O address space and dedicated instructions on architectures that support it.

### Programmed I/O

The CPU directly checks device status and transfers data.

**Advantages**

- Simple implementation.

**Disadvantages**

- CPU time can be wasted waiting for devices.

### Interrupt-Driven I/O

The device signals the CPU when attention is required.

Typical flow:

```text
CPU starts I/O
     |
     v
Device performs operation
     |
     v
Device raises interrupt
     |
     v
CPU executes interrupt handler
     |
     v
Driver processes event
```

### Direct Memory Access (DMA)

Allows devices or DMA controllers to transfer data to or from memory with reduced CPU involvement.

**Advantages**

- Efficient large data transfers.
- Reduced CPU overhead.
- Better I/O throughput.

**Important considerations**

- Cache coherency.
- Buffer alignment.
- IOMMU mapping.
- DMA permissions.
- Completion notification.
- Memory ordering.

### Polling vs Interrupts

| Property | Polling | Interrupts |
| --- | --- | --- |
| CPU behavior | Repeatedly checks status | Responds to events |
| Latency | Can be predictable | Depends on interrupt handling |
| CPU overhead | Can be high | Often lower for infrequent events |
| Complexity | Relatively simple | Requires interrupt management |
| Common use | High-rate or simple devices | Event-driven I/O |

### Interrupt Controller

Coordinates interrupts from multiple devices and manages:

- Priority.
- Masking.
- Routing.
- Acknowledgement.
- Nested interrupts.

Examples include:

- APIC.
- GIC.
- NVIC in ARM Cortex-M systems.

### IOMMU

An Input-Output Memory Management Unit translates and restricts device DMA addresses.

Benefits:

- Device isolation.
- DMA protection.
- Virtualization support.
- Controlled device access to memory.

---

## 9.14 System Interconnects and Buses

System interconnects transport data, addresses, and control information between components.

### Traditional Bus Signals

**Data Bus**

- Carries data.

**Address Bus**

- Identifies memory or device locations.

**Control Bus**

- Carries control and coordination signals.

### Bus Characteristics

- Width.
- Frequency.
- Bandwidth.
- Latency.
- Arbitration.
- Topology.
- Protocol.
- Duplex mode.

### Bus Arbitration

Determines which component may use a shared communication resource.

Methods:

- Centralized arbitration.
- Distributed arbitration.
- Fixed priority.
- Round-robin.
- Time-division arbitration.

### Common Interconnect Technologies

| Technology | Typical Use |
| --- | --- |
| PCI Express (PCIe) | High-speed peripheral communication |
| USB | External peripherals |
| SATA | Storage |
| I²C | Low-speed peripheral control |
| SPI | Synchronous peripheral communication |
| UART | Serial communication |
| AMBA AXI | SoC interconnect |
| AMBA AHB/APB | Embedded SoC buses |
| CAN | Automotive and industrial networks |
| Ethernet | Network communication |

### PCI Express

PCIe is a high-speed serial point-to-point interconnect.

Key concepts:

- Lanes.
- Link width.
- Generations.
- Packet-based communication.
- Root complex.
- Endpoints.
- Switches.
- BARs (Base Address Registers).
- DMA.

A link may use configurations such as x1, x4, x8, and x16.

### On-Chip Interconnects

System-on-Chip designs use internal communication networks to connect:

- CPU cores.
- Memory controllers.
- GPUs.
- Accelerators.
- DMA engines.
- Peripheral controllers.

Modern designs may use Network-on-Chip (NoC) architectures rather than a single shared bus.

---

## 9.15 GPU and Parallel Processor Architecture

A Graphics Processing Unit is designed to execute many operations in parallel.

### CPU vs GPU

| Property | CPU | GPU |
| --- | --- | --- |
| Primary focus | Low-latency general-purpose execution | High-throughput parallel execution |
| Core design | Relatively complex cores | Many simpler execution lanes or units |
| Control flow | Strong general-purpose support | Optimized for parallel workloads |
| Workloads | OS, applications, control logic | Graphics, ML, simulation |
| Memory | General-purpose hierarchy | High-bandwidth specialized hierarchy |

### GPU Execution Model

GPUs organize computation into groups of threads.

Terminology varies by architecture:

- NVIDIA: threads, warps, thread blocks, grids.
- AMD: work-items, wavefronts, workgroups, dispatches.
- OpenCL: work-items and workgroups.
- Vulkan: invocations and workgroups.

### SIMT — Single Instruction, Multiple Threads

A common GPU execution model where groups of threads execute similar instruction streams over different data.

### SIMD — Single Instruction, Multiple Data

One instruction operates on multiple data elements.

Examples:

- Vector addition.
- Image processing.
- Matrix operations.
- Signal processing.

### GPU Memory Hierarchy

Typical conceptual levels:

- Registers.
- Shared memory / local data store.
- L1 cache.
- L2 cache.
- Global device memory.
- Constant and texture caches.

Exact organization depends on the GPU.

### Warp Divergence

Occurs when threads within an execution group follow different control-flow paths.

It can reduce execution efficiency because different paths may be serialized or masked.

### GPU Programming Models

| Technology | Purpose |
| --- | --- |
| CUDA | NVIDIA GPU computing |
| OpenCL | Cross-platform heterogeneous computing |
| HIP | GPU programming portability ecosystem |
| SYCL | C++ heterogeneous programming |
| Vulkan Compute | Explicit GPU compute |
| OpenMP Offloading | Accelerator programming |

### GPU Applications

- Machine learning.
- Computer vision.
- Scientific simulation.
- Graphics rendering.
- Cryptographic computation.
- Signal processing.
- Financial modeling.

---

## 9.16 Specialized Hardware and Accelerators

Modern systems use specialized processing units to improve performance and energy efficiency.

### DSP — Digital Signal Processor

Optimized for repetitive numerical operations.

Applications:

- Audio.
- Video.
- Communications.
- Radar.
- Control systems.

Features may include:

- Multiply-accumulate units.
- Circular addressing.
- Saturating arithmetic.
- SIMD operations.
- Deterministic execution characteristics.

### NPU — Neural Processing Unit

Designed to accelerate neural network workloads.

Common operations:

- Matrix multiplication.
- Convolution.
- Tensor transformations.
- Quantized arithmetic.

### TPU — Tensor Processing Unit

A specialized accelerator architecture designed primarily for tensor and machine-learning operations.

### FPGA — Field-Programmable Gate Array

A reconfigurable digital logic device.

**Advantages**

- Hardware-level parallelism.
- Reconfigurable logic.
- Potentially low latency.
- Custom data paths.

**Limitations**

- Development complexity.
- Resource constraints.
- Timing closure challenges.
- More specialized programming models.

### ASIC — Application-Specific Integrated Circuit

A chip designed for a particular application or workload.

Advantages:

- High performance.
- Potentially excellent energy efficiency.
- Tailored hardware implementation.

Disadvantages:

- High development cost.
- Long design cycle.
- Limited post-fabrication flexibility.

### Accelerator Comparison

| Hardware | Primary Strength | Typical Workload |
| --- | --- | --- |
| CPU | General-purpose flexibility | Applications and OS |
| GPU | Parallel throughput | Graphics and ML |
| DSP | Signal-processing efficiency | Audio and communications |
| NPU | Neural-network operations | AI inference |
| FPGA | Custom hardware pipelines | Networking and control |
| ASIC | Application-specific efficiency | Fixed-function systems |

---

## 9.17 Multiprocessor and Multicore Architecture

### Multiprocessor Systems

A system with multiple processors or processing units.

### SMP — Symmetric Multiprocessing

Multiple processors share a common memory space and operating-system environment.

Characteristics:

- Shared memory.
- Similar processor privileges.
- OS scheduling across processors.
- Hardware cache coherence in common implementations.

### Multicore Processor

A single processor package contains multiple CPU cores.

Benefits:

- Parallel execution.
- Improved throughput.
- Better performance per watt in suitable workloads.

### Shared-Memory Architecture

Multiple processors access a common memory address space.

Advantages:

- Convenient communication.
- Shared data structures.

Challenges:

- Synchronization.
- Cache coherence.
- Memory consistency.
- Contention.

### Distributed-Memory Architecture

Each processing node has its own local memory.

Communication occurs through a network or explicit message-passing mechanism.

Common in:

- Clusters.
- High-performance computing.
- Large-scale distributed systems.

### Flynn's Taxonomy

Classifies computer architectures based on instruction and data streams.

| Architecture | Meaning | Example |
| --- | --- | --- |
| SISD | Single Instruction, Single Data | Traditional sequential processor |
| SIMD | Single Instruction, Multiple Data | Vector processor |
| MISD | Multiple Instruction, Single Data | Rare; specialized fault-tolerant or pipeline models |
| MIMD | Multiple Instruction, Multiple Data | Multicore and multiprocessor systems |

### Vector Processing

A vector instruction operates on multiple data elements.

Example:

```text
Scalar:
C[0] = A[0] + B[0]
C[1] = A[1] + B[1]
C[2] = A[2] + B[2]
C[3] = A[3] + B[3]

Vector:
C[0:3] = A[0:3] + B[0:3]
```

### SIMD Instruction Extensions

Examples:

- SSE.
- AVX.
- AVX-512.
- ARM NEON.
- ARM SVE.
- RISC-V Vector Extension.

### Synchronization and Memory Ordering

Multiple processors need rules governing how memory operations become visible to one another.

Important concepts:

- Atomic operations.
- Memory barriers.
- Acquire/release semantics.
- Sequential consistency.
- Cache coherence.
- False sharing.
- Lock-free algorithms.

Cache coherence and memory consistency are related but distinct:

- Coherence concerns the behavior of accesses to individual memory locations.
- Consistency defines ordering guarantees across memory operations.

---

## 9.18 Power, Thermal and Energy-Efficient Architecture

Modern computer architecture must balance performance, power, heat, and energy.

### Power Consumption

Dynamic power can be approximated by:

$$
P_{dynamic} = \alpha C V^2 f
$$

Where:

- $(\alpha)$: switching activity factor.
- $(C)$: effective capacitance.
- $(V)$: voltage.
- $(f)$: clock frequency.

Static power includes leakage-related consumption.

### Power Management Techniques

**DVFS — Dynamic Voltage and Frequency Scaling**

- Adjusts voltage and frequency based on workload and power constraints.

**Clock Gating**

- Disables clock signals to inactive circuit regions.

**Power Gating**

- Disconnects power from inactive blocks where supported.

**Turbo / Boost**

- Temporarily increases operating frequency within thermal and power limits.

**Sleep States**

- Reduce activity during idle periods.

### Thermal Management

- Heat sinks.
- Fans.
- Liquid cooling.
- Thermal sensors.
- Dynamic throttling.
- Thermal-aware scheduling.

### Performance per Watt

$$
Energy\ Efficiency = \frac{Performance}{Power}
$$

Useful for:

- Data centers.
- Mobile devices.
- Embedded systems.
- Battery-powered equipment.
- Large-scale AI workloads.

### Heterogeneous Computing

Combines different processor types to execute workloads efficiently.

Example:

```text
             +----------------+
             |   Application  |
             +--------+-------+
                      |
             +--------v-------+
             | Runtime / OS   |
             +--------+-------+
                      |
        +-------------+-------------+
        |             |             |
   +----v----+   +----v----+   +----v----+
   |   CPU   |   |   GPU   |   |   NPU   |
   +---------+   +---------+   +---------+
```

---

## 9.19 Boot Process and Firmware Architecture

Firmware initializes hardware and prepares the system to execute an operating system or application.

### Firmware

Software stored in non-volatile memory that provides low-level hardware initialization and control.

Examples:

- BIOS.
- UEFI.
- Bootloader.
- Embedded firmware.
- Device controller firmware.

### Typical PC Boot Sequence

```text
Power On
   |
   v
CPU Reset
   |
   v
Firmware Initialization
   |
   v
Hardware Discovery / Initialization
   |
   v
Boot Device Selection
   |
   v
Bootloader
   |
   v
Operating System Kernel
   |
   v
System Initialization
   |
   v
User Applications
```

### BIOS

Basic Input/Output System:

- Traditional PC firmware interface.
- Performs initial hardware setup.
- Locates and starts boot code.

### UEFI

Unified Extensible Firmware Interface:

- Modern firmware interface.
- Supports structured boot management.
- Supports GPT-based boot configurations.
- Provides firmware services and device interfaces.

### Secure Boot

Verifies signatures or trust relationships for boot components according to configured platform policy.

Purpose:

- Reduce the risk of unauthorized boot software.
- Establish a chain of trust.

### Embedded Boot Process

A microcontroller or SoC may use:

```text
Reset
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
Firmware / RTOS / Application
```

### Bootloader Responsibilities

- Initialize clocks.
- Configure memory.
- Initialize peripherals.
- Verify firmware integrity.
- Select firmware image.
- Support recovery and updates.
- Transfer control to the application.

---

## 9.20 Embedded Processor Architecture

Embedded processors are designed for specific devices, control systems, and constrained environments.

### Microprocessor vs Microcontroller

**Microprocessor**

- Primarily a CPU.
- Usually requires external memory and peripheral components.
- Common in general-purpose computing systems.

**Microcontroller**

- Integrates CPU, memory, and peripherals on a chip.
- Designed for embedded control.
- Often includes timers, GPIO, ADC, UART, SPI, and I²C.

| Feature | Microprocessor | Microcontroller |
| --- | --- | --- |
| CPU | Yes | Yes |
| RAM | Often external | Often integrated |
| Flash | Often external | Often integrated |
| Peripherals | Often external or chipset-based | Commonly integrated |
| Power | Platform-dependent | Often optimized for low power |
| Use | PCs, application processors | Embedded control |

### ARM Cortex Families

| Family | Typical Focus |
| --- | --- |
| Cortex-A | Application processors |
| Cortex-R | Real-time and safety-oriented processing |
| Cortex-M | Microcontrollers and embedded control |

### RISC-V Embedded Architecture

RISC-V is an open standard instruction set architecture.

Features:

- Modular ISA.
- Base integer instruction sets.
- Optional extensions.
- Custom extension potential.
- Growing embedded and application ecosystem.

### Memory-Mapped Peripherals

Embedded systems frequently expose peripheral registers through memory addresses.

Example conceptual layout:

```text
0x00000000  Boot / Code Region
0x20000000  SRAM
0x40000000  Peripheral Region
0xE0000000  System Control Region
```

Actual address maps are device-specific.

### GPIO

General-Purpose Input/Output pins support digital input and output.

### ADC

Analog-to-Digital Converter converts analog voltage into digital values.

### DAC

Digital-to-Analog Converter converts digital values into analog signals.

### Timers and Counters

Used for:

- Time measurement.
- PWM generation.
- Event counting.
- Scheduling.
- Input capture.

### Watchdog Timer

Resets or otherwise recovers a system if expected software activity does not occur within a configured interval.

### PWM

Pulse-Width Modulation controls the average power delivered to a load by varying the duty cycle.

Applications:

- Motor control.
- LED brightness.
- Power electronics.

---

## 9.21 Memory Safety and Hardware Security

Hardware architecture contributes to system security through isolation, access control, and execution restrictions.

### Privilege Levels

Processors provide different execution privilege levels.

Typical concepts:

- User mode.
- Kernel / supervisor mode.
- Hypervisor mode.
- Machine mode in RISC-V.

Privileged instructions and resources are restricted to authorized execution levels.

### Memory Protection Unit (MPU)

An MPU defines memory regions and their permitted access.

Common in microcontrollers.

### Memory Management Unit (MMU)

An MMU supports virtual memory and address translation, commonly with page-level protection.

### Execute Disable

Prevents selected memory regions from being executed as instructions.

Examples:

- NX bit.
- XD bit.

### Address Space Layout Randomization

ASLR randomizes selected memory locations to make exploitation more difficult.

Its effectiveness depends on entropy, implementation, and the threat model.

### Trusted Execution Environments

Provide hardware-supported isolation for sensitive code and data.

Examples:

- ARM TrustZone.
- Intel SGX (legacy and deployment-dependent).
- AMD SEV family.
- ARM Confidential Compute Architecture.

These technologies have different threat models and do not provide identical security guarantees.

### Secure Enclaves

Protected execution environments intended to isolate sensitive operations from other software components.

### Hardware Security Modules

Specialized hardware for protecting cryptographic keys and performing sensitive cryptographic operations.

Applications:

- Payment processing.
- Key management.
- Secure boot.
- Certificate operations.
- PIN processing.

### Side-Channel Attacks

Exploit information leaked through physical or microarchitectural behavior.

Examples:

- Timing analysis.
- Cache attacks.
- Power analysis.
- Electromagnetic analysis.
- Fault injection.

Hardware security must consider more than software-level access permissions.

---

## 9.22 Virtualization and Hardware-Assisted Execution

Virtualization allows multiple isolated operating-system environments or execution contexts to share physical hardware.

### Hypervisor

A software layer that manages virtual machines.

**Type 1**

- Runs directly on hardware.
- Common in server virtualization.

**Type 2**

- Runs on a host operating system.
- Common in desktop virtualization.

### Virtual Machine Architecture

```text
+----------------------------------+
| Guest Applications               |
+----------------------------------+
| Guest Operating System           |
+----------------------------------+
| Virtual Hardware                 |
+----------------------------------+
| Hypervisor                       |
+----------------------------------+
| Physical Hardware                |
+----------------------------------+
```

### Hardware Virtualization Support

Examples:

- Intel VT-x.
- AMD-V.
- ARM virtualization extensions.
- RISC-V hypervisor extension.

### Memory Virtualization

Virtual machines may involve multiple translation stages:

```text
Guest Virtual Address
        |
        v
Guest Physical Address
        |
        v
Host Physical Address
```

Examples:

- Intel Extended Page Tables (EPT).
- AMD Nested Page Tables (NPT).
- ARM Stage-2 translation.

### I/O Virtualization

Techniques:

- Device emulation.
- Paravirtualized drivers.
- Device passthrough.
- SR-IOV.
- IOMMU isolation.

### Containers vs Virtual Machines

| Property | Containers | Virtual Machines |
| --- | --- | --- |
| Kernel | Share host kernel | Usually separate guest kernel |
| Isolation | OS-level | Hardware virtualization |
| Startup | Often fast | Generally heavier |
| Resource overhead | Usually lower | Usually higher |
| OS compatibility | Host-kernel dependent | Guest OS can differ |

---

## 9.23 Performance Optimization at Hardware Level

Understanding architecture helps explain why some software implementations perform better than others.

### Cache-Friendly Programming

Good practices:

- Sequential memory access.
- Compact data structures.
- Reuse frequently accessed data.
- Avoid unnecessary pointer chasing.
- Reduce working-set size.
- Consider cache-line boundaries.

### Data-Oriented Design

Organizes data to improve access patterns and reduce unnecessary memory movement.

**Array of Structures (AoS)**

```text
[Object1: A B C]
[Object2: A B C]
[Object3: A B C]
```

**Structure of Arrays (SoA)**

```text
[A1 A2 A3]
[B1 B2 B3]
[C1 C2 C3]
```

SoA can improve vectorization and cache efficiency when processing one field across many objects. AoS can be preferable when operations frequently use all fields of an individual object.

### Branch Optimization

- Reduce unpredictable branches where appropriate.
- Use data layouts that improve predictability.
- Avoid unnecessary control-flow complexity.
- Consider branchless techniques only when they improve measured performance.

### SIMD Optimization

- Process multiple values per instruction.
- Use vector-friendly data layouts.
- Avoid unnecessary scalar dependencies.
- Consider alignment and tail handling.

### Memory Optimization

- Reduce allocations.
- Improve locality.
- Avoid unnecessary copies.
- Use suitable buffer sizes.
- Minimize synchronization overhead.

### Instruction-Level Parallelism

Processors can execute independent instructions concurrently.

Software can expose more independent operations by:

- Reducing dependency chains.
- Scheduling independent calculations.
- Using appropriate data structures.
- Avoiding unnecessary serialization.

### Roofline Model

The Roofline Model estimates performance limits based on compute capability and memory bandwidth.

$$
Performance \leq
\min(Peak\ Compute,\ Memory\ Bandwidth \times Arithmetic\ Intensity)
$$

Where:

$$
Arithmetic\ Intensity =
\frac{Operations}{Bytes\ Transferred}
$$

**Compute-bound workload**

- Limited by arithmetic throughput.

**Memory-bound workload**

- Limited by memory bandwidth or access behavior.

This model helps identify whether optimization should target computation or data movement.

---

## 9.24 Architecture Families and Important Platforms

### x86 and x86-64

- Dominant in traditional desktop and server computing.
- Complex and mature ISA.
- Extensive compatibility ecosystem.
- Modern implementations use advanced out-of-order execution, branch prediction, and SIMD extensions.

### ARM

- Widely used in mobile, embedded, and increasingly server and desktop systems.
- Supports multiple profiles and execution environments.
- Strong ecosystem for energy-efficient computing.

### RISC-V

- Open standard ISA.
- Modular extension model.
- Growing embedded, academic, accelerator, and general-purpose adoption.
- Enables custom implementation and extension ecosystems.

### MIPS

- Historically important RISC architecture.
- Used in education, networking, and embedded systems.
- Declining relevance in many new general-purpose deployments.

### Power ISA

- Used in selected high-performance and enterprise systems.
- Supports sophisticated processor and vector capabilities.

### SPARC

- Historically important in enterprise and server computing.
- Known for register-window architecture concepts.

### Comparison

| ISA Family | Design Style | Common Domains |
| --- | --- | --- |
| x86-64 | CISC | PCs and servers |
| ARM | RISC | Mobile, embedded, servers |
| RISC-V | RISC | Embedded, research, accelerators |
| MIPS | RISC | Legacy embedded and education |
| Power | RISC | Enterprise and HPC |
| SPARC | RISC | Legacy enterprise systems |

---

## 9.25 Computer Architecture Research and Emerging Trends

### Chiplet Architecture

A processor is constructed from multiple smaller dies integrated into one package.

Benefits:

- Modular design.
- Manufacturing flexibility.
- Potential yield improvements.
- Reuse of specialized components.

Challenges:

- Interconnect latency.
- Packaging complexity.
- Power delivery.
- Coherence and communication overhead.

### 3D Integration

Stacks semiconductor dies vertically to increase integration density and reduce some communication distances.

Applications:

- 3D-stacked cache.
- Memory integration.
- Heterogeneous chip packages.

### Processing-in-Memory (PIM)

Moves selected computation closer to memory or integrates computation within memory structures.

Motivation:

- Reduce data movement.
- Improve memory-bound workloads.
- Reduce energy consumption.

### Near-Memory Computing

Places compute resources close to memory rather than requiring all data to move to a central processor.

### Domain-Specific Architecture

Uses hardware tailored to a particular class of workloads.

Examples:

- Tensor accelerators.
- Video codecs.
- Cryptographic accelerators.
- Network processors.
- DSPs.

### AI-Driven Architecture Design

Machine learning is increasingly used to assist:

- Floorplanning.
- Placement.
- Routing.
- Logic optimization.
- Power estimation.
- Architecture exploration.
- Compiler optimization.

### Chiplet and Advanced Packaging Ecosystems

Important areas:

- High-bandwidth memory.
- Die-to-die interconnects.
- Advanced substrate technologies.
- Standardized chiplet interfaces.
- Thermal and power delivery.

### RISC-V Ecosystem Expansion

Research and development areas:

- Vector processing.
- Vector cryptography.
- AI accelerators.
- Custom extensions.
- Secure execution.
- Automotive and embedded systems.
- Server-class implementations.

### Quantum-Classical Integration

Quantum processors are specialized accelerators rather than replacements for conventional CPUs.

Hybrid systems combine:

- Classical host processors.
- Quantum control hardware.
- Quantum processing units.
- Classical optimization and post-processing.

### Neuromorphic Computing

Explores hardware inspired by biological neural systems.

Potential benefits:

- Event-driven computation.
- Sparse processing.
- Energy-efficient inference.

### Emerging Architectural Challenges

- Memory wall.
- Power wall.
- Thermal limits.
- Data movement cost.
- Security side channels.
- Hardware supply-chain security.
- Heterogeneous scheduling.
- Scalability.
- Fault tolerance.
- Manufacturing complexity.

---

## 9.26 Practical Architecture Tools and Laboratory Work

Understanding computer architecture requires inspecting real hardware and observing how software maps onto it.

### Hardware Information Tools

| Tool | Purpose |
| --- | --- |
| `lscpu` | CPU architecture and topology |
| `lshw` | Hardware inventory |
| `dmidecode` | Firmware-provided hardware information |
| `lspci` | PCI device discovery |
| `lsusb` | USB device discovery |
| `numactl` | NUMA topology and policy |
| `hwloc` | Hardware topology |
| CPU-Z | Windows CPU and memory information |
| HWiNFO | Hardware monitoring and inventory |

### Assembly and Binary Inspection

| Tool | Purpose |
| --- | --- |
| GCC | C/C++ compilation |
| Clang | C/C++ compilation |
| Compiler Explorer | Inspect compiler-generated assembly |
| `objdump` | Disassemble object files |
| `readelf` | Inspect ELF metadata |
| `nm` | Inspect symbols |
| `gdb` | Debug machine-level execution |
| `perf` | Linux performance profiling |
| `llvm-mca` | Estimate throughput and resource pressure |
| `valgrind` | Dynamic analysis and memory tools |

### Cache and Performance Analysis

Useful tools:

- Linux `perf stat`.
- Linux `perf record`.
- Intel VTune.
- AMD uProf.
- Cachegrind.
- LIKWID.
- PAPI.

Hardware performance counters can expose:

- Cache misses.
- Branch mispredictions.
- Instructions retired.
- CPU cycles.
- TLB misses.
- Memory stalls.

Counter availability and interpretation depend on the processor and operating system.

### Suggested Practical Labs

**Lab 1 — CPU Identification**

- Inspect CPU model and architecture.
- Identify core and thread counts.
- Examine cache sizes.
- Determine supported instruction extensions.

**Lab 2 — Integer Representation**

- Convert decimal values into binary and hexadecimal.
- Inspect two's-complement values.
- Observe signed and unsigned overflow behavior in a controlled language environment.

**Lab 3 — Endianness**

- Store a multi-byte integer.
- Inspect its memory representation.
- Compare byte ordering.

**Lab 4 — Compiler-to-Assembly Mapping**

- Compile a small C program at different optimization levels.
- Inspect the generated assembly.
- Identify arithmetic, branching, and memory instructions.

**Lab 5 — Cache Locality**

- Compare sequential and irregular memory access.
- Measure execution time and cache misses.
- Investigate how working-set size affects performance.

**Lab 6 — Branch Prediction**

- Compare predictable and less predictable branch patterns.
- Measure branch misses.
- Interpret results cautiously because compiler transformations and workload details matter.

**Lab 7 — SIMD**

- Compare scalar and vectorized operations.
- Inspect compiler-generated SIMD instructions.
- Measure throughput and verify correctness.

**Lab 8 — Memory Hierarchy**

- Measure access behavior across different working-set sizes.
- Relate performance changes to cache capacity and memory latency.

**Lab 9 — Virtual Memory**

- Inspect process memory mappings.
- Observe page faults.
- Explore memory-mapped files.

**Lab 10 — Embedded Architecture**

- Examine a microcontroller datasheet.
- Identify CPU, flash, SRAM, peripherals, and memory map.
- Inspect GPIO, timer, UART, and DMA capabilities.

**Lab 11 — Interrupt and DMA**

- Implement or study interrupt-driven peripheral communication.
- Compare polling and interrupt-based behavior.
- Examine DMA buffer ownership and synchronization.

**Lab 12 — Hardware Performance Profiling**

- Profile a computational workload.
- Identify whether it is CPU-bound, memory-bound, or branch-bound.
- Propose an optimization and validate the result.

---

## 9.27 Key Equations and Concepts — Quick Reference

| Concept | Formula / Principle |
| --- | --- |
| Clock frequency | $(f=1/T)$ |
| CPU time | $(IC \times CPI \times Clock\ Period)$ |
| CPI | $(Cycles/Instructions)$ |
| IPC | $(Instructions/Cycles)$ |
| Amdahl's Law | $(1/((1-P)+P/S))$ |
| Cache hit rate | $(Hits/Total\ Accesses)$ |
| Cache miss rate | $(1-Hit\ Rate)$ |
| AMAT | $(Hit\ Time + Miss\ Rate \times Miss\ Penalty)$ |
| Dynamic power | $(\alpha CV^2f)$ |
| Arithmetic intensity | $(Operations/Bytes\ Transferred)$ |
| Roofline bound | $(\min(Peak\ Compute, Bandwidth \times Intensity))$ |
| $(n)$-bit unsigned range | $(0)$ to $(2^n-1)$ |
| $(n)$-bit signed range | $(-2^{n-1})$ to $(2^{n-1}-1)$ |

### Important Distinctions

| Concept A | Concept B |
| --- | --- |
| Architecture | Organization |
| ISA | Microarchitecture |
| RISC | CISC |
| ALU | FPU |
| Register | Cache |
| SRAM | DRAM |
| Latency | Bandwidth |
| Cache coherence | Memory consistency |
| Virtual address | Physical address |
| TLB miss | Page fault |
| Polling | Interrupt |
| Programmed I/O | DMA |
| CPU | GPU |
| SIMD | SIMT |
| FPGA | ASIC |
| Microprocessor | Microcontroller |
| Hypervisor | Container runtime |
| Static power | Dynamic power |
| Branch prediction | Speculative execution |

---

## 9.28 Mastery Checklist

### Fundamentals

- [ ] Explain computer architecture and organization.
- [ ] Compare Von Neumann and Harvard architectures.
- [ ] Explain the stored-program concept.
- [ ] Understand binary, hexadecimal, and data representation.
- [ ] Explain signed integer and floating-point formats.
- [ ] Understand endianness, alignment, and padding.

### Digital Logic

- [ ] Understand Boolean algebra and logic gates.
- [ ] Explain combinational and sequential circuits.
- [ ] Understand latches, flip-flops, and registers.
- [ ] Explain propagation delay and timing constraints.

### CPU and ISA

- [ ] Understand ISA components and instruction formats.
- [ ] Compare RISC and CISC.
- [ ] Explain CPU components and registers.
- [ ] Understand instruction execution and CPU performance metrics.
- [ ] Explain pipelining and pipeline hazards.
- [ ] Understand superscalar and out-of-order execution.
- [ ] Explain branch prediction and speculation.

### Memory

- [ ] Understand the memory hierarchy.
- [ ] Explain cache mapping and replacement policies.
- [ ] Understand cache coherence and false sharing.
- [ ] Explain DRAM organization and NUMA.
- [ ] Understand virtual memory, paging, and TLBs.

### I/O and Interconnects

- [ ] Understand MMIO and port-mapped I/O.
- [ ] Compare polling and interrupt-driven I/O.
- [ ] Explain DMA and IOMMU.
- [ ] Understand PCIe and SoC interconnects.

### Parallel and Specialized Hardware

- [ ] Compare CPU and GPU architectures.
- [ ] Understand SIMD and SIMT.
- [ ] Explain multicore and multiprocessor systems.
- [ ] Understand DSP, NPU, FPGA, and ASIC architectures.

### Embedded and Security

- [ ] Understand microcontroller architecture.
- [ ] Explain firmware and boot processes.
- [ ] Understand MPU, MMU, and privilege levels.
- [ ] Understand hardware virtualization.
- [ ] Explain hardware security and side-channel risks.

### Advanced Topics

- [ ] Understand power and thermal management.
- [ ] Apply the Roofline Model.
- [ ] Understand chiplets and 3D integration.
- [ ] Explore processing-in-memory and domain-specific architectures.
- [ ] Use profiling and disassembly tools to study real hardware.

---

## 9.29 Recall — The Big Picture

Computer architecture explains the relationship between software and the physical machine executing it.

The central execution path is:

```text
Program
   |
   v
Compiler / Runtime
   |
   v
Instruction Set Architecture
   |
   v
CPU Microarchitecture
   |
   v
Digital Logic
   |
   v
Transistors
```

The processor executes instructions using registers, arithmetic units, control logic, and execution pipelines.

The memory hierarchy attempts to bridge the speed gap between the processor and storage.

The operating system and hardware jointly provide virtual memory, protection, scheduling, and device access.

Specialized processors such as GPUs, DSPs, NPUs, FPGAs, and ASICs extend conventional computing with workload-specific acceleration.

Modern architecture is increasingly shaped by parallelism, energy efficiency, memory movement, heterogeneous computing, security, and advanced semiconductor integration.

**The central principle:**

> Computer architecture is the study of how computational abstractions are realized in hardware, and how hardware organization determines the performance, efficiency, capabilities, and security of software systems.
