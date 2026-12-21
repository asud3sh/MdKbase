

# 27 · EMBEDDED & REAL-TIME SYSTEMS

Embedded and real-time systems form the computational foundation of modern electronic and cyber-physical devices.

They enable software to interact directly with hardware, monitor physical processes, process sensor data, control actuators, communicate with other devices, and execute tasks under timing and resource constraints.

Embedded computing is found in:

- Automotive electronic control units.
- Payment terminals and POS devices.
- Medical equipment.
- Industrial automation.
- Robotics.
- Smart energy systems.
- Telecommunications.
- Consumer electronics.
- IoT devices.
- Aerospace and defense systems.

A conventional computer is usually designed to execute many different applications. An embedded system is generally designed around a specific device, function, or operational responsibility.

A real-time system introduces another important requirement: **correctness depends not only on producing the right result but also on producing it within the required time.**

---

# 27.1 FOUNDATIONS OF EMBEDDED SYSTEMS

## Embedded System Definition

An **embedded system** is a computer-based system integrated into a larger product or physical system to perform one or more dedicated functions.

It combines hardware and software to monitor, control, or interact with its environment.

Examples:

| Embedded System | Primary Function |
|---|---|
| Washing machine controller | Manage washing cycles |
| Automotive ECU | Control engine or vehicle functions |
| Payment terminal | Process payment transactions |
| Smart meter | Measure and report energy consumption |
| Medical monitor | Acquire and display physiological measurements |
| Router | Forward network traffic |
| Robot controller | Control motors and sensors |
| Industrial PLC | Automate industrial processes |
| Drone flight controller | Stabilize and control flight |
| Smart thermostat | Regulate environmental temperature |

## Embedded System Characteristics

Common characteristics include:

- Dedicated functionality.
- Limited memory and processing resources.
- Direct hardware interaction.
- Predictable execution requirements.
- Power and thermal constraints.
- Long operational lifetimes.
- Reliability requirements.
- Specialized interfaces.
- Firmware-based operation.

Not every embedded system has all these characteristics. Modern embedded computers can be powerful, networked, and capable of running complex operating systems.

## Embedded System Architecture

```text
+--------------------------------------------------+
|                 APPLICATION                      |
|                                                  |
| Device Logic | Control Logic | Business Rules    |
+--------------------------------------------------+
|               SYSTEM SOFTWARE                    |
|                                                  |
| RTOS / Embedded Linux / Scheduler                |
+--------------------------------------------------+
|          MIDDLEWARE AND SERVICES                 |
|                                                  |
| Protocols | Drivers | Storage | Communication    |
+--------------------------------------------------+
|             HARDWARE ABSTRACTION                 |
|                                                  |
| HAL | Peripheral Drivers | Device Interfaces     |
+--------------------------------------------------+
|                  HARDWARE                        |
|                                                  |
| CPU | RAM | Flash | GPIO | Timers | ADC | UART   |
+--------------------------------------------------+
```

## Embedded System Categories

### 1. Standalone Embedded Systems

Operate independently without requiring a general-purpose computer.

Examples:

- Digital thermometer.
- Washing machine controller.
- Electronic weighing scale.

### 2. Real-Time Embedded Systems

Must satisfy timing requirements.

Examples:

- Motor controllers.
- Airbag controllers.
- Industrial protection systems.

### 3. Networked Embedded Systems

Communicate with other devices or remote services.

Examples:

- IoT sensors.
- Smart meters.
- Network routers.
- Payment terminals.

### 4. Mobile Embedded Systems

Operate under portability and energy constraints.

Examples:

- Wearables.
- Smartphones.
- Handheld scanners.
- Portable medical devices.

### 5. Distributed Embedded Systems

Multiple embedded devices cooperate to perform a larger system function.

Examples:

- Industrial control networks.
- Automotive distributed ECUs.
- Smart-grid monitoring.
- Distributed sensor networks.

## Embedded System vs General-Purpose Computer

| Dimension | Embedded System | General-Purpose Computer |
|---|---|---|
| Primary purpose | Dedicated functionality | Multiple applications |
| Hardware | Application-specific | General-purpose |
| Resources | Often constrained | Usually larger |
| Software | Firmware or specialized OS | General OS |
| Timing | May require deterministic behavior | Usually best-effort |
| Power | Often tightly constrained | Varies |
| Lifecycle | Often long-lived | Frequently upgraded |
| Hardware interaction | Direct and frequent | Usually abstracted |

## Firmware

**Firmware** is software designed to operate hardware devices, often stored in nonvolatile memory.

It commonly performs:

- Hardware initialization.
- Peripheral configuration.
- Device communication.
- Control logic.
- Diagnostics.
- Boot management.
- Firmware update handling.

Firmware may run directly on a microcontroller, under an RTOS, or within embedded Linux.

## Firmware vs Software vs Hardware

| Layer | Responsibility |
|---|---|
| Hardware | Physical computation and electrical operation |
| Firmware | Low-level device operation |
| System software | Scheduling, memory, drivers, services |
| Application software | Device-specific functionality |

These boundaries are architectural rather than absolute. Some systems combine multiple layers in one firmware image.

---

# 27.2 MICROPROCESSORS AND MICROCONTROLLERS

Embedded systems use different processing architectures depending on performance, power, cost, and application requirements.

## Microprocessor

A **microprocessor (MPU)** is primarily a processing unit that generally relies on external components for memory and peripherals, although modern MPUs integrate many system functions.

Typical characteristics:

- High computational performance.
- External or system-level memory.
- Support for complex operating systems.
- Memory management units.
- High-speed interfaces.
- More complex power and board design.

Applications:

- Embedded Linux systems.
- Industrial gateways.
- Automotive infotainment.
- Edge AI computers.
- Network appliances.

## Microcontroller

A **microcontroller (MCU)** integrates a processor core with memory and peripherals on one chip.

Typical components:

- CPU.
- Flash memory.
- SRAM.
- GPIO.
- Timers.
- PWM.
- ADC.
- Communication interfaces.
- Interrupt controller.

Applications:

- Motor controllers.
- Sensor nodes.
- Small appliances.
- Battery management systems.
- Industrial controllers.
- Embedded payment-device subsystems.

## Microprocessor vs Microcontroller

| Feature | Microprocessor | Microcontroller |
|---|---|---|
| CPU | Integrated | Integrated |
| RAM | Commonly external or system-level | Commonly integrated |
| Flash | Often external storage | Often integrated |
| Peripherals | Frequently external or SoC-integrated | Commonly integrated |
| Operating system | Often Linux or another full OS | Bare-metal or RTOS |
| Power | Generally higher | Often lower |
| Cost | Depends on system complexity | Often economical |
| Typical use | Complex computing | Dedicated control |

The distinction is increasingly blurred by System-on-Chip designs.

## System-on-Chip

An **SoC** integrates multiple computing components into one chip.

Possible components:

- CPU cores.
- GPU.
- DSP.
- Neural Processing Unit.
- Memory controllers.
- Communication interfaces.
- Security processors.
- Hardware accelerators.

An SoC can support both application processing and specialized real-time functions.

## CPU Architecture

Important CPU concepts:

- Instruction Set Architecture (ISA).
- Registers.
- Arithmetic Logic Unit.
- Control unit.
- Pipeline.
- Cache.
- Branch prediction.
- Interrupt handling.
- Privilege levels.
- Memory protection.

## Instruction Set Architecture

An ISA defines the machine-level instructions and architectural behavior visible to software.

Examples:

- ARM.
- RISC-V.
- x86-64.
- Xtensa.
- AVR.

### RISC and CISC

**RISC:** Reduced Instruction Set Computer.

Typical design philosophy:

- Relatively simple instructions.
- Load/store architecture.
- Regular instruction formats.
- Emphasis on efficient pipelining.

**CISC:** Complex Instruction Set Computer.

Typical characteristics:

- More complex instruction formats.
- Rich addressing modes.
- Instructions with varied execution behavior.

Modern implementations blur the distinction. The ISA label alone does not determine processor performance or power efficiency.

## ARM Architecture

ARM is widely used in embedded computing.

Important families:

| Family | Typical Application |
|---|---|
| Cortex-M | Microcontrollers |
| Cortex-R | Real-time and safety-oriented processing |
| Cortex-A | Application processors |
| Neoverse | Infrastructure and server computing |

Cortex-M devices are common in low-power control applications.

## RISC-V

RISC-V is an open standard ISA.

Important characteristics:

- Modular instruction extensions.
- Base integer instruction sets.
- Optional floating-point extensions.
- Optional compressed instructions.
- Custom extensions.
- Broad implementation ecosystem.

It is increasingly relevant to embedded and specialized processors.

## Memory Architecture

A processor may contain:

- Registers.
- Cache.
- SRAM.
- DRAM.
- Flash.
- EEPROM.
- ROM.

A simplified memory hierarchy:

```text
       FASTEST / SMALLEST
               |
               v
          CPU REGISTERS
               |
               v
            L1 CACHE
               |
               v
            L2 CACHE
               |
               v
             SRAM
               |
               v
             DRAM
               |
               v
          FLASH / STORAGE
               |
               v
        SLOWER / LARGER
```

Actual embedded architectures vary. Small MCUs may not have caches or DRAM at all.

---

# 27.3 MEMORY ARCHITECTURE AND MANAGEMENT

Memory is a critical embedded resource because many devices have fixed memory capacities.

## Memory Types

### RAM

Random Access Memory is volatile memory used during execution.

Common types:

- SRAM.
- DRAM.

SRAM is commonly used for MCU working memory because it does not require periodic refresh.

### ROM

Read-only or mask-programmed memory is used for permanent information in some systems.

### Flash Memory

Nonvolatile memory that can be electrically erased and reprogrammed.

Common applications:

- Firmware storage.
- Configuration storage.
- Bootloaders.
- Persistent application data.

### EEPROM

Electrically Erasable Programmable Read-Only Memory.

Used for small persistent data such as configuration parameters and counters.

### FRAM

Ferroelectric RAM provides nonvolatile storage with different endurance and performance characteristics from conventional flash.

It is useful in some applications requiring frequent small writes.

## Memory Layout

A typical embedded application memory layout:

```text
+----------------------------+
|          FLASH             |
|                            |
| Vector Table               |
| Program Code (.text)       |
| Read-Only Data (.rodata)   |
| Initialized Data Image     |
+----------------------------+

+----------------------------+
|           RAM              |
|                            |
| Initialized Data (.data)   |
| Zero Initialized (.bss)    |
| Heap                       |
| Stack                      |
+----------------------------+
```

### Text Section

Contains executable instructions.

### Data Section

Contains initialized global and static variables.

### BSS Section

Contains zero-initialized or uninitialized global and static variables.

### Heap

Supports dynamic memory allocation.

### Stack

Stores function-call state, local variables, and other temporary execution information.

## Stack vs Heap

| Stack | Heap |
|---|---|
| Function-call-oriented | Dynamic allocation |
| Usually automatic management | Explicit or allocator-managed |
| Fast allocation in common implementations | Allocation may be more complex |
| Limited capacity | Often larger but constrained |
| Stack overflow risk | Fragmentation and allocation failure risk |

Embedded applications frequently minimize dynamic allocation in critical paths because it can introduce unpredictable execution time and fragmentation.

## Static and Dynamic Memory Allocation

Static allocation:

- Memory requirements known at build time.
- Predictable resource use.
- Often preferred in safety-critical firmware.

Dynamic allocation:

- Flexible memory use.
- Useful for variable-sized workloads.
- Requires allocation-failure handling.
- Can fragment memory.

## Memory Fragmentation

Fragmentation occurs when available memory becomes divided into blocks that cannot efficiently satisfy allocation requests.

Types:

- Internal fragmentation.
- External fragmentation.

Mitigation strategies:

- Static allocation.
- Fixed-size memory pools.
- Slab allocators.
- Region-based allocation.
- Carefully designed object lifetimes.

## Memory Alignment

Processors and hardware peripherals may require data to be aligned to particular boundaries.

Example:

A 32-bit value may be expected at an address divisible by four.

Misalignment can cause:

- Performance degradation.
- Additional memory accesses.
- Hardware exceptions on some architectures.
- Incorrect peripheral access if requirements are violated.

## Endianness

Endianness defines byte ordering in multi-byte values.

Big-endian:

```text
Value: 0x12345678

Address:
A     A+1   A+2   A+3
12    34    56    78
```

Little-endian:

```text
Value: 0x12345678

Address:
A     A+1   A+2   A+3
78    56    34    12
```

Endianness matters when exchanging binary data between processors and network devices.

## Memory-Mapped I/O

Many embedded processors expose peripheral registers through memory addresses.

A CPU can interact with peripherals by reading or writing these registers.

```text
CPU
 |
 v
MEMORY ADDRESS SPACE
 |
 +---- RAM
 |
 +---- FLASH
 |
 +---- GPIO REGISTERS
 |
 +---- TIMER REGISTERS
 |
 +---- UART REGISTERS
 |
 +---- ADC REGISTERS
```

Peripheral registers are often declared using volatile-qualified access in C, subject to compiler, architecture, and device-specific rules.

`volatile` prevents certain compiler optimizations of accesses. It does not guarantee atomicity, mutual exclusion, memory ordering across all contexts, or thread safety.

---

# 27.4 EMBEDDED C AND C++ PROGRAMMING

C and C++ remain central languages in embedded software because they offer low-level hardware access, predictable data representations, and efficient execution.

## Why C Is Used

- Direct memory access.
- Bit-level operations.
- Low runtime overhead.
- Mature compiler support.
- Broad microcontroller ecosystem.
- Hardware register access.
- Portable firmware libraries.

## Embedded C Fundamentals

Important topics:

- Integer types.
- Fixed-width integer types.
- Pointers.
- Arrays.
- Structures.
- Unions.
- Enumerations.
- Bitwise operations.
- Preprocessor directives.
- Interrupt functions.
- Memory qualifiers.
- Linker scripts.

## Fixed-Width Integer Types

The `<stdint.h>` header provides types such as:

| Type | Width |
|---|---:|
| `uint8_t` | 8 bits |
| `int8_t` | 8 bits |
| `uint16_t` | 16 bits |
| `int16_t` | 16 bits |
| `uint32_t` | 32 bits |
| `int32_t` | 32 bits |
| `uint64_t` | 64 bits |

Fixed-width types help define hardware registers, protocol fields, and binary data structures.

## Bitwise Operations

Embedded programming frequently manipulates individual register bits.

| Operation | Meaning |
|---|---|
| AND `&` | Mask or test bits |
| OR `|` | Set bits |
| XOR `^` | Toggle bits |
| NOT `~` | Invert bits |
| Left shift `<<` | Shift bits left |
| Right shift `>>` | Shift bits right |

Conceptual example:

```c
#define LED_PIN (1U << 5)

GPIO_REG |= LED_PIN;   // Set bit
GPIO_REG &= ~LED_PIN;  // Clear bit
GPIO_REG ^= LED_PIN;   // Toggle bit
```

Actual register access must follow the microcontroller reference manual. Some registers use write-one-to-clear or other special semantics.

## Pointers and Memory Access

Pointers are used for:

- Register access.
- Buffer management.
- Peripheral drivers.
- DMA buffers.
- Memory-efficient data structures.

Incorrect pointer handling can cause:

- Memory corruption.
- Bus faults.
- Buffer overflows.
- Invalid peripheral access.
- Security vulnerabilities.

## Structures and Unions

Structures group related fields.

Unions allow different representations to share memory.

They are useful in:

- Protocol parsing.
- Hardware register descriptions.
- Sensor data.
- Configuration objects.

However, using C bitfields for hardware registers or assuming a structure has a portable binary wire format can be unsafe because layout and representation may be implementation-dependent.

## Volatile

The `volatile` qualifier tells the compiler that an object may change in ways not represented by ordinary program flow.

Common examples:

- Hardware registers.
- Variables updated by interrupt handlers.
- Certain memory-mapped status locations.

It does not make compound operations atomic.

## Const

`const` indicates that an object should not be modified through that particular access path.

It is useful for:

- Read-only configuration.
- Constant tables.
- API contracts.
- Flash-resident data where supported.

## Static

The `static` keyword can control storage duration or linkage.

At file scope, it commonly limits symbol visibility to the translation unit.

At function scope, it gives a local variable static storage duration.

## C++ for Embedded Systems

C++ provides additional abstraction mechanisms:

- Classes.
- Templates.
- Namespaces.
- RAII.
- Strong typing.
- Compile-time programming.
- Standard library facilities.

Potential benefits:

- Better modularity.
- Resource ownership.
- Type safety.
- Reusable drivers.
- Zero-cost abstractions when implemented appropriately.

Potential concerns:

- Dynamic allocation.
- Exceptions.
- Runtime initialization.
- Code size.
- Toolchain support.
- Uncontrolled abstraction complexity.

Embedded C++ does not inherently have unpredictable performance. Predictability depends on the features used and the implementation.

## RAII

Resource Acquisition Is Initialization ties resource lifetime to object lifetime.

It is useful for managing:

- Locks.
- Peripheral ownership.
- Communication sessions.
- Memory buffers.
- File handles in embedded Linux.

## Coding Standards

Relevant practices:

- MISRA C.
- MISRA C++.
- CERT C.
- CERT C++.
- AUTOSAR C++ guidelines.

These provide guidance for safer and more maintainable embedded software.

---

# 27.5 RUST FOR EMBEDDED SYSTEMS

Rust is increasingly relevant to embedded systems because it combines low-level control with compile-time memory-safety guarantees.

## Why Rust?

Rust offers:

- Ownership.
- Borrowing.
- Lifetime checking.
- Strong type safety.
- Pattern matching.
- Zero-cost abstractions.
- Concurrency safety mechanisms.
- `no_std` support.

## Ownership

Each value has an owner.

When the owner goes out of scope, the value is dropped unless ownership is transferred.

This helps prevent many memory-management errors.

## Borrowing

Rust allows references without transferring ownership.

Two major reference types:

- Shared references: `&T`.
- Mutable references: `&mut T`.

The borrowing rules help prevent data races and invalid reference use in safe Rust.

## Lifetimes

Lifetimes describe how long references remain valid.

They help the compiler verify that references do not outlive their underlying data.

## `no_std`

The `no_std` attribute disables the standard library.

This is important for systems without an operating-system environment.

Embedded Rust commonly uses:

- `core`.
- `alloc` where a suitable allocator exists.
- Hardware abstraction crates.
- Peripheral access crates.
- Embedded HAL.
- RTIC.
- Embassy.

## Embedded Rust Architecture

```text
+--------------------------------+
|       APPLICATION LOGIC        |
+--------------------------------+
|     EMBEDDED RUST LIBRARIES    |
+--------------------------------+
|    HARDWARE ABSTRACTION LAYER  |
+--------------------------------+
|     PERIPHERAL ACCESS CRATES   |
+--------------------------------+
|          MCU HARDWARE          |
+--------------------------------+
```

## Unsafe Rust

`unsafe` allows operations that require additional programmer guarantees.

Common uses:

- Memory-mapped hardware access.
- DMA interfaces.
- Low-level peripheral drivers.
- Foreign-function interfaces.

Unsafe code should be minimized and carefully reviewed.

## Rust vs C for Embedded

| Dimension | C | Rust |
|---|---|---|
| Hardware ecosystem | Very mature | Growing |
| Memory safety | Programmer-managed | Strong compile-time guarantees in safe code |
| Low-level control | Excellent | Excellent |
| Learning curve | Moderate | Higher |
| Existing firmware code | Extensive | Smaller |
| Concurrency safety | Mostly programmer-managed | Ownership-based guarantees |
| Toolchain support | Broad | Increasingly broad |

Rust does not eliminate all hardware, concurrency, or logic errors. It reduces important classes of memory and data-race bugs.

---

# 27.6 GPIO, ADC, DAC, PWM, AND TIMERS

Microcontrollers communicate with external hardware through peripheral interfaces.

## GPIO

**General Purpose Input/Output** pins can be configured as digital inputs or outputs.

### GPIO Input

Reads an external digital signal.

Examples:

- Push buttons.
- Limit switches.
- Digital sensors.

### GPIO Output

Controls digital signals.

Examples:

- LEDs.
- Relays.
- Enable signals.
- Logic inputs of motor drivers.

Important concepts:

- Input mode.
- Output mode.
- Pull-up.
- Pull-down.
- Push-pull.
- Open-drain.
- Drive strength.
- Pin multiplexing.

## ADC

**Analog-to-Digital Converter** converts an analog voltage into a digital representation.

For an ideal N-bit ADC:

\[
2^N
\]

discrete output levels are available.

For a unipolar ADC with reference voltage \(V_{ref}\), an approximate ideal resolution is:

\[
\Delta V \approx \frac{V_{ref}}{2^N}
\]

For example, a 12-bit ADC has:

\[
2^{12}=4096
\]

possible digital codes.

Important ADC characteristics:

- Resolution.
- Sampling rate.
- Reference voltage.
- Input range.
- Quantization error.
- Offset error.
- Gain error.
- Integral nonlinearity.
- Differential nonlinearity.
- Effective number of bits.

## DAC

**Digital-to-Analog Converter** converts digital values into analog voltage or current.

Applications:

- Audio output.
- Analog control signals.
- Signal generation.
- Instrumentation.

## PWM

**Pulse Width Modulation** controls the average power delivered to a load by varying the fraction of time a signal remains active.

Duty cycle:

\[
D=\frac{T_{ON}}{T}
\]

Percentage duty cycle:

\[
D_{\%}=\frac{T_{ON}}{T}\times100
\]

For an ideal 0-to-\(V\) PWM signal:

\[
V_{avg}=D\cdot V
\]

This average-voltage interpretation assumes an appropriate load or filtering. Motors and switching power systems respond dynamically rather than behaving as simple resistive loads.

Applications:

- Motor speed control.
- LED dimming.
- Servo control.
- Power conversion.

## Timers

Timers are hardware peripherals used for:

- Measuring time intervals.
- Generating periodic interrupts.
- PWM generation.
- Input capture.
- Output compare.
- Event counting.
- Pulse measurement.

## Input Capture

Captures a timer value when an external event occurs.

Useful for:

- Measuring pulse width.
- Measuring frequency.
- Measuring time between events.
- Reading some encoder signals.

## Output Compare

Generates an event when a timer reaches a configured value.

Useful for:

- Periodic signal generation.
- Precise output timing.
- Scheduled hardware events.

## Watchdog Timers

A watchdog monitors system execution.

The application periodically refreshes it when the system is functioning correctly.

If the system becomes stuck and fails to refresh the watchdog, the hardware may reset the processor.

Watchdog design should avoid allowing a malfunctioning task to refresh the watchdog on behalf of a failed critical task.

---

# 27.7 INTERRUPTS AND INTERRUPT HANDLING

An interrupt is an event that causes the processor to suspend its current execution flow and execute an interrupt service routine.

## Interrupt Sources

- External GPIO events.
- Timer events.
- UART reception.
- SPI completion.
- ADC conversion completion.
- DMA events.
- Fault exceptions.
- Watchdog events.

## Interrupt Execution Flow

```text
NORMAL PROGRAM EXECUTION
          |
          v
    INTERRUPT EVENT
          |
          v
    SAVE CPU CONTEXT
          |
          v
    INTERRUPT HANDLER
          |
          v
    RESTORE CPU CONTEXT
          |
          v
RESUME NORMAL EXECUTION
```

## Interrupt Service Routine

An ISR should generally be:

- Short.
- Predictable.
- Bounded.
- Free of unnecessary blocking.
- Careful with shared data.
- Designed to acknowledge hardware events correctly.

Long-running processing should usually be deferred to a task or main-loop context.

## Interrupt Priority

Interrupt priority determines which interrupt is serviced first when multiple interrupts are pending.

Some architectures support nested interrupts, where a higher-priority interrupt can preempt a lower-priority ISR.

## Interrupt Latency

Interrupt latency is the time between an interrupt event and the beginning of the corresponding handler.

Sources of latency include:

- Interrupt masking.
- Higher-priority interrupts.
- Processor state transitions.
- Memory wait states.
- Bus contention.
- Operating-system overhead.

## Interrupt Jitter

Jitter is variation in timing.

A periodic interrupt expected every 1 ms may not execute at exactly the same interval due to other system activity.

Excessive jitter can affect control quality and deadline compliance.

## Shared Data Between ISR and Main Context

A common problem occurs when an ISR updates data that the main program also reads.

Potential issues:

- Race conditions.
- Torn reads.
- Lost updates.
- Inconsistent state.

Solutions may include:

- Atomic operations.
- Critical sections.
- Lock-free queues.
- Double buffering.
- Carefully designed ownership.

`volatile` alone does not solve these concurrency problems.

## Deferred Interrupt Processing

A common pattern:

```text
HARDWARE EVENT
      |
      v
     ISR
      |
      | Record event
      | Notify task
      v
  TASK / MAIN LOOP
      |
      v
  LONGER PROCESSING
```

This reduces ISR execution time and improves system responsiveness.

---

# 27.8 DMA AND PERIPHERAL DATA TRANSFER

**Direct Memory Access (DMA)** allows peripherals to transfer data to or from memory with reduced CPU involvement.

## Why DMA?

Without DMA:

```text
PERIPHERAL
    |
    v
CPU READS DATA
    |
    v
CPU WRITES MEMORY
```

With DMA:

```text
PERIPHERAL
    |
    v
DMA CONTROLLER
    |
    v
MEMORY BUFFER

CPU RECEIVES COMPLETION EVENT
```

## DMA Applications

- UART reception.
- SPI communication.
- ADC sampling.
- Audio processing.
- Camera data acquisition.
- High-speed sensor streams.
- Memory-to-memory transfer.

## DMA Modes

### Normal Mode

Transfers a defined amount of data and stops.

### Circular Mode

Automatically repeats the transfer using a circular buffer.

### Double Buffering

Alternates between two buffers.

While one buffer is processed, the other can receive new data.

```text
         DMA INPUT
             |
       +-----+-----+
       |           |
       v           v
    BUFFER A    BUFFER B
       |           |
       v           v
    PROCESS     RECEIVE
       |           |
       +-----+-----+
             |
             v
       CONTINUOUS FLOW
```

## DMA Design Concerns

- Buffer alignment.
- Buffer ownership.
- Cache coherency.
- Transfer completion.
- Buffer overflow.
- Memory accessibility.
- Peripheral synchronization.
- Interrupt handling.

On processors with data caches, DMA may not automatically maintain cache coherency. Correct cache maintenance or non-cacheable buffer placement may be required.

---

# 27.9 DEVICE DRIVERS AND HARDWARE ABSTRACTION

A device driver provides software access to hardware functionality.

## Driver Responsibilities

- Hardware initialization.
- Register configuration.
- Data transfer.
- Interrupt handling.
- Error reporting.
- Resource management.
- Device state management.

## Driver Architecture

```text
APPLICATION
     |
     v
DEVICE API
     |
     v
DEVICE DRIVER
     |
     v
HARDWARE ABSTRACTION
     |
     v
PERIPHERAL REGISTERS
     |
     v
PHYSICAL DEVICE
```

## Hardware Abstraction Layer

A HAL provides a common interface to hardware-specific operations.

Benefits:

- Portability.
- Code reuse.
- Simplified application development.
- Easier hardware replacement.
- Reduced direct register dependencies.

## Board Support Package

A BSP contains hardware-specific initialization and support code for a board or platform.

Typical components:

- Clock configuration.
- Pin configuration.
- Memory setup.
- Peripheral initialization.
- Interrupt configuration.
- Startup code.
- Board-specific drivers.

## Driver Models

### Polling-Based Drivers

The application repeatedly checks hardware status.

Advantages:

- Simple.
- Easy to understand.
- Useful for low-rate operations.

Limitations:

- CPU time consumption.
- Potentially slower response.
- Less efficient for asynchronous events.

### Interrupt-Based Drivers

Hardware notifies the CPU when events occur.

Advantages:

- Efficient event handling.
- Better responsiveness.
- Less unnecessary polling.

### DMA-Based Drivers

Use DMA for bulk data transfer.

Advantages:

- Lower CPU overhead.
- Better throughput.
- Useful for continuous streams.

---

# 27.10 EMBEDDED COMMUNICATION PROTOCOLS

Embedded systems frequently communicate with sensors, controllers, external devices, and remote services.

## UART

Universal Asynchronous Receiver-Transmitter.

Characteristics:

- Asynchronous serial communication.
- Configurable baud rate.
- Transmit and receive lines.
- Commonly used for debugging and device communication.

Typical configuration:

- Baud rate.
- Data bits.
- Parity.
- Stop bits.
- Flow control.

## SPI

Serial Peripheral Interface.

Characteristics:

- Synchronous communication.
- Clock signal.
- Master-controlled transaction in conventional SPI.
- MOSI and MISO data lines.
- Chip-select signals.

Advantages:

- High speed.
- Simple protocol.
- Full-duplex capability.

Limitations:

- More wiring.
- Chip-select management.
- No universal addressing mechanism.

## I²C

Inter-Integrated Circuit.

Characteristics:

- Two-wire interface.
- Clock and data lines.
- Device addressing.
- Shared bus.
- Open-drain signaling with pull-up resistors.

Common applications:

- Sensor modules.
- EEPROM.
- Real-time clocks.
- Low-speed peripherals.

## CAN

Controller Area Network.

Designed for robust communication in distributed control systems.

Characteristics:

- Message-based communication.
- Arbitration.
- Error detection.
- Fault confinement.
- Multi-node network.

CAN is common in:

- Automotive systems.
- Industrial controllers.
- Robotics.
- Battery systems.

## CAN FD

CAN with Flexible Data-Rate extends conventional CAN with:

- Larger payloads.
- Higher data rates during the data phase.
- Additional protocol considerations.

## LIN

Local Interconnect Network is a lower-cost serial network often used for simpler automotive subsystems.

## USB

Universal Serial Bus supports device communication and power delivery in many embedded applications.

Important concepts:

- Host and device roles.
- Endpoints.
- Descriptors.
- Enumeration.
- Transfer types.
- USB classes.

## Ethernet

Embedded Ethernet enables high-throughput communication.

Applications:

- Industrial controllers.
- Cameras.
- Gateways.
- Networked sensors.
- Embedded Linux systems.

## Protocol Comparison

| Protocol | Main Characteristics | Typical Use |
|---|---|---|
| UART | Simple asynchronous serial | Debugging and modules |
| SPI | Fast synchronous interface | Displays and high-speed sensors |
| I²C | Addressed two-wire bus | Low-speed sensors |
| CAN | Robust message-based bus | Automotive and industrial |
| CAN FD | Extended CAN throughput | Modern control networks |
| LIN | Low-cost serial network | Automotive subsystems |
| USB | Host/device peripheral architecture | External peripherals |
| Ethernet | High bandwidth and networking | Industrial and IP communication |

## Communication Reliability

Important design considerations:

- Framing.
- Checksums.
- CRC.
- Acknowledgments.
- Timeouts.
- Retries.
- Sequence numbers.
- Duplicate detection.
- Buffer management.
- Flow control.
- Error recovery.

A transport protocol's reliability does not automatically guarantee application-level correctness.

---

# 27.11 REAL-TIME SYSTEMS FOUNDATIONS

A real-time system is one whose correctness depends on both the logical result and the time at which the result is produced.

## Real-Time Definition

**Real-time computing** is computing where system behavior must satisfy specified timing constraints.

Examples:

- Airbag deployment.
- Motor control.
- Medical device alarms.
- Industrial protection.
- Flight stabilization.
- Network packet scheduling.

## Types of Real-Time Systems

### Hard Real-Time

Missing a deadline is considered a system failure.

Examples:

- Safety-critical protection functions.
- Certain flight-control operations.

### Firm Real-Time

A result delivered after its deadline has little or no value, although an occasional missed deadline may not necessarily cause catastrophic failure.

Examples:

- Certain industrial inspection decisions.
- Some automated control operations.

### Soft Real-Time

Late results reduce quality or usefulness but do not necessarily cause total system failure.

Examples:

- Multimedia processing.
- User-interface updates.
- Some monitoring dashboards.

## Real-Time Task Model

A periodic task is often described using:

| Parameter | Meaning |
|---|---|
| \(T\) | Period |
| \(C\) | Worst-case execution time |
| \(D\) | Relative deadline |
| \(P\) | Priority |
| \(J\) | Release jitter |

For a periodic task:

\[
f=\frac{1}{T}
\]

Where \(f\) is its execution frequency.

## Timing Constraints

Important concepts:

- Release time.
- Execution time.
- Deadline.
- Response time.
- Latency.
- Jitter.
- Blocking time.
- Context-switch overhead.
- Worst-case execution time.

## Worst-Case Execution Time

**WCET** estimates the maximum time required by a task under a defined execution model and operating assumptions.

WCET analysis is essential in systems with strict timing requirements.

Methods include:

- Static analysis.
- Measurement-based analysis.
- Hybrid approaches.

Measurement alone cannot generally prove a worst-case bound unless the test coverage and assumptions justify it.

## Deadline Miss

A task misses its deadline if it does not complete within its required time window.

Consequences depend on the application:

- Reduced performance.
- Stale sensor information.
- Control instability.
- Missed communication windows.
- Safety failure.

## Determinism

Determinism describes predictable system behavior under defined conditions.

A deterministic real-time system should have sufficiently predictable:

- Execution times.
- Interrupt behavior.
- Scheduling.
- Communication delays.
- Resource access.

Real-time systems need not always be extremely fast. Predictable timing is often more important than average speed.

---

# 27.12 REAL-TIME SCHEDULING

Scheduling determines which task executes and when.

## Task Scheduling

A scheduler manages CPU allocation among competing tasks.

Common scheduling objectives:

- Meet deadlines.
- Minimize response time.
- Preserve priority rules.
- Control latency.
- Prevent starvation.
- Manage resource contention.

## Preemptive Scheduling

A higher-priority task can interrupt a lower-priority task.

Advantages:

- Fast response to important events.
- Better support for priority-based real-time tasks.

Limitations:

- More complex synchronization.
- Context-switch overhead.
- Potential starvation.
- Priority inversion.

## Non-Preemptive Scheduling

A running task continues until it completes, yields, or blocks.

Advantages:

- Simpler execution model.
- Reduced preemption overhead.

Limitations:

- High-priority tasks may wait for lower-priority tasks.
- Response time can increase.

## Rate Monotonic Scheduling

Rate Monotonic Scheduling (RMS) assigns higher priority to tasks with shorter periods.

For independent periodic tasks with deadlines equal to periods and under classical assumptions, a sufficient utilization bound is:

\[
U\leq n(2^{1/n}-1)
\]

Where:

\[
U=\sum_{i=1}^{n}\frac{C_i}{T_i}
\]

As \(n\) approaches infinity, the bound approaches:

\[
\ln 2\approx0.693
\]

This is a sufficient schedulability bound, not a necessary condition. A task set can sometimes be schedulable even when utilization exceeds this bound.

## Earliest Deadline First

EDF assigns the highest priority to the task with the nearest absolute deadline.

Under the classical single-processor model with independent preemptive tasks and deadlines equal to periods, EDF can schedule task sets with utilization up to 100%.

\[
U\leq1
\]

Additional constraints and overheads can reduce practical schedulability.

## Scheduling Comparison

| Algorithm | Priority Basis | Characteristic |
|---|---|---|
| FCFS | Arrival order | Simple |
| Round Robin | Time quantum | Fair time sharing |
| Fixed Priority | Assigned priority | Predictable priority ordering |
| RMS | Task period | Shorter period, higher priority |
| EDF | Absolute deadline | Dynamic priority |
| Least Laxity First | Remaining slack | Prioritizes least available slack |

## Response-Time Analysis

For a fixed-priority task under a simplified preemptive model, response-time analysis can be expressed iteratively:

\[
R_i^{(k+1)}=
C_i+B_i+
\sum_{j\in hp(i)}
\left\lceil\frac{R_i^{(k)}}{T_j}\right\rceil C_j
\]

Where:

- \(R_i\): Response time of task \(i\).
- \(C_i\): Execution time.
- \(B_i\): Blocking time.
- \(hp(i)\): Higher-priority tasks.
- \(T_j\): Period of higher-priority task \(j\).

A task is schedulable if its response time does not exceed its deadline under the model's assumptions.

## Priority Inversion

Priority inversion occurs when a high-priority task is blocked by a lower-priority task holding a required resource.

Example:

```text
HIGH PRIORITY TASK
        |
        | Waits for mutex
        v
LOW PRIORITY TASK
        |
        | Holds mutex
        |
MEDIUM PRIORITY TASK
        |
        | Preempts low-priority task
        v
HIGH PRIORITY TASK REMAINS BLOCKED
```

Solutions include:

- Priority inheritance.
- Priority ceiling protocols.
- Short critical sections.
- Careful resource ownership.
- Avoiding unnecessary shared locks.

---

# 27.13 REAL-TIME OPERATING SYSTEMS

An RTOS is an operating system designed to support predictable task scheduling, synchronization, and timing behavior.

## RTOS Characteristics

- Task scheduling.
- Priority management.
- Interrupt handling.
- Inter-task communication.
- Synchronization.
- Timers.
- Memory management.
- Device drivers.

## RTOS vs General-Purpose OS

| Dimension | RTOS | General-Purpose OS |
|---|---|---|
| Primary objective | Predictable timing | General performance and usability |
| Scheduling | Real-time-oriented | General scheduling |
| Latency | Designed to control latency | May have variable latency |
| Resource usage | Often smaller | Often larger |
| Hardware integration | Often direct | More abstracted |
| Applications | Control systems | Desktops, servers, applications |

A general-purpose OS can support real-time workloads with suitable configuration, and an RTOS does not automatically guarantee deadline compliance. The complete hardware-software system must be analyzed.

## Common RTOS Platforms

| RTOS | Typical Use |
|---|---|
| FreeRTOS | Microcontroller applications |
| Zephyr | Connected and resource-constrained devices |
| ThreadX / Azure RTOS | Embedded and industrial systems |
| QNX | Automotive and industrial systems |
| VxWorks | Aerospace, industrial, and embedded systems |
| RTEMS | Embedded and aerospace applications |
| NuttX | Embedded and IoT systems |
| embOS | Commercial embedded applications |
| Integrity | Safety-oriented embedded applications |

Selection depends on licensing, certification requirements, hardware support, ecosystem, performance, and long-term maintenance.

## RTOS Task Model

A task is an independently scheduled execution unit.

```text
+-----------------------------------+
|              RTOS                 |
|                                   |
| +-------------+  +-------------+  |
| | Task A      |  | Task B      |  |
| | High        |  | Medium      |  |
| +-------------+  +-------------+  |
|                                   |
| +-------------+  +-------------+  |
| | Task C      |  | Idle Task   |  |
| | Low         |  | Background  |  |
| +-------------+  +-------------+  |
+-----------------------------------+
```

## Task States

Common states:

- Ready.
- Running.
- Blocked.
- Suspended.
- Terminated.

```text
          READY
            |
            v
         RUNNING
          /   \
         /     \
        v       v
     BLOCKED  TERMINATED
        |
        v
      READY
```

## Task Priority

Priority determines task importance under a scheduling policy.

Example:

| Task | Priority |
|---|---|
| Emergency shutdown | Highest |
| Motor control | Very high |
| Sensor acquisition | High |
| Communication | Medium |
| Logging | Low |
| Diagnostics | Low |

Actual priority assignments require response-time and safety analysis rather than intuition alone.

## Context Switching

A context switch saves the state of one task and restores another.

The saved context may include:

- CPU registers.
- Stack pointer.
- Program counter.
- Processor status.
- Additional architecture-specific state.

Context switches introduce overhead and should be included in timing analysis.

---

# 27.14 RTOS SYNCHRONIZATION AND COMMUNICATION

Tasks often need to exchange data and coordinate access to shared resources.

## Mutex

A mutex provides exclusive access to a shared resource.

Typical uses:

- Shared configuration.
- Peripheral ownership.
- Shared data structures.

## Semaphore

A semaphore represents a synchronization condition or resource count.

Types:

- Binary semaphore.
- Counting semaphore.

Semaphores can signal events or manage limited resources.

## Mutex vs Semaphore

| Mutex | Semaphore |
|---|---|
| Primarily protects shared resources | Primarily coordinates events or resource counts |
| Has ownership semantics | Usually does not have mutex-style ownership |
| Often supports priority inheritance | Priority inheritance is not generally inherent |
| One owner at a time | Counting semaphore can represent multiple resources |

## Event Groups

Event groups allow tasks to wait for one or more event flags.

Useful for coordinating multiple asynchronous conditions.

## Message Queues

Queues allow tasks to exchange structured data safely.

```text
SENSOR TASK
     |
     | Sensor message
     v
+-------------+
| MESSAGE     |
| QUEUE       |
+-------------+
     |
     v
PROCESSING TASK
```

## Mailboxes

A mailbox is a communication abstraction commonly used to pass a message or pointer between tasks.

Exact semantics depend on the RTOS.

## Critical Sections

A critical section is a region where concurrent access must be controlled.

Potential techniques:

- Mutexes.
- Interrupt masking.
- Atomic operations.
- Lock-free algorithms.

Critical sections should remain short and bounded.

## Deadlock

Deadlock occurs when tasks wait indefinitely for resources held by each other.

Four classical necessary conditions:

1. Mutual exclusion.
2. Hold and wait.
3. No preemption.
4. Circular wait.

Prevention strategies:

- Consistent lock ordering.
- Avoid nested locks.
- Limit resource ownership duration.
- Use timeouts.
- Simplify shared-resource architecture.

## Race Conditions

A race condition occurs when the outcome depends on the relative timing of concurrent operations.

Common causes:

- Shared variables.
- Unsynchronized buffers.
- Interrupt-task interactions.
- Multiple writers.
- Incorrect memory ordering.

## Lock-Free Programming

Lock-free algorithms use atomic operations to coordinate concurrent access without traditional blocking locks.

They can improve responsiveness but require careful reasoning about:

- Atomicity.
- Memory ordering.
- ABA problems.
- Progress guarantees.
- Hardware support.

---

# 27.15 REAL-TIME EMBEDDED DESIGN PATTERNS

Several recurring patterns help structure embedded software.

## Superloop Architecture

A simple main loop repeatedly executes application functions.

```text
INITIALIZATION
      |
      v
+-------------------+
|      SUPERLOOP    |
|                   |
| Read Sensors      |
| Process Inputs    |
| Update Outputs    |
| Run Diagnostics   |
+-------------------+
      |
      +----> REPEAT
```

Advantages:

- Simple.
- Low overhead.
- Suitable for small systems.

Limitations:

- Timing can become difficult as functionality grows.
- Long operations delay other work.
- Scheduling is manually controlled.

## Interrupt-Driven Architecture

Uses hardware interrupts to signal important events.

Useful when:

- Events are asynchronous.
- Polling would waste CPU time.
- Response latency matters.

## RTOS-Based Architecture

Separates functionality into tasks.

Useful for:

- Multiple independent periodic activities.
- Communication handling.
- Concurrent sensor processing.
- More complex applications.

## State Machine Architecture

Represents system behavior as explicit states and transitions.

Example:

```text
          +--------+
          |  IDLE  |
          +--------+
              |
              v
          +--------+
          | ACTIVE |
          +--------+
           /     \
          v       v
      +------+ +--------+
      |ERROR | |COMPLETE|
      +------+ +--------+
          |
          v
       RECOVERY
          |
          v
         IDLE
```

State machines help make operational behavior easier to reason about and test.

## Event-Driven Architecture

Functions execute in response to events.

Examples:

- Button pressed.
- UART message received.
- Sensor threshold exceeded.
- Timer expired.
- Communication completed.

## Producer-Consumer Pattern

One component generates data and another processes it.

A bounded queue separates the two execution rates.

Important considerations:

- Queue capacity.
- Overflow policy.
- Backpressure.
- Data freshness.
- Consumer latency.

## Watchdog Supervision Pattern

A supervisory mechanism checks whether critical tasks are progressing correctly.

The watchdog should be refreshed only after required health conditions are satisfied.

---

# 27.16 EMBEDDED LINUX

Embedded Linux is used when a system requires richer computing capabilities than a typical microcontroller can provide.

## Embedded Linux Characteristics

- Multi-process architecture.
- Virtual memory.
- File systems.
- Networking.
- Device drivers.
- Security facilities.
- Large application ecosystem.

Applications:

- Industrial gateways.
- Smart cameras.
- Routers.
- Edge AI systems.
- Automotive infotainment.
- Robotics computers.

## Linux Boot Process

A simplified boot sequence:

```text
POWER ON
   |
   v
BOOT ROM
   |
   v
BOOTLOADER
   |
   v
KERNEL INITIALIZATION
   |
   v
ROOT FILESYSTEM
   |
   v
INIT / SYSTEM MANAGER
   |
   v
APPLICATION SERVICES
```

## Bootloader

The bootloader initializes hardware sufficiently to load the operating system.

Common responsibilities:

- Hardware initialization.
- Memory configuration.
- Boot source selection.
- Kernel loading.
- Boot verification.
- Recovery mode.

Examples:

- U-Boot.
- Barebox.
- GRUB in applicable environments.

## Linux Kernel

The kernel manages:

- Processes.
- Memory.
- Scheduling.
- Device drivers.
- Filesystems.
- Networking.
- Security mechanisms.

## Root Filesystem

Contains:

- Libraries.
- Executables.
- Configuration.
- Device files.
- System utilities.
- Application files.

## Embedded Linux Build Systems

### Yocto Project

Provides tools and metadata for creating customized Linux distributions.

Important concepts:

- Recipes.
- Layers.
- BitBake.
- Machine configuration.
- Distribution configuration.
- Images.
- SDK generation.

### Buildroot

Automates building an embedded Linux system, including the toolchain, kernel, bootloader, and root filesystem.

### OpenWrt

A Linux distribution and ecosystem primarily associated with networking devices and routers.

## Embedded Linux vs RTOS

| Dimension | Embedded Linux | RTOS |
|---|---|---|
| Application complexity | High | Varies |
| Memory requirements | Generally higher | Often lower |
| Process isolation | Strong support | Depends on RTOS |
| Networking | Extensive ecosystem | Often more specialized |
| Deterministic latency | Requires configuration and analysis | Designed for predictable scheduling |
| User-space applications | Extensive | More limited |
| Typical use | Gateways, edge computers | MCU control and timing-sensitive tasks |

Many systems use both: Linux for high-level functionality and an RTOS or bare-metal controller for low-level timing-sensitive operations.

## Real-Time Linux

Real-time Linux approaches include:

- PREEMPT_RT.
- CPU affinity.
- Priority scheduling.
- Memory locking.
- Interrupt tuning.
- Kernel configuration.
- Hardware isolation.

Even with real-time configuration, latency and deadline behavior must be measured and validated on the target platform.

---

# 27.17 BOOTLOADERS AND FIRMWARE UPDATE SYSTEMS

Firmware updates are essential for maintaining embedded devices throughout their lifecycle.

## Bootloader Responsibilities

- Hardware initialization.
- Firmware image selection.
- Image validation.
- Update management.
- Recovery.
- Boot fallback.

## Firmware Image Structure

A firmware package may contain:

- Image header.
- Version.
- Target hardware identifier.
- Image length.
- Cryptographic hash.
- Digital signature.
- Firmware payload.
- Compatibility metadata.

## Firmware Update Methods

### UART Update

Uses a serial connection.

Useful for development and manufacturing.

### USB Update

Uses USB storage or a connected host.

### Network Update

Downloads firmware through a network.

### OTA Update

Over-the-Air updates deliver firmware through wireless or network communication.

## Secure Boot

Secure boot ensures that only authorized software is executed during the boot process.

Typical sequence:

```text
BOOT ROM
   |
   v
VERIFY BOOTLOADER SIGNATURE
   |
   v
LOAD BOOTLOADER
   |
   v
VERIFY FIRMWARE SIGNATURE
   |
   v
LOAD AUTHORIZED FIRMWARE
   |
   v
EXECUTE
```

## Firmware Authentication

Digital signatures provide authenticity and integrity.

A typical process:

1. The firmware publisher signs the image using a private signing key.
2. The device stores or securely obtains the corresponding trusted public key.
3. The bootloader verifies the signature.
4. The device rejects invalid images.

A cryptographic hash alone does not establish authenticity unless it is protected by a trusted mechanism.

## Firmware Encryption

Firmware encryption protects confidentiality during storage or transfer.

Encryption does not replace signature verification.

A secure update mechanism generally needs authenticity, integrity, rollback protection, and recovery behavior.

## Anti-Rollback Protection

Prevents installation of older vulnerable firmware versions.

Possible mechanisms:

- Monotonic version counters.
- Secure storage.
- Hardware-backed counters.
- Signed version metadata.

## A/B Firmware Updates

Maintains two firmware slots.

```text
          CURRENT FIRMWARE
                 |
          +------+------+
          |             |
          v             v
       SLOT A         SLOT B
       Active         Update
          |             |
          +------|------+
                 |
          VERIFY NEW IMAGE
                 |
                 v
           REBOOT / TEST
                 |
          +------+------+
          |             |
          v             v
       SUCCESS       FAILURE
          |             |
          v             v
       COMMIT        ROLLBACK
```

This approach can improve recoverability if power is lost or the new firmware fails to boot.

## Update Security Requirements

- Authenticate update packages.
- Verify hardware compatibility.
- Protect signing keys.
- Prevent rollback where required.
- Handle interrupted updates.
- Provide recovery mechanisms.
- Maintain update audit records.
- Protect the update transport.
- Validate installation success.

---

# 27.18 POWER MANAGEMENT AND LOW-POWER DESIGN

Power efficiency is important in battery-operated and energy-constrained devices.

## Power Consumption

Electrical power:

\[
P=VI
\]

Energy:

\[
E=Pt
\]

Where:

- \(P\): Power.
- \(V\): Voltage.
- \(I\): Current.
- \(t\): Time.

Battery life depends on usable battery energy and the system's average power consumption, with additional effects from temperature, discharge rate, conversion losses, and battery aging.

## Power Consumption Sources

- CPU.
- Memory.
- Sensors.
- Radio communication.
- Displays.
- Motor drivers.
- Power converters.
- Leakage current.

## Low-Power Modes

Common MCU modes:

- Sleep.
- Deep sleep.
- Standby.
- Shutdown.
- Retention modes.

Names and behavior vary by manufacturer.

## Duty Cycling

Duty cycling alternates active and low-power periods.

Example:

```text
ACTIVE
  |
  | Acquire sensor data
  v
PROCESS
  |
  | Transmit data
  v
SLEEP
  |
  | Wake-up event
  v
ACTIVE
```

## Dynamic Voltage and Frequency Scaling

DVFS adjusts processor voltage and frequency to balance performance and energy consumption.

Reducing frequency can reduce dynamic power, but actual energy savings depend on workload, voltage behavior, and execution time.

## Power-Aware Communication

Wireless communication can consume substantial energy.

Techniques:

- Batch transmissions.
- Reduce unnecessary messages.
- Use sleep schedules.
- Select efficient protocols.
- Optimize transmission power.
- Use event-triggered reporting.

## Battery Management Systems

A BMS monitors and protects rechargeable batteries.

Functions:

- Cell voltage monitoring.
- Current measurement.
- Temperature monitoring.
- State of Charge estimation.
- State of Health estimation.
- Cell balancing.
- Overcurrent protection.
- Overvoltage protection.
- Undervoltage protection.
- Thermal protection.

---

# 27.19 EMBEDDED CYBERSECURITY

Embedded devices are increasingly connected to networks, cloud systems, and remote management platforms.

This creates attack surfaces that must be considered throughout the device lifecycle.

## Embedded Threat Model

Potential threats:

- Unauthorized firmware modification.
- Debug interface exploitation.
- Credential extraction.
- Insecure communication.
- Hardware tampering.
- Malicious updates.
- Bootloader compromise.
- Side-channel attacks.
- Supply-chain compromise.
- Denial of service.

## Secure Hardware Foundations

Security mechanisms may include:

- Hardware Root of Trust.
- Secure Boot.
- Trusted Execution Environment.
- Hardware security modules.
- Secure elements.
- One-Time Programmable memory.
- Debug-port protection.
- Cryptographic accelerators.

## Secure Firmware Development

Important practices:

- Memory-safe design where possible.
- Input validation.
- Bounds checking.
- Secure error handling.
- Stack protection.
- Compiler hardening.
- Signed firmware.
- Dependency management.
- Static analysis.
- Fuzz testing.
- Secure logging.

## Cryptographic Operations

Embedded devices commonly use:

- AES for symmetric encryption.
- SHA-2 or SHA-3 for hashing.
- HMAC for message authentication.
- ECC for public-key cryptography.
- RSA in compatible systems.
- Secure random number generation.

Cryptographic implementation must account for side channels, entropy, key lifecycle, and platform-specific hardware behavior.

## Secure Key Storage

Keys may be stored in:

- Secure elements.
- Hardware security modules.
- TPMs.
- Protected microcontroller memory.
- Dedicated cryptographic hardware.

Private keys should not be embedded as reusable secrets in ordinary application firmware.

## Debug Interface Security

Common interfaces:

- JTAG.
- SWD.
- UART.
- USB boot modes.

Production devices should apply appropriate debug access controls without destroying necessary authorized recovery and maintenance capabilities.

## Secure Update Lifecycle

A secure update architecture should include:

1. Trusted signing infrastructure.
2. Authenticated update packages.
3. Device compatibility checks.
4. Signature verification.
5. Anti-rollback controls.
6. Atomic or recoverable installation.
7. Post-update validation.
8. Auditable update status.

## Embedded Security Standards and Guidance

Relevant references include:

- NIST SP 800-193 — Platform Firmware Resiliency.
- NISTIR 8259 series — IoT cybersecurity guidance.
- IEC 62443 — Industrial automation and control system security.
- ETSI EN 303 645 — Consumer IoT cybersecurity baseline.
- ISO/SAE 21434 — Road vehicle cybersecurity engineering.
- PSA Certified framework.
- Common Criteria.

The appropriate requirements depend on the device's application, deployment environment, and regulatory obligations.

---

# 27.20 FUNCTIONAL SAFETY AND RELIABILITY

Embedded systems often perform functions where failures can cause physical harm or operational disruption.

## Functional Safety

Functional safety is the part of overall safety that depends on correct operation of safety-related systems.

Examples:

- Motor shutdown.
- Overtemperature protection.
- Battery isolation.
- Emergency braking.
- Pressure monitoring.
- Industrial interlocks.

## Safety Lifecycle

```text
HAZARD ANALYSIS
      |
      v
RISK ASSESSMENT
      |
      v
SAFETY REQUIREMENTS
      |
      v
SYSTEM DESIGN
      |
      v
IMPLEMENTATION
      |
      v
VERIFICATION
      |
      v
VALIDATION
      |
      v
OPERATION AND MAINTENANCE
```

## Failure Detection

Common mechanisms:

- Watchdog timers.
- Range checks.
- Sensor plausibility checks.
- Communication timeouts.
- Redundant measurements.
- CRC checks.
- Memory diagnostics.
- Power monitoring.
- Self-tests.

## Fail-Safe vs Fail-Operational

**Fail-safe:** The system transitions to a state intended to minimize risk after a failure.

**Fail-operational:** The system continues to provide required functionality despite certain failures.

Examples:

- A motor controller may shut down safely when feedback is lost.
- A vehicle may retain limited steering or braking capability after a subsystem failure.

The correct behavior depends on the hazard analysis and system requirements.

## Redundancy

Redundancy introduces additional resources to improve reliability or availability.

Types:

- Hardware redundancy.
- Sensor redundancy.
- Computational redundancy.
- Communication redundancy.
- Power redundancy.

Redundant components can still fail together due to common-cause failures.

## Fault Detection, Isolation, and Recovery

FDIR:

- Detects faults.
- Identifies affected components.
- Selects recovery behavior.

Example:

```text
SENSOR FAILURE
      |
      v
FAULT DETECTION
      |
      v
FAULT ISOLATION
      |
      v
DEGRADED MODE
      |
      v
SAFE OPERATION / RECOVERY
```

---

# 27.21 EMBEDDED TESTING AND DEBUGGING

Testing embedded software requires attention to hardware behavior, timing, electrical conditions, and system integration.

## Unit Testing

Tests small software components independently.

Examples:

- CRC calculation.
- Protocol parser.
- State machine.
- Data conversion.
- Control algorithm.

## Integration Testing

Tests interactions between:

- Drivers.
- Middleware.
- Application components.
- Communication interfaces.
- Hardware subsystems.

## Hardware-in-the-Loop

Uses actual embedded hardware connected to simulated physical processes.

Useful for:

- Motor controllers.
- Automotive ECUs.
- Flight controllers.
- Industrial control.

## Software-in-the-Loop

Executes control software against a simulated plant without requiring the target hardware.

## Processor-in-the-Loop

Runs software on a target or representative processor and exchanges data with a simulation environment.

## Debugging Interfaces

| Tool | Purpose |
|---|---|
| GDB | Software debugging |
| JTAG | Hardware-assisted debugging |
| SWD | ARM debugging interface |
| UART | Serial diagnostics |
| Logic analyzer | Digital signal inspection |
| Oscilloscope | Analog and digital waveform analysis |
| CAN analyzer | CAN traffic analysis |
| Power analyzer | Power measurement |

## Static Analysis

Examines code without executing it.

Examples:

- Compiler warnings.
- Cppcheck.
- Clang Static Analyzer.
- Coverity.
- CodeQL.
- MISRA checking tools.

## Dynamic Analysis

Examines program behavior during execution.

Examples:

- Unit tests.
- Integration tests.
- Runtime assertions.
- Sanitizers.
- Fuzzing.
- Stress testing.

## Fuzz Testing

Fuzzing supplies malformed or unexpected input to find crashes, incorrect behavior, and security weaknesses.

Useful targets:

- Protocol parsers.
- Firmware update handlers.
- Binary message decoders.
- Command interpreters.
- File parsers.

## Fault Injection

Intentionally introduces failures to evaluate recovery behavior.

Examples:

- Disconnect a sensor.
- Corrupt a communication frame.
- Delay a message.
- Interrupt power during an update.
- Simulate a memory allocation failure.
- Trigger a watchdog timeout.

---

# 27.22 IoT AND EDGE COMPUTING

Embedded systems are major building blocks of the Internet of Things.

## IoT Architecture

```text
+-----------------------------------+
|             CLOUD                 |
| Storage | Analytics | Management  |
+----------------+------------------+
                 |
              INTERNET
                 |
+----------------v------------------+
|              EDGE                 |
| Gateway | Local Analytics | AI    |
+----------------+------------------+
                 |
          LAN / FIELD NETWORK
                 |
+----------------v------------------+
|            DEVICES                 |
| Sensors | MCUs | Actuators         |
+-----------------------------------+
```

## IoT Device Responsibilities

- Sensor acquisition.
- Data processing.
- Local control.
- Communication.
- Device identification.
- Authentication.
- Firmware updates.
- Health monitoring.

## IoT Protocols

### MQTT

A lightweight publish-subscribe messaging protocol.

Common architecture:

```text
DEVICE A
   |
   | Publish
   v
MQTT BROKER
   |
   | Deliver
   v
DEVICE B / CLOUD SERVICE
```

### CoAP

Constrained Application Protocol supports REST-like communication for constrained environments.

### HTTP/HTTPS

Used for web-based communication and service integration.

### AMQP

A messaging protocol used in enterprise and distributed messaging environments.

### Modbus

An industrial communication protocol used in automation systems.

### OPC UA

Provides industrial interoperability, information modeling, and secure communication capabilities.

## Edge Computing

Edge computing processes data closer to its source.

Benefits:

- Lower communication latency.
- Reduced bandwidth usage.
- Local autonomy.
- Improved resilience during network outages.
- Better control over local data processing.

## Embedded AI

Embedded AI executes machine-learning models on constrained devices.

Applications:

- Predictive maintenance.
- Object detection.
- Keyword recognition.
- Anomaly detection.
- Sensor classification.
- Gesture recognition.

## TinyML

TinyML focuses on machine-learning workloads on low-power microcontrollers and similarly constrained devices.

Typical workflow:

```text
DATA COLLECTION
      |
      v
MODEL TRAINING
      |
      v
MODEL OPTIMIZATION
      |
      v
QUANTIZATION
      |
      v
FIRMWARE INTEGRATION
      |
      v
ON-DEVICE INFERENCE
      |
      v
PERFORMANCE EVALUATION
```

Important optimization methods:

- Quantization.
- Pruning.
- Knowledge distillation.
- Model architecture simplification.
- Operator optimization.
- Hardware acceleration.

Embedded AI must consider memory, inference latency, energy, model robustness, and update mechanisms.

---

# 27.23 EMBEDDED DEVELOPMENT ECOSYSTEM

## Programming and Build Tools

| Tool | Purpose |
|---|---|
| GCC | Compiler |
| Clang/LLVM | Compiler infrastructure |
| CMake | Build configuration |
| Ninja | Build execution |
| Make | Build automation |
| GDB | Debugging |
| OpenOCD | On-chip debugging support |
| CCache | Compiler caching |
| Cargo | Rust package and build management |
| PlatformIO | Embedded development ecosystem |

## IDEs and Vendor Tools

- STM32CubeIDE.
- Keil MDK.
- IAR Embedded Workbench.
- MPLAB X.
- ESP-IDF.
- MCUXpresso.
- SEGGER Embedded Studio.
- VS Code.

## Hardware Tools

- ST-Link.
- J-Link.
- CMSIS-DAP.
- Logic analyzers.
- Oscilloscopes.
- Programmers.
- In-circuit debuggers.
- Power analyzers.

## RTOS and Embedded Platforms

- FreeRTOS.
- Zephyr.
- NuttX.
- ThreadX.
- QNX.
- VxWorks.
- RTEMS.
- Embedded Linux.

## Testing Tools

- Unity.
- CMock.
- Ceedling.
- GoogleTest.
- Renode.
- QEMU.
- Hardware-in-the-loop platforms.
- Fuzzing frameworks.

## Version Control and CI/CD

Embedded projects benefit from:

- Git.
- Code review.
- Automated builds.
- Static analysis.
- Unit testing.
- Firmware artifact signing.
- Hardware compatibility checks.
- Release traceability.

Continuous integration should test firmware builds for all supported hardware targets and configuration variants.

---

# 27.24 PRACTICAL EMBEDDED AND REAL-TIME LABORATORIES

These laboratories progress from peripheral programming to complete embedded systems.

## Laboratory 1 — GPIO and Digital I/O

**Objective:** Understand basic microcontroller I/O.

Tasks:

- Configure GPIO output.
- Control an LED.
- Read a push button.
- Configure pull-up and pull-down resistors.
- Implement software debouncing.
- Measure response time.

Deliverable: Basic GPIO control firmware.

## Laboratory 2 — ADC Sensor Acquisition

**Objective:** Acquire and process analog signals.

Tasks:

- Read a potentiometer.
- Configure ADC resolution.
- Convert digital values into voltage.
- Measure noise.
- Apply a moving-average filter.
- Detect threshold conditions.

Deliverable: Analog sensor acquisition module.

## Laboratory 3 — PWM Motor Control

**Objective:** Control a motor using PWM.

Tasks:

- Configure timer PWM.
- Vary duty cycle.
- Interface with a suitable motor driver.
- Measure speed response.
- Implement safe enable and disable behavior.

Deliverable: Basic motor-control subsystem.

## Laboratory 4 — Timer and Interrupt Handling

**Objective:** Understand event-driven hardware execution.

Tasks:

- Configure periodic timer interrupts.
- Measure interrupt frequency.
- Implement an ISR.
- Transfer events to the main loop.
- Measure interrupt latency.
- Evaluate jitter.

Deliverable: Periodic event-processing firmware.

## Laboratory 5 — UART Communication

**Objective:** Implement serial communication.

Tasks:

- Configure UART.
- Transmit and receive messages.
- Implement message framing.
- Detect invalid input.
- Add CRC checking.
- Implement timeout handling.

Deliverable: Reliable UART communication module.

## Laboratory 6 — SPI and I²C Sensor Integration

**Objective:** Connect external sensors.

Tasks:

- Interface with an SPI peripheral.
- Interface with an I²C sensor.
- Read device identification registers.
- Handle communication errors.
- Validate measurement values.

Deliverable: Reusable sensor drivers.

## Laboratory 7 — DMA-Based Data Acquisition

**Objective:** Reduce CPU involvement in continuous data transfer.

Tasks:

- Configure ADC with DMA.
- Use circular buffers.
- Implement double buffering.
- Handle transfer-complete events.
- Measure CPU utilization.
- Evaluate data loss.

Deliverable: DMA-based acquisition subsystem.

## Laboratory 8 — RTOS Task Scheduling

**Objective:** Build a multitasking embedded application.

Tasks:

- Create periodic tasks.
- Assign priorities.
- Use task delays.
- Implement a message queue.
- Measure task response time.
- Observe context switching.

Deliverable: Multitasking firmware.

## Laboratory 9 — RTOS Synchronization

**Objective:** Understand concurrent resource management.

Tasks:

- Create shared data.
- Protect it with a mutex.
- Use semaphores.
- Demonstrate priority inversion.
- Apply priority inheritance where supported.
- Test for deadlocks.

Deliverable: Synchronization demonstration and analysis.

## Laboratory 10 — Real-Time Scheduling Analysis

**Objective:** Analyze task schedulability.

Tasks:

- Define task periods.
- Estimate WCET.
- Calculate utilization.
- Apply RMS.
- Compare EDF behavior.
- Measure actual execution timing.
- Identify deadline misses.

Deliverable: Real-time task scheduling report.

## Laboratory 11 — Embedded Linux

**Objective:** Build a minimal embedded Linux environment.

Tasks:

- Explore bootloader configuration.
- Build a kernel or customized image.
- Create a root filesystem.
- Configure system services.
- Develop a device-facing application.
- Configure network connectivity.

Tools:

- Buildroot or Yocto.
- Linux.
- U-Boot.
- GCC.

Deliverable: Bootable customized embedded Linux image.

## Laboratory 12 — Secure Firmware Update

**Objective:** Design a recoverable update mechanism.

Tasks:

- Create a firmware image.
- Add version metadata.
- Generate a digital signature.
- Verify the signature.
- Implement image compatibility checks.
- Test interrupted updates.
- Implement fallback behavior.

Deliverable: Signed firmware update workflow.

## Laboratory 13 — Power Optimization

**Objective:** Reduce embedded device energy consumption.

Tasks:

- Measure active power.
- Measure sleep power.
- Implement duty cycling.
- Configure low-power modes.
- Evaluate wake-up sources.
- Compare battery-life estimates.

Deliverable: Power consumption analysis.

## Laboratory 14 — Embedded Communication Gateway

**Objective:** Connect an MCU to a higher-level system.

Tasks:

- Read sensor values.
- Publish data over MQTT through a gateway or supported network interface.
- Implement authentication.
- Handle connection loss.
- Add local buffering.
- Implement reconnect behavior.

Deliverable: Networked embedded sensor system.

## Laboratory 15 — TinyML

**Objective:** Deploy a compact ML model.

Tasks:

- Collect sensor data.
- Train a simple classifier.
- Quantize the model.
- Integrate it into firmware.
- Measure inference latency.
- Measure memory usage.
- Evaluate accuracy on-device.

Deliverable: Embedded inference application.

---

# 27.25 CAPSTONE PROJECTS

## Project A — Secure IoT Sensor Node

Capabilities:

- MCU-based sensor acquisition.
- Low-power operation.
- MQTT communication.
- Device authentication.
- Secure firmware update.
- Fault recovery.
- Remote diagnostics.

Architecture:

```text
SENSORS
   |
   v
MICROCONTROLLER
   |
   +----> LOCAL PROCESSING
   |
   +----> POWER MANAGEMENT
   |
   +----> SECURE COMMUNICATION
                |
                v
           MQTT GATEWAY
                |
                v
              CLOUD
```

## Project B — Real-Time Motor Controller

Capabilities:

- Encoder acquisition.
- PWM generation.
- PID control.
- RTOS scheduling.
- Overcurrent detection.
- Watchdog supervision.
- Fault handling.

Key engineering requirements:

- Bounded control-loop execution.
- Defined sampling period.
- Sensor validity checks.
- Actuator limits.
- Safe shutdown behavior.

## Project C — Embedded Payment Terminal Subsystem

Capabilities:

- Peripheral initialization.
- Card-reader interface integration.
- Secure communication.
- Transaction-state management.
- Persistent transaction records.
- Network retry queue.
- Firmware update support.
- Hardware diagnostics.

Important engineering areas:

- Embedded C.
- RTOS.
- Device drivers.
- Cryptography.
- Secure key management.
- Communication reliability.
- Transaction integrity.
- PCI-related security requirements where applicable.

A real payment terminal must use approved hardware and security architecture; a learning project should use synthetic transaction data and test credentials.

## Project D — Smart Energy Controller

Capabilities:

- Voltage and current acquisition.
- Sensor calibration.
- Power measurement.
- Local control.
- Battery monitoring.
- MQTT reporting.
- Edge analytics.

Potential extensions:

- PV monitoring.
- Battery scheduling.
- Demand response.
- Local anomaly detection.

## Project E — Distributed Industrial Controller

Capabilities:

- Multiple MCU nodes.
- CAN communication.
- Real-time task scheduling.
- Fault detection.
- Redundant measurements.
- Gateway communication.
- Centralized diagnostics.

## Project F — Embedded Robotics Controller

Capabilities:

- Motor control.
- Encoder processing.
- IMU acquisition.
- RTOS tasks.
- ROS 2 communication bridge.
- Watchdog monitoring.
- Emergency-stop integration.

This project directly connects embedded systems with the robotics architecture studied in Topic 26.

---

# 27.26 ADVANCED TOPICS AND RESEARCH DIRECTIONS

## 1. Mixed-Criticality Systems

A mixed-criticality system contains tasks with different levels of assurance and timing requirements.

For example:

- Safety-critical motor shutdown.
- Real-time sensor processing.
- Best-effort logging.
- Background diagnostics.

Research focuses on resource allocation and scheduling while preserving critical functions.

## 2. Time-Sensitive Networking

TSN extends Ethernet with mechanisms for predictable communication.

Relevant concepts:

- Time synchronization.
- Scheduled traffic.
- Traffic shaping.
- Frame preemption.
- Bounded latency.

Applications include industrial automation and coordinated control systems.

## 3. Time-Triggered Architecture

Time-triggered systems schedule operations according to a predetermined global time plan.

Advantages:

- Predictable execution.
- Controlled communication.
- Reduced scheduling ambiguity.

Challenges:

- Clock synchronization.
- Schedule construction.
- Fault handling.
- Integration of asynchronous events.

## 4. Real-Time Communication

Communication itself may have deadlines.

Important concepts:

- Message priority.
- Transmission latency.
- Bus arbitration.
- Jitter.
- Deadline-aware scheduling.
- Network congestion.
- Clock synchronization.

## 5. Hardware Acceleration

Embedded systems increasingly integrate:

- DSPs.
- GPUs.
- NPUs.
- FPGAs.
- Cryptographic accelerators.
- Dedicated signal-processing engines.

The challenge is balancing throughput, latency, energy, memory movement, and determinism.

## 6. FPGA-Based Embedded Systems

Field Programmable Gate Arrays allow hardware logic to be configured after manufacturing.

Applications:

- High-speed signal processing.
- Motor control.
- Protocol processing.
- Hardware acceleration.
- Deterministic parallel processing.

Common hardware-description languages:

- VHDL.
- Verilog.
- SystemVerilog.

## 7. Heterogeneous Computing

A system may combine:

- CPU for general processing.
- MCU for real-time control.
- DSP for signal processing.
- GPU for parallel computation.
- NPU for machine learning.

The software architecture must coordinate these resources without violating timing and data-integrity requirements.

## 8. Formal Methods

Formal methods use mathematical techniques to reason about system correctness.

Examples:

- Model checking.
- Theorem proving.
- Temporal logic.
- State-machine verification.
- Static analysis.
- Contract-based design.

They are particularly valuable for critical control logic and protocol implementations.

## 9. Time-Sensitive Embedded AI

Research combines ML inference with strict timing constraints.

Challenges:

- WCET analysis.
- Model execution variability.
- Hardware accelerator scheduling.
- Memory contention.
- Power consumption.
- Safe fallback behavior.

## 10. Secure and Resilient Embedded Platforms

Future platforms increasingly integrate:

- Hardware roots of trust.
- Remote attestation.
- Secure enclaves.
- Protected boot chains.
- Resilient firmware.
- Runtime integrity monitoring.
- Secure device identity.
- Post-quantum cryptographic migration planning.

---

# 27.27 MASTERY CHECKLIST

## Foundations

- [ ] Explain embedded systems and firmware.
- [ ] Distinguish MCUs, MPUs, and SoCs.
- [ ] Understand CPU architecture and ISAs.
- [ ] Understand memory hierarchy.

## Embedded Programming

- [ ] Use fixed-width integer types.
- [ ] Understand pointers and memory layout.
- [ ] Use bitwise operations correctly.
- [ ] Understand volatile and atomicity.
- [ ] Work with embedded C and C++.
- [ ] Understand Rust ownership and `no_std`.

## Hardware Interfaces

- [ ] Configure GPIO.
- [ ] Understand ADC and DAC.
- [ ] Generate PWM.
- [ ] Configure timers.
- [ ] Handle interrupts.
- [ ] Use DMA.
- [ ] Develop peripheral drivers.

## Communication

- [ ] Explain UART.
- [ ] Explain SPI and I²C.
- [ ] Understand CAN and CAN FD.
- [ ] Understand USB and Ethernet.
- [ ] Implement framing, CRC, timeouts, and retries.

## Real-Time Computing

- [ ] Distinguish hard, firm, and soft real-time systems.
- [ ] Understand WCET.
- [ ] Explain latency and jitter.
- [ ] Understand RMS and EDF.
- [ ] Analyze task response time.
- [ ] Understand priority inversion.
- [ ] Design bounded execution paths.

## RTOS

- [ ] Understand task states.
- [ ] Create and schedule tasks.
- [ ] Use mutexes and semaphores.
- [ ] Understand queues and event groups.
- [ ] Prevent race conditions.
- [ ] Recognize deadlocks.
- [ ] Understand priority inheritance.

## Embedded Linux

- [ ] Understand bootloaders.
- [ ] Understand the Linux kernel.
- [ ] Build a root filesystem.
- [ ] Understand Yocto and Buildroot.
- [ ] Understand real-time Linux configuration.

## Security and Reliability

- [ ] Explain secure boot.
- [ ] Design signed firmware updates.
- [ ] Understand anti-rollback.
- [ ] Apply secure key management.
- [ ] Understand watchdogs and fault recovery.
- [ ] Understand functional safety.
- [ ] Perform embedded testing and fault injection.

## IoT and Advanced Systems

- [ ] Understand MQTT and CoAP.
- [ ] Understand edge computing.
- [ ] Explain TinyML.
- [ ] Understand HIL and SIL.
- [ ] Understand power-aware design.
- [ ] Understand heterogeneous embedded computing.

---

# 27.28 QUICK REVISION

| Concept | Central Idea | Recall Cue |
|---|---|---|
| Embedded system | Dedicated computer inside a larger product | Computing inside devices |
| Firmware | Hardware-oriented software | Device logic |
| MCU | CPU, memory, and peripherals integrated | Control computer |
| MPU | Processor for more complex systems | Application processor |
| SoC | Multiple computing subsystems on one chip | Integrated platform |
| ISA | Processor instruction architecture | CPU language |
| SRAM | Fast volatile memory | Working memory |
| Flash | Nonvolatile programmable storage | Firmware storage |
| Stack | Function execution storage | Call state |
| Heap | Dynamic allocation area | Runtime memory |
| Memory-mapped I/O | Peripherals accessed through addresses | Registers as memory |
| Endianness | Byte ordering | Data representation |
| GPIO | Digital input and output | Pin control |
| ADC | Analog to digital | Measure voltage |
| DAC | Digital to analog | Generate voltage |
| PWM | Duty-cycle-based output control | Average power |
| Timer | Hardware time measurement and scheduling | Precise timing |
| Interrupt | Event-driven processor execution | Immediate notification |
| ISR | Interrupt handler | Short event handler |
| DMA | Peripheral-memory data transfer | CPU-independent transfer |
| HAL | Hardware abstraction | Portable interface |
| Driver | Hardware operation software | Device access |
| UART | Asynchronous serial | Simple serial |
| SPI | Synchronous peripheral bus | Fast peripheral link |
| I²C | Addressed two-wire bus | Shared sensor bus |
| CAN | Robust message bus | Distributed control |
| RTOS | Real-time task management | Predictable scheduling |
| WCET | Worst-case execution time | Maximum task cost |
| RMS | Period-based fixed priority | Shorter period first |
| EDF | Deadline-based dynamic priority | Nearest deadline first |
| Mutex | Exclusive resource ownership | Protect shared resource |
| Semaphore | Synchronization or resource count | Signal and count |
| Priority inversion | High-priority task blocked by lower priority | Priority conflict |
| Embedded Linux | Linux for dedicated devices | Full OS on hardware |
| Bootloader | Loads and verifies software | Startup manager |
| Secure boot | Executes authenticated software | Trusted startup |
| OTA | Remote firmware update | Update over network |
| Watchdog | Detects system non-progress | Recovery supervisor |
| HIL | Real hardware plus simulated plant | Test hardware safely |
| TinyML | ML on constrained hardware | Intelligence at the edge |

---

# 27.29 FINAL CONCEPTUAL SUMMARY

Embedded systems connect software to hardware. Real-time systems add the requirement that computations and responses occur within defined timing constraints.

The essential embedded architecture is:

```text
       APPLICATION LOGIC
               |
               v
       SYSTEM SOFTWARE
               |
               v
       HARDWARE DRIVERS
               |
               v
       MICROCONTROLLER
               |
       +-------+-------+
       |       |       |
       v       v       v
     INPUT  PROCESS  OUTPUT
    SENSORS         ACTUATORS
       |               |
       +-------+-------+
               |
               v
         PHYSICAL WORLD
```

The essential real-time execution model is:

```text
EVENT / TIMER RELEASE
         |
         v
    TASK BECOMES READY
         |
         v
       SCHEDULER
         |
         v
    TASK EXECUTION
         |
         v
    DEADLINE CHECK
         |
         v
   RESULT / CONTROL ACTION
```

A reliable embedded system must combine:

1. Correct hardware selection.
2. Reliable peripheral integration.
3. Predictable memory management.
4. Correct interrupt handling.
5. Appropriate scheduling.
6. Deterministic communication where required.
7. Secure firmware and updates.
8. Power and thermal management.
9. Fault detection and recovery.
10. Verification and validation.

The central lesson is that embedded software cannot be designed independently of hardware, timing, electrical behavior, and operating conditions.

A functionally correct algorithm can still fail as an embedded system if it misses a deadline, corrupts memory, loses a communication message, consumes excessive power, or responds incorrectly to a hardware fault.

---

# 27.30 TRANSITION TO THE NEXT TOPIC

# 28 · ADVANCED & CROSS-CUTTING TOPICS

The next topic connects the major areas of computer science and engineering into broader concepts, emerging research fields, and interdisciplinary architectures.

It will cover:

- Systems thinking and complex systems.
- Cyber-physical systems.
- Systems engineering.
- Formal methods and verification.
- Model-driven engineering.
- Domain-specific languages.
- Programming language theory.
- Advanced distributed computing.
- Event-driven and reactive architectures.
- High-performance computing.
- GPU and heterogeneous computing.
- Parallel algorithm design.
- Scientific computing.
- Numerical stability.
- Digital twins.
- Edge intelligence.
- Federated learning.
- Privacy-preserving computation.
- Explainable and trustworthy AI.
- Human-computer interaction.
- Accessibility engineering.
- Sustainable computing.
- Green software engineering.
- Computational ethics.
- Research methodologies.
- Emerging computing paradigms.

**Connection:** Embedded and real-time systems establish the foundations for reliable physical computing. Advanced and cross-cutting topics examine how these foundations combine with AI, distributed systems, security, mathematics, software architecture, and emerging technologies to create complex modern computing systems.

