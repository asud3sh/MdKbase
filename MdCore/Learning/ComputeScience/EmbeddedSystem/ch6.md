# **Volume II — Embedded Systems Engineering**

# **Chapter 06 — Memory Systems, Boot Processes, and Hardware Initialization**

Stage II — Hardware and Low-Level Programming

Chapter 06

Comprehensive technical reference

15 major sections

## **6.1 — Introduction: Memory as the Foundation of Embedded Computing**

An embedded processor can execute instructions only when those instructions and their required data are available through its memory system.

Memory stores:

- Firmware instructions.
- Constant data.
- Global and static variables.
- Local variables.
- Function parameters.
- Return addresses.
- Runtime state.
- Communication buffers.
- Sensor measurements.
- Configuration parameters.
- Persistent device information.

Memory architecture directly influences the performance, reliability, security, power consumption, and cost of an embedded system.

Unlike desktop computers, many microcontrollers operate with tightly constrained memory capacities. A device may have only a few kilobytes of SRAM and tens or hundreds of kilobytes of Flash. Larger embedded processors may contain external DRAM, caches, multiple memory domains, and sophisticated memory controllers.

Understanding memory is therefore not simply a programming concern. It is a hardware and systems-engineering discipline.

### **6.1.1 The embedded memory architecture**

A simplified embedded memory system:

```
                    CPU CORE
                       |
                +------+------+
                |             |
             Instruction     Data
               Access       Access
                |             |
                +------+------+
                       |
                MEMORY SYSTEM
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
      Flash           SRAM          Cache
        |              |              |
        |              |              |
   Firmware         Runtime        Faster access
   and Constants    Variables      to cached data
        |
        +------------------------------+
                       |
                Memory Interconnect
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
      EEPROM         External        Memory-
      / FRAM          DRAM           mapped I/O
        |
        v
   Persistent Data
```

This is a conceptual architecture. Not every MCU contains every memory type or cache.

### **6.1.2 Memory hierarchy**

Memory systems are organized into levels with different trade-offs.

| Memory level   | Relative speed           | Capacity          | Typical role             |
| -------------- | ------------------------ | ----------------- | ------------------------ |
| CPU registers  | Extremely high           | Very small        | Active computation       |
| CPU cache      | Very high                | Small             | Frequently accessed data |
| SRAM           | High                     | Small to moderate | Runtime data             |
| Internal Flash | Usually slower than SRAM | Moderate          | Firmware and constants   |
| External DRAM  | Moderate to high         | Large             | Application memory       |
| EEPROM / FRAM  | Generally slower writes  | Small             | Persistent configuration |
| External Flash | Device-dependent         | Large             | Firmware and stored data |

The hierarchy is based on the principle that frequently accessed information should be available in faster storage.

However, embedded systems do not always use conventional cache-based hierarchies. Many small MCUs execute directly from internal Flash and use SRAM for runtime data.

## **6.2 — Memory Technologies: SRAM, DRAM, Flash, EEPROM, ROM, and FRAM**

Different memory technologies have different electrical structures and operational characteristics.

### **6.2.1 SRAM — Static Random Access Memory**

SRAM stores information using bistable circuits, typically implemented with transistor-based memory cells.

It retains data while power is supplied and does not require periodic refresh.

Characteristics:

- Volatile.
- Fast read and write access.
- No refresh requirement.
- Relatively expensive per bit.
- Commonly used for MCU working memory.

Typical applications:

- Stack.
- Heap.
- Global variables.
- Peripheral buffers.
- RTOS task stacks.
- DMA buffers.
- Runtime data structures.

Conceptual SRAM cell:

```
          Cross-coupled
          transistor pair

              +------+
              |      |
              v      |
          +--------+ |
          |  SRAM  |-+
          |  Cell  |
          +--------+
              |
          Bit Lines
```

The actual SRAM cell is a transistor-level circuit, often implemented using a six-transistor (6T) structure.

SRAM loses its contents when power is removed.

### **6.2.2 DRAM — Dynamic Random Access Memory**

DRAM stores information using a capacitor and an access transistor.

The capacitor's charge represents the stored bit.

Because the charge gradually leaks, DRAM requires periodic refresh operations.

Characteristics:

- Volatile.
- High storage density.
- Lower cost per bit than SRAM.
- Requires refresh.
- Requires a memory controller.
- Common in embedded Linux and application-processor systems.

```
       DRAM Cell

        Word Line
            |
            v
       +---------+
       | Access  |
       |Transistor|
       +----+----+
            |
            v
         Capacitor
            |
           GND
```

A DRAM cell is smaller than a typical SRAM cell, enabling greater capacity at lower cost.

However, DRAM access requires more complex control, timing, refresh, and initialization.

### **6.2.3 SRAM versus DRAM**

| Property          | SRAM             | DRAM                        |
| ----------------- | ---------------- | --------------------------- |
| Storage mechanism | Bistable circuit | Capacitor charge            |
| Volatile          | Yes              | Yes                         |
| Refresh           | No               | Yes                         |
| Speed             | Generally faster | Generally slower            |
| Density           | Lower            | Higher                      |
| Cost per bit      | Higher           | Lower                       |
| Typical use       | MCU internal RAM | External application memory |

### **6.2.4 Flash memory**

Flash is nonvolatile memory that retains information without power.

It is widely used to store embedded firmware.

Two major categories are:

- NOR Flash.
- NAND Flash.

**NOR Flash**

NOR Flash supports efficient random reads and is commonly used for code storage and execute-in-place systems.

Typical applications:

- MCU program memory.
- Bootloader storage.
- Firmware images.
- Configuration regions.

**NAND Flash**

NAND Flash provides high storage density and is widely used for larger storage devices.

Typical applications:

- Embedded Linux storage.
- eMMC.
- UFS.
- SSDs.
- Data logging.
- Filesystems.

### **6.2.5 NOR versus NAND Flash**

| Property         | NOR Flash          | NAND Flash                                   |
| ---------------- | ------------------ | -------------------------------------------- |
| Random read      | Generally strong   | Page-oriented                                |
| Density          | Usually lower      | Usually higher                               |
| Code execution   | Often supports XIP | Usually requires loading or mapping strategy |
| Erase            | Sector/block based | Block based                                  |
| Write            | Program operations | Page program operations                      |
| Error management | Device-dependent   | Often requires ECC                           |
| Typical use      | Firmware storage   | Bulk storage                                 |

Flash memory has physical constraints that must influence firmware design.

Important characteristics include:

- Erase-before-program behavior.
- Erase block size.
- Page programming size.
- Program and erase time.
- Endurance limits.
- Data retention.
- Read-while-write limitations.
- Protection and locking features.

### **6.2.6 EEPROM**

Electrically Erasable Programmable Read-Only Memory (EEPROM) is nonvolatile memory designed for electrically controlled data updates.

Typical applications:

- Device configuration.
- Calibration parameters.
- Manufacturing information.
- Counters.
- Small persistent records.

EEPROM generally supports smaller-granularity updates than conventional Flash, although its exact behavior depends on the implementation.

Some MCUs do not include physical EEPROM. Firmware may emulate EEPROM using reserved Flash pages.

### **6.2.7 ROM and OTP memory**

**ROM** refers to read-only memory. Its contents are fixed or not normally modified during ordinary device operation.

**OTP (One-Time Programmable) memory** can be programmed once or has a limited irreversible programming mechanism.

Applications include:

- Device identifiers.
- Manufacturing configuration.
- Security configuration.
- Boot configuration.
- Cryptographic provisioning data.

OTP and eFuse mechanisms require careful handling because programmed values may be impossible to reverse.

### **6.2.8 FRAM**

Ferroelectric RAM stores data using ferroelectric material properties.

Common characteristics:

- Nonvolatile.
- Fast writes.
- High write endurance relative to conventional EEPROM and Flash.
- Low write energy in suitable implementations.

FRAM is useful in systems that frequently update small amounts of persistent information.

### **6.2.9 NVRAM and battery-backed memory**

Nonvolatile RAM (NVRAM) is a broad category for memory that retains information without ordinary continuous power.

Implementations may include:

- Battery-backed SRAM.
- FRAM.
- MRAM.
- Other nonvolatile memory technologies.

The term describes a retention property rather than one specific memory-cell architecture.

## **6.3 — Memory Organization and Address Spaces**

The processor uses addresses to identify memory locations and memory-mapped hardware resources.

A memory map defines how those addresses correspond to physical memory and peripherals.

### **6.3.1 Address space**

An address space is the set of addresses that a processor or bus can represent.

For a system with \\(n\\) address bits:

\\[ \text{Addressable locations}=2^n \\]

For example, a 32-bit address space contains:

\\[ 2^{32}=4,294,967,296 \\]

addressable byte locations when the architecture uses byte addressing.

This is a theoretical address-space size. It does not imply that the device contains 4 GiB of physical memory.

### **6.3.2 Example memory map**

Consider a hypothetical 32-bit MCU:

```
        0xFFFFFFFF  +----------------------+
                    | Reserved / System    |
        0xE0000000  +----------------------+
                    | Core Peripherals     |
                    | NVIC / Debug         |
        0xE0100000  +----------------------+
                    | Reserved             |
        0x60000000  +----------------------+
                    | External Memory      |
        0x40000000  +----------------------+
                    | Peripheral Registers|
                    | GPIO / UART / SPI    |
        0x20000000  +----------------------+
                    | SRAM                 |
        0x10000000  +----------------------+
                    | Reserved             |
        0x08000000  +----------------------+
                    | Flash                |
        0x00000000  +----------------------+
                    | Boot / Vector Region|
                    +----------------------+
```

This is illustrative only. Actual address ranges are device-specific.

### **6.3.3 Physical memory versus logical address space**

A processor may expose an address range larger than the physical memory installed in the system.

Address translation or memory-mapping hardware may map:

- Physical RAM.
- Flash.
- Peripheral registers.
- External memory.
- Boot ROM.
- Aliased regions.

On larger application processors, an MMU can translate virtual addresses into physical addresses.

On many MCUs, software accesses a mostly fixed physical memory map without a full virtual-memory system.

### **6.3.4 Memory alignment**

Many processors impose alignment requirements or performance preferences for memory access.

An aligned 32-bit word commonly begins at an address divisible by four.

Examples:

```
Aligned 32-bit address:
0x20000000
0x20000004
0x20000008

Potentially unaligned:
0x20000001
0x20000002
0x20000003
```

Unaligned accesses may:

- Be supported transparently.
- Require multiple bus operations.
- Have lower performance.
- Trigger a fault.

Behavior depends on the processor and memory region.

### **6.3.5 Endianness**

Endianness defines the byte order used to represent multi-byte values in memory.

Suppose the 32-bit value is:

\\[ 0x12345678 \\]

In little-endian representation:

```
Address       Byte
0x1000        0x78
0x1001        0x56
0x1002        0x34
0x1003        0x12
```

In big-endian representation:

```
Address       Byte
0x1000        0x12
0x1001        0x34
0x1002        0x56
0x1003        0x78
```

Endianness matters in:

- Communication protocols.
- Binary file formats.
- Network packet processing.
- Firmware updates.
- Cross-platform serialization.
- Debugging memory dumps.

Never assume the byte order of a protocol matches the processor's native byte order.

## **6.4 — Runtime Memory: Stack, Heap, Globals, and Static Storage**

When firmware executes, its memory is divided into regions that serve different purposes.

A typical C program contains:

- Program instructions.
- Read-only constants.
- Initialized global variables.
- Zero-initialized global variables.
- Dynamically allocated memory.
- Function-call stack.
- Processor-specific runtime regions.

### **6.4.1 Conceptual runtime memory layout**

```
          Higher Addresses
        +----------------------+
        |                      |
        |        Stack         |
        |          |           |
        |          v           |
        |                      |
        |       Free Space      |
        |                      |
        |          ^           |
        |          |           |
        |         Heap         |
        |                      |
        +----------------------+
        | .bss                 |
        +----------------------+
        | .data                |
        +----------------------+
        | .rodata              |
        +----------------------+
        | .text                |
        +----------------------+
          Lower Addresses
```

This is a conceptual arrangement. Actual layouts depend on the architecture, linker script, runtime, and operating environment. Some systems use multiple stacks or separate memory regions.

### **6.4.2 Stack memory**

The stack stores temporary execution state.

Typical contents:

- Local variables.
- Function arguments, depending on calling convention.
- Return addresses.
- Saved registers.
- Exception frames.
- RTOS task context.

Example:

```
void process_sensor(void)
{
    uint16_t sample = 1024;
    uint32_t filtered = sample * 2U;

    consume_value(filtered);
}
```

The compiler may place some variables in registers instead of the stack.

When a function is called, its execution context is managed according to the processor's calling convention.

When the function returns, its stack frame is generally released.

### **6.4.3 Stack overflow**

Stack overflow occurs when execution uses more stack memory than allocated.

Common causes:

- Deep recursion.
- Large local arrays.
- Excessive nested function calls.
- Large interrupt frames.
- Too many RTOS tasks.
- Unexpected interrupt nesting.

Symptoms can include:

- Memory corruption.
- Hard faults.
- Invalid return addresses.
- Unexpected resets.
- Corrupted task state.

Prevention:

- Avoid uncontrolled recursion.
- Minimize large local arrays.
- Allocate task stacks based on measured and analyzed requirements.
- Use stack watermarking.
- Enable stack guards where available.
- Review worst-case interrupt nesting.

### **6.4.4 Heap memory**

The heap supports dynamic memory allocation.

C provides:

```
malloc()
calloc()
realloc()
free()
```

Example:

```
#include <stdlib.h>
#include <stdint.h>

void example(void)
{
    uint8_t *buffer = malloc(128);

    if (buffer == NULL)
    {
        handle_allocation_failure();
        return;
    }

    /* Use buffer */

    free(buffer);
}
```

Dynamic allocation can be useful, but it introduces risks in constrained embedded systems.

Potential problems:

- Heap fragmentation.
- Allocation failure.
- Memory leaks.
- Unpredictable allocation time.
- Difficult worst-case memory analysis.
- Concurrency problems.

For hard real-time systems, fixed-size memory pools or static allocation are often preferable.

### **6.4.5 Global and static variables**

Global variables and static-storage variables exist for the duration of the program.

Example:

```
uint32_t system_counter = 0;

static uint8_t communication_state = 0;

void increment_counter(void)
{
    static uint16_t call_count = 0;
    call_count++;
}
```

These variables are not normally allocated and released like ordinary stack variables.

They contribute to the application's persistent runtime memory footprint.

### **6.4.6 Stack versus heap**

| Property       | Stack                     | Heap                        |
| -------------- | ------------------------- | --------------------------- |
| Allocation     | Automatic execution model | Explicit dynamic allocation |
| Lifetime       | Scope/call dependent      | Until released              |
| Management     | Usually automatic         | Programmer/runtime          |
| Fragmentation  | Usually absent            | Possible                    |
| Typical speed  | Very fast                 | Allocator-dependent         |
| Failure mode   | Stack overflow            | Allocation failure          |
| Predictability | Usually high              | Depends on allocator        |
| Embedded usage | Common                    | Carefully controlled        |

### **6.4.7 RTOS memory organization**

In an RTOS, each task generally has its own stack.

```
             Shared SRAM
        +---------------------+
        | Global Variables    |
        | Shared Buffers      |
        | Kernel Objects      |
        +---------------------+
        | Task A Stack        |
        +---------------------+
        | Task B Stack        |
        +---------------------+
        | Task C Stack        |
        +---------------------+
        | Heap / Memory Pool  |
        +---------------------+
```

The RTOS scheduler switches execution contexts, including stack pointers and saved registers.

Memory sizing must account for every task, interrupt context, kernel object, and communication buffer.

## **6.5 — Linker Scripts and Memory-Region Configuration**

The compiler translates source code into object files, but the linker determines how those objects are arranged into the final executable image.

For embedded systems, the linker must know the physical memory layout.

This is configured using a linker script or an equivalent linker configuration mechanism.

### **6.5.1 Compilation and linking pipeline**

```
      C / C++ / Assembly Source
                  |
                  v
               Compiler
                  |
                  v
              Object Files
                  |
                  v
               Linker
                  |
        +---------+---------+
        |                   |
        v                   v
   Linker Script       Object Symbols
        |                   |
        +---------+---------+
                  |
                  v
            Firmware Image
                  |
                  v
           ELF / BIN / HEX
                  |
                  v
             Programmer
                  |
                  v
              MCU Flash
```

### **6.5.2 Why linker scripts matter**

The linker script defines:

- Memory regions.
- Region origins.
- Region lengths.
- Section placement.
- Stack and heap reservations.
- Entry point.
- Special symbols.
- Load and execution addresses.

For example, the linker must know that executable code belongs in Flash while ordinary runtime variables belong in SRAM.

### **6.5.3 Example memory configuration**

A simplified GNU linker script:

```
MEMORY
{
    FLASH (rx)  : ORIGIN = 0x08000000, LENGTH = 512K
    RAM   (rwx) : ORIGIN = 0x20000000, LENGTH = 128K
}

SECTIONS
{
    .text :
    {
        *(.isr_vector)
        *(.text*)
        *(.rodata*)
    } > FLASH

    .data :
    {
        *(.data*)
    } > RAM AT > FLASH

    .bss :
    {
        *(.bss*)
        *(COMMON)
    } > RAM
}
```

This is an illustrative example. A real linker script must also account for startup symbols, stack configuration, alignment, constructors, special sections, and device-specific memory constraints.

### **6.5.4 VMA and LMA**

Two important linker concepts are:

**VMA — Virtual Memory Address**

The address at which a section is expected to exist during execution.

**LMA — Load Memory Address**

The address where the section's initial contents are stored in the firmware image.

Consider initialized variables:

```
uint32_t threshold = 250;
```

The initial value must be stored in nonvolatile memory but the variable normally resides in SRAM while the program executes.

Conceptually:

```
FLASH:
+----------------------+
| Initial value: 250   |
+----------------------+
           |
           | Copy at startup
           v
SRAM:
+----------------------+
| threshold = 250      |
+----------------------+
```

This is why `.data` often has a Flash load address and an SRAM execution address.

### **6.5.5 Linker symbols**

Linker scripts can define symbols used by startup code.

Typical examples:

- `_sidata`: start of initialized data in Flash.
- `_sdata`: start of `.data` in RAM.
- `_edata`: end of `.data`.
- `_sbss`: start of `.bss`.
- `_ebss`: end of `.bss`.
- `_estack`: initial stack address.

The exact names are toolchain and project dependent.

## **6.6 — Program Sections: .text, .rodata, .data, .bss, and Custom Sections**

Executable firmware is organized into sections.

Each section has a defined role and placement.

### **6.6.1&#x20;**`.text`

Contains executable instructions.

Example:

```
void system_start(void)
{
    initialize_hardware();
}
```

The compiled instructions normally belong in `.text`.

For many MCUs, `.text` resides in Flash.

### **6.6.2&#x20;**`.rodata`

Contains read-only data, such as string literals and constant tables.

Example:

```
const char device_name[] = "Controller-A";
const uint16_t lookup_table[] = {10, 20, 30, 40};
```

These are commonly stored in Flash.

### **6.6.3&#x20;**`.data`

Contains initialized global and static variables.

Example:

```
uint32_t retry_limit = 5;
static uint8_t operating_mode = 2;
```

The initial values are typically stored in Flash and copied to RAM during startup.

### **6.6.4&#x20;**`.bss`

Contains uninitialized or zero-initialized global and static variables.

Example:

```
uint32_t sample_count;
static uint8_t rx_buffer[256];
```

These variables are typically zeroed during startup.

The `.bss` section generally occupies SRAM at runtime but does not need to store every zero byte in the firmware image.

### **6.6.5&#x20;**`.noinit`

Some embedded systems use a `.noinit` section for RAM that startup code deliberately does not clear.

Possible applications:

- Reset-cause records.
- Crash information.
- Retained diagnostic data.
- Warm-reset state.

However, ordinary RAM contents are not guaranteed to survive power loss. Retention must be supported by the hardware and power architecture.

### **6.6.6 Custom sections**

A custom section can place selected data in a specific memory region.

Example:

```
__attribute__((section(".fast_data")))
uint32_t processing_buffer[128];
```

This syntax is compiler-specific.

A linker script must define where `.fast_data` is placed.

Possible uses:

- Fast SRAM.
- DMA-accessible SRAM.
- Retention RAM.
- External memory.
- Special Flash regions.

### **6.6.7 Section comparison**

| Section         | Contents                   | Typical runtime location |
| --------------- | -------------------------- | ------------------------ |
| `.text`         | Executable instructions    | Flash                    |
| `.rodata`       | Read-only constants        | Flash                    |
| `.data`         | Initialized variables      | SRAM                     |
| `.bss`          | Zero-initialized variables | SRAM                     |
| `.noinit`       | Preserved RAM region       | SRAM/retention RAM       |
| `.isr_vector`   | Interrupt vector table     | Boot/vector memory       |
| Custom sections | Device-specific data/code  | Linker-defined           |

### **6.6.8 Inspecting section sizes**

GNU tools provide useful inspection commands:

```
arm-none-eabi-size firmware.elf
```

Detailed section information:

```
arm-none-eabi-objdump -h firmware.elf
```

Symbol inspection:

```
arm-none-eabi-nm -S --size-sort firmware.elf
```

These tools help identify memory consumption and unexpectedly large objects.

## **6.7 — Startup Code, Vector Tables, and Reset Handlers**

Startup code is the bridge between the hardware reset state and the execution of the application.

Before `main()` runs, the processor and runtime environment must be placed into a valid state.

This process is particularly important in bare-metal firmware because there may be no operating system to perform initialization on the application's behalf.

### **6.7.1 What happens immediately after reset?**

The exact sequence depends on the processor architecture. On a typical ARM Cortex-M system, the processor obtains its initial stack pointer and reset-handler address from the vector table.

Conceptually:

```
              RESET EVENT
                   |
                   v
          Processor Reset State
                   |
                   v
          Read Initial MSP Value
                   |
                   v
          Read Reset Handler Address
                   |
                   v
          Execute Reset Handler
                   |
                   v
           Initialize Runtime
                   |
                   v
            Initialize .data
                   |
                   v
             Clear .bss
                   |
                   v
          Configure System Hardware
                   |
                   v
             Call main()
```

Here, MSP means Main Stack Pointer.

### **6.7.2 Interrupt vector table**

The vector table contains addresses of exception and interrupt handlers.

A simplified Cortex-M vector table:

```
+-------------------------------+
| Initial Main Stack Pointer    |
+-------------------------------+
| Reset Handler                 |
+-------------------------------+
| NMI Handler                   |
+-------------------------------+
| HardFault Handler             |
+-------------------------------+
| MemManage Handler             |
+-------------------------------+
| BusFault Handler              |
+-------------------------------+
| UsageFault Handler            |
+-------------------------------+
| Reserved Entries              |
+-------------------------------+
| SVCall Handler                |
+-------------------------------+
| Debug Monitor Handler         |
+-------------------------------+
| PendSV Handler                |
+-------------------------------+
| SysTick Handler               |
+-------------------------------+
| External IRQ 0 Handler        |
+-------------------------------+
| External IRQ 1 Handler        |
+-------------------------------+
| ...                           |
+-------------------------------+
```

The vector table is usually placed at a defined memory location, commonly the beginning of the boot memory region.

Some Cortex-M implementations support relocating the vector table through a vector-table offset register.

### **6.7.3 Reset handler responsibilities**

A simplified reset handler might look like:

```
extern uint32_t _sidata;
extern uint32_t _sdata;
extern uint32_t _edata;

extern uint32_t _sbss;
extern uint32_t _ebss;

extern void SystemInit(void);
extern int main(void);

void Reset_Handler(void)
{
    uint32_t *src = &_sidata;
    uint32_t *dst = &_sdata;

    /* Copy initialized data from Flash to RAM. */
    while (dst < &_edata)
    {
        *dst++ = *src++;
    }

    /* Clear zero-initialized data. */
    for (dst = &_sbss; dst < &_ebss;)
    {
        *dst++ = 0U;
    }

    /* Perform system-level initialization. */
    SystemInit();

    /* Start application. */
    (void)main();

    while (1)
    {
        /* main() should not normally return. */
    }
}
```

This is illustrative C code. Real startup implementations may use assembly, architecture-specific initialization, runtime-library routines, and special handling for memory regions.

### **6.7.4 Startup assembly**

Startup code often includes assembly because some processor state must be configured before ordinary C execution is safe.

Typical responsibilities include:

- Establishing the stack pointer.
- Setting processor mode or control registers.
- Configuring floating-point state where applicable.
- Establishing vector-table location.
- Performing low-level memory initialization.
- Branching to runtime initialization.

### **6.7.5 C runtime initialization**

The C runtime establishes the environment expected by the C language implementation.

It may initialize:

- Global constructors in C++.
- Standard library state.
- Thread-local storage.
- Runtime hooks.
- Application entry point.

The startup process therefore involves more than simply jumping to `main()`.

### **6.7.6 Multiple memory initialization regions**

More advanced systems may have several memory regions:

```
              Flash
                |
        +-------+--------+
        |                |
        v                v
     .data           Fast Data
        |                |
        v                v
      SRAM          Fast SRAM

              Startup Code
                    |
          +---------+---------+
          |                   |
          v                   v
      Copy .data          Copy Fast Data
          |                   |
          +---------+---------+
                    |
                    v
               Application
```

The startup code and linker script must agree on every initialized region.

A mismatch can produce corrupted global variables or failures before application execution begins.

## **6.8 — Boot ROM, Bootloaders, and Application Handoff**

A boot process determines how the device moves from reset into a valid application.

A simple MCU may execute its application directly from Flash. More sophisticated devices use immutable boot ROM, a first-stage bootloader, a second-stage bootloader, and one or more application images.

### **6.8.1 Boot ROM**

Boot ROM is nonvolatile memory programmed during chip manufacturing.

It may implement:

- Initial hardware setup.
- Boot-source selection.
- Firmware download.
- Device recovery.
- Image authentication.
- Secure boot initialization.

Because Boot ROM is normally immutable, its behavior is part of the device's fundamental trust architecture.

### **6.8.2 Bootloader**

A bootloader is firmware responsible for preparing or selecting the application.

Common functions:

- Firmware updates.
- Image validation.
- Recovery.
- Version selection.
- Rollback.
- Device provisioning.
- Debug or manufacturing modes.

A bootloader can reside in protected internal Flash or a separate memory device.

### **6.8.3 Common boot architectures**

**Direct application boot**

```
       Reset
         |
         v
    Vector Table
         |
         v
    Reset Handler
         |
         v
      main()
```

**Bootloader-based system**

```
            Reset
              |
              v
          Bootloader
              |
       +------+------+
       |             |
       v             v
   Validate       Recovery
   Firmware       Required?
       |
       v
   Application
```

**Multi-stage boot**

```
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
        Verify Application
               |
               v
        Start Application
```

### **6.8.4 Firmware image layout**

A device with a bootloader might use the following Flash organization:

```
        Flash Memory
+-----------------------------+
| Bootloader                  |
| Protected Region            |
+-----------------------------+
| Application Metadata        |
+-----------------------------+
| Application Image           |
+-----------------------------+
| Configuration Data          |
+-----------------------------+
| Firmware Update Staging     |
+-----------------------------+
| Reserved / Calibration      |
+-----------------------------+
```

Actual placement must respect the MCU's Flash erase sectors, write granularity, protection mechanisms, and boot configuration.

### **6.8.5 Application handoff**

A bootloader must transfer control to the application correctly.

For a Cortex-M application, the conceptual process is:

1. Validate the application image.
2. Determine the application's vector-table location.
3. Read the application's initial stack pointer.
4. Read its reset-handler address.
5. Ensure the processor is in an appropriate state.
6. Configure the vector-table location where supported.
7. Transfer execution to the application's reset handler.

Illustrative pseudocode:

```
void boot_application(uint32_t app_base)
{
    uint32_t app_msp =
        *(volatile uint32_t *)(app_base + 0U);

    uint32_t app_reset =
        *(volatile uint32_t *)(app_base + 4U);

    validate_application(app_base);

    disable_interrupts();
    stop_bootloader_peripherals();

    set_vector_table(app_base);
    set_main_stack_pointer(app_msp);

    jump_to_address(app_reset);
}
```

This is conceptual, not portable production code. A real implementation must account for architecture-specific exception state, interrupt masking, processor mode, pending interrupts, cache and MPU configuration, clock state, security state, and compiler calling conventions. The final stack-pointer change and branch generally require carefully written assembly.

### **6.8.6 Firmware update strategies**

Common update architectures include:

**Single-slot update**

The existing application is overwritten.

Advantages:

- Lower Flash requirements.
- Simpler storage layout.

Risks:

- Power loss during update may leave the device unbootable.
- Recovery can require a separate bootloader or external programming interface.

**Dual-slot update**

Two application slots are available.

```
       Flash Layout

+----------------------+
| Bootloader           |
+----------------------+
| Slot A               |
| Current Firmware     |
+----------------------+
| Slot B               |
| New Firmware         |
+----------------------+
| Metadata             |
+----------------------+
```

The bootloader can validate the new image and select it after a controlled update.

Advantages:

- Safer updates.
- Rollback possibilities.
- Better resilience against interrupted updates.

Disadvantages:

- Greater Flash requirements.
- More complex image-management logic.

**Staging-based update**

A new image is first downloaded to external or reserved storage, validated, and then copied or activated.

The correct strategy depends on memory capacity, update reliability requirements, and recovery architecture.

## **6.9 — Flash Programming, Erase Cycles, Wear, and Endurance**

Flash memory is not ordinary writable RAM.

Its programming and erase operations are constrained by the physical memory technology.

### **6.9.1 Erase-before-program behavior**

Many Flash technologies require an erase operation before a previously programmed region can be rewritten.

A typical conceptual sequence:

```
       Erased Flash
          0xFF
            |
            v
       Program Data
            |
            v
       Programmed State
            |
            v
       Erase Entire Sector
            |
            v
       Erased Flash Again
```

The exact bit-transition behavior and programming restrictions depend on the Flash technology.

### **6.9.2 Flash organization**

Flash is commonly organized into:

- Pages.
- Sectors.
- Blocks.
- Banks.

These terms are not interchangeable across manufacturers.

For example, a device might allow data programming in small units but require a much larger sector erase operation.

This creates an important design constraint: changing one small configuration record may require managing an entire erase sector.

### **6.9.3 Endurance**

Flash endurance is usually specified as a minimum number of program/erase cycles under defined conditions.

Repeatedly writing the same sector can eventually cause wear-related failures.

Applications with frequent data updates should therefore avoid repeatedly erasing one location.

### **6.9.4 Wear leveling**

Wear leveling distributes writes across multiple physical locations.

A simple conceptual design:

```
      Persistent Storage

+-------------------------+
| Record Slot 0           |
+-------------------------+
| Record Slot 1           |
+-------------------------+
| Record Slot 2           |
+-------------------------+
| Record Slot 3           |
+-------------------------+

Each update:
- Write a new record.
- Verify it.
- Mark it valid.
- Retire the old record.
- Reuse sectors in rotation.
```

A robust implementation must account for:

- Interrupted writes.
- Record validity.
- Sequence numbers.
- Checksums.
- Sector erasure.
- Recovery after power loss.
- Wear distribution.

### **6.9.5 Power-fail-safe persistent storage**

A configuration update should not destroy the last valid configuration if power disappears during programming.

One common pattern is a two-record design:

```
             Existing Record
             +-------------+
             | Version 10  |
             | Valid       |
             +-------------+
                    |
                    v
             Write New Record
             +-------------+
             | Version 11  |
             | Incomplete  |
             +-------------+
                    |
                    v
              Verify Data
                    |
                    v
             Mark New Valid
             +-------------+
             | Version 11  |
             | Valid       |
             +-------------+
                    |
                    v
             Retire Old Record
```

At boot, firmware chooses the newest valid record.

The record should include enough metadata to detect incomplete or corrupted writes.

### **6.9.6 Flash endurance and data logging**

Suppose a system logs one record every second.

That produces:

\\[ 86,400 \text{ records/day} \\]

A naive design that erases and rewrites the same Flash sector for every record is unsuitable.

Possible alternatives:

- RAM buffering.
- Batch writes.
- External Flash.
- FRAM.
- SD cards or eMMC.
- Wear-levelled filesystems.
- Circular logs.
- Aggregated statistics rather than raw continuous records.

The storage architecture must be designed around the write rate and expected service life.

## **6.10 — Memory Protection, MPU, and Memory Isolation**

Memory protection prevents software from accessing memory regions in ways that violate system policy.

It is especially important in systems with multiple tasks, safety requirements, or security boundaries.

### **6.10.1 Memory Protection Unit**

An MPU defines access permissions for memory regions.

Depending on the processor, permissions may control:

- Read access.
- Write access.
- Instruction execution.
- Privileged access.
- Unprivileged access.
- Memory attributes.

Example conceptual policy:

| Region               | Read       | Write      | Execute |
| -------------------- | ---------- | ---------- | ------- |
| Application Flash    | Yes        | No         | Yes     |
| Configuration RAM    | Yes        | Yes        | No      |
| Peripheral registers | Yes        | Yes        | No      |
| Secure key region    | Restricted | Restricted | No      |
| Stack region         | Yes        | Yes        | No      |

The actual policy depends on the device's protection architecture.

### **6.10.2 MPU region configuration**

A conceptual layout:

```
             Address Space
        +----------------------+
        | Application Flash    |
        | Read / Execute       |
        +----------------------+
        | Read-only Constants  |
        +----------------------+
        | Task A Memory        |
        | Restricted Access    |
        +----------------------+
        | Task B Memory        |
        | Restricted Access    |
        +----------------------+
        | Peripheral Region    |
        | Privileged Access    |
        +----------------------+
```

On some architectures, MPU region size and alignment are constrained. Certain implementations also support subregions or more advanced region attributes.

### **6.10.3 MPU versus MMU**

| Feature              | MPU                     | MMU                                |
| -------------------- | ----------------------- | ---------------------------------- |
| Primary role         | Access protection       | Address translation and protection |
| Virtual memory       | Usually no              | Yes                                |
| Region configuration | Typically fixed regions | Page-based mappings                |
| Complexity           | Lower                   | Higher                             |
| Typical usage        | MCUs, RTOS              | Application processors, Linux      |
| Address translation  | Generally absent        | Supported                          |

An MPU protects memory access but does not normally provide the virtual-memory abstraction used by a full MMU-based operating system.

### **6.10.4 Memory isolation in an RTOS**

An RTOS with MPU support can restrict individual tasks to their permitted memory regions.

For example:

```
                 MCU
                  |
             MPU Protection
                  |
       +----------+----------+
       |                     |
       v                     v
    Task A                Task B
       |                     |
  Own Stack             Own Stack
  Own Data               Own Data
       |                     |
       +----------+----------+
                  |
           Shared Services
           Controlled Access
```

This reduces the risk that a defective task can corrupt unrelated memory.

However, memory protection is only one layer of system security. It does not replace correct access control, secure boot, cryptographic protection, or safe driver design.

## **6.11 — Cache Architecture and Cache Coherency**

A cache is a small, fast memory that stores copies of frequently accessed instructions or data.

Caches reduce average access latency and can improve processor throughput.

### **6.11.1 Why caches exist**

The CPU may operate much faster than external memory.

Without a cache, the processor may spend significant time waiting for data.

```
          CPU Request
               |
               v
           Cache Lookup
               |
        +------+------+
        |             |
        v             v
      Hit           Miss
        |             |
        v             v
   Return Data    Access Memory
                      |
                      v
                 Fill Cache
                      |
                      v
                  Return Data
```

A cache hit means the requested information is already available in the cache.

A cache miss requires retrieving it from a lower level of the memory system.

### **6.11.2 Cache types**

Common cache types include:

- Instruction cache (I-cache).
- Data cache (D-cache).
- Unified cache.
- Level 1 cache.
- Level 2 cache.
- Level 3 cache.

Small MCUs may have no cache, while higher-performance MCUs and application processors may include one or more cache levels.

### **6.11.3 Cache lines**

Caches transfer data in units called cache lines.

A CPU request for one small value may cause an entire cache line to be fetched.

This can improve performance when nearby data is accessed repeatedly.

It also creates coherency concerns when another hardware agent accesses the same memory.

### **6.11.4 Cache write policies**

Two common policies:

**Write-through**

Writes update the cache and underlying memory together, subject to implementation details.

**Write-back**

Writes update the cache first. Modified data is written to the underlying memory later.

Write-back caches can improve performance but require careful management when DMA or another bus master accesses memory.

### **6.11.5 Cache coherency problem**

Consider a DMA controller writing new data to SRAM.

If the CPU has an older copy of the same memory region in its data cache, the CPU might continue reading stale data.

```
               CPU
                |
                v
             D-Cache
                |
         Old Cached Data
                |
                X
                |
              SRAM
                ^
                |
               DMA
                |
          New Data Written
```

The cache and SRAM no longer represent the same contents.

### **6.11.6 Cache maintenance**

Common cache operations include:

- Clean: write modified cache lines back to memory.
- Invalidate: discard cached copies.
- Clean and invalidate: write back and discard.

A typical DMA data-flow policy:

**CPU writes, DMA reads**

1. CPU writes data into its buffer.
2. Clean relevant cache lines.
3. Start DMA.
4. DMA reads updated memory.

**DMA writes, CPU reads**

1. Ensure the buffer does not contain dirty cache lines that could overwrite DMA data.
2. Prepare or invalidate the relevant cache region as required by the architecture.
3. Start DMA.
4. Wait for DMA completion.
5. Invalidate the relevant cache lines.
6. CPU reads the updated data.

The exact sequence is architecture-specific. Cache-line alignment, memory barriers, and buffer ownership must also be considered.

### **6.11.7 Non-cacheable DMA memory**

Some systems reserve a non-cacheable memory region for DMA buffers.

Advantages:

- Avoids some cache-maintenance requirements.
- Simplifies data ownership.
- Can make DMA integration easier.

Disadvantages:

- CPU accesses may be slower.
- Memory placement becomes more restrictive.
- The interconnect and MPU configuration must support the region.

## **6.12 — DMA Memory Access and Alignment Constraints**

DMA controllers are independent bus masters. Their access to memory is governed by the memory architecture and bus fabric, not merely by the C programming model.

### **6.12.1 DMA-accessible memory**

Not every memory region is necessarily accessible to every DMA controller.

An MCU may contain:

- General-purpose SRAM.
- Core-coupled memory.
- Tightly coupled memory.
- Retention SRAM.
- External SDRAM.
- Peripheral-specific memory regions.

Some regions may be visible to the CPU but inaccessible to a particular DMA engine.

Therefore, DMA buffers must be placed in memory accessible to the selected controller.

### **6.12.2 Alignment**

DMA transfers may require alignment based on:

- Transfer width.
- Bus width.
- Peripheral requirements.
- Cache-line size.
- Memory controller limitations.

For example, a 32-bit DMA transfer may require a four-byte-aligned address on a particular controller.

A buffer might be declared with compiler-specific alignment attributes:

```
#include <stdint.h>

__attribute__((aligned(32)))
static uint8_t dma_buffer[512];
```

The alignment value is illustrative. It must match the architecture and DMA/cache requirements.

### **6.12.3 Transfer width**

DMA controllers commonly support different transfer widths:

- 8-bit.
- 16-bit.
- 32-bit.

The source and destination widths must be compatible with the peripheral and memory layout.

An incorrect transfer width can result in:

- Truncated values.
- Misaligned accesses.
- Unexpected buffer layout.
- Peripheral overrun or underrun.

### **6.12.4 Buffer ownership**

A robust DMA design defines who owns a buffer at each point.

```
        CPU OWNS BUFFER
               |
       Prepare and Configure
               |
               v
         DMA OWNS BUFFER
               |
         Transfer Active
               |
               v
        DMA Completes
               |
               v
         CPU OWNS BUFFER
               |
          Process Data
```

The CPU should not modify or consume a buffer while DMA is actively using it unless the design explicitly supports concurrent access.

### **6.12.5 Double buffering**

Double buffering allows one buffer to be processed while the other is being filled.

```
             ADC / DMA
                 |
         +-------+-------+
         |               |
         v               v
      Buffer A        Buffer B
         |               |
      Processing       Filling
         |               |
         +-------+-------+
                 |
             Swap Roles
```

This is particularly useful in continuous sensor acquisition, audio processing, and high-rate communication.

## **6.13 — Firmware Image Layout, Integrity, and Authenticity**

Firmware is executable software stored in nonvolatile memory.

Its integrity and authenticity are critical because a corrupted or malicious image can compromise the entire embedded system.

### **6.13.1 Firmware image structure**

A firmware image may contain:

```
+-----------------------------+
| Image Header                |
+-----------------------------+
| Image Metadata              |
+-----------------------------+
| Version Information         |
+-----------------------------+
| Hardware Compatibility      |
+-----------------------------+
| Executable Code             |
+-----------------------------+
| Read-only Data              |
+-----------------------------+
| Optional Resource Data      |
+-----------------------------+
| Integrity Information       |
+-----------------------------+
| Digital Signature           |
+-----------------------------+
```

The exact format is product-specific.

### **6.13.2 Firmware integrity**

Integrity ensures that firmware has not been unintentionally or maliciously modified.

Common mechanisms:

- CRC.
- Cryptographic hash.
- Authenticated message.
- Digital signature.

**CRC**

A cyclic redundancy check detects many accidental transmission and storage errors.

It is not a cryptographic security mechanism.

**Cryptographic hash**

A cryptographic hash, such as SHA-256, produces a digest that changes significantly when the input changes.

A hash alone does not prove who created the firmware.

**Digital signature**

A digital signature provides a means to verify that an image was signed by an entity possessing the corresponding private signing key.

The device verifies the signature using an authorized public key.

### **6.13.3 Secure boot**

Secure boot verifies firmware before execution.

A simplified chain of trust:

```
          Immutable Root of Trust
                    |
                    v
          Verify First Boot Stage
                    |
                    v
          Verify Second Boot Stage
                    |
                    v
          Verify Application Image
                    |
                    v
             Execute Firmware
```

Each stage verifies the next stage before transferring control.

The root of trust must itself be protected.

Possible hardware foundations include:

- Boot ROM.
- OTP/eFuse public-key hashes.
- Secure elements.
- Hardware security modules or security subsystems.
- Device-specific key storage.

### **6.13.4 Firmware authenticity versus integrity**

These are related but different properties.

| Property        | Question answered                                  |
| --------------- | -------------------------------------------------- |
| Integrity       | Has the firmware been modified?                    |
| Authenticity    | Was it produced or authorized by a trusted signer? |
| Confidentiality | Can unauthorized parties read its contents?        |
| Freshness       | Is the firmware sufficiently recent?               |
| Compatibility   | Is the image intended for this device?             |

A secure update process should consider all these properties.

### **6.13.5 Anti-rollback protection**

An attacker might attempt to install an older, vulnerable firmware image that was legitimately signed.

Anti-rollback protection prevents the device from accepting firmware below a required security version.

One approach uses a monotonic security-version counter stored in protected nonvolatile memory.

The bootloader checks:

\\[ V\_{\text{image}}\geq V\_{\text{minimum}} \\]

Where:

- \\(V\_{\text{image}}\\) is the security version in the firmware image.
- \\(V\_{\text{minimum}}\\) is the device's minimum accepted version.

The version metadata must itself be authenticated.

### **6.13.6 Firmware update security**

A robust update process should:

1. Authenticate the update source where appropriate.
2. Validate the image format.
3. Check hardware compatibility.
4. Verify the digital signature.
5. Check firmware version and anti-rollback policy.
6. Write the image safely.
7. Verify the stored image.
8. Activate the new image.
9. Confirm successful boot.
10. Preserve a recovery path.

For network-connected devices, update security must also cover transport authentication, credential management, update authorization, and server-side release controls.

## **6.14 — Memory Optimization, Debugging, and Failure Analysis**

Memory optimization is a balance between capacity, performance, predictability, and maintainability.

### **6.14.1 Memory budgeting**

Before implementation, create a memory budget.

Example:

| Component             | SRAM budget |
| --------------------- | ----------- |
| Global variables      | 8 KB        |
| RTOS kernel objects   | 2 KB        |
| Task stacks           | 16 KB       |
| Communication buffers | 8 KB        |
| Sensor acquisition    | 4 KB        |
| Heap / memory pools   | 4 KB        |
| Reserved margin       | 6 KB        |
| **Total**             | **48 KB**   |

The numbers are illustrative.

A system with 64 KB SRAM would have limited remaining headroom and should be assessed for worst-case stack use, buffer growth, and future requirements.

### **6.14.2 Flash budgeting**

Example:

| Component                    | Flash budget |
| ---------------------------- | ------------ |
| Bootloader                   | 24 KB        |
| Application code             | 180 KB       |
| Constants                    | 24 KB        |
| Security and update metadata | 8 KB         |
| Configuration storage        | 8 KB         |
| Reserved update region       | 128 KB       |
| **Total**                    | **372 KB**   |

The layout must also account for erase-sector boundaries and reserved system regions.

### **6.14.3 Reducing Flash usage**

Possible approaches:

- Remove unused code.
- Enable link-time optimization where appropriate.
- Use smaller library implementations.
- Avoid duplicated constant tables.
- Select appropriate integer widths.
- Reduce unnecessary string literals.
- Use compressed resources when beneficial.
- Remove unused C++ runtime features where appropriate.

Optimization must not compromise safety, correctness, or maintainability.

### **6.14.4 Reducing SRAM usage**

Possible approaches:

- Reduce oversized buffers.
- Reuse memory where lifetimes do not overlap.
- Use static memory pools.
- Reduce unnecessary copies.
- Stream data instead of storing everything.
- Review task stack sizes.
- Store immutable data in Flash when appropriate.
- Use DMA and circular buffers carefully.

Moving constants into Flash may reduce SRAM consumption, but the exact behavior depends on the toolchain and memory architecture.

### **6.14.5 Memory inspection tools**

Useful GNU Arm tools include:

```
# Summary of memory usage
arm-none-eabi-size firmware.elf

# Section headers and sizes
arm-none-eabi-objdump -h firmware.elf

# Symbols sorted by size
arm-none-eabi-nm -S --size-sort firmware.elf

# Linker map inspection
cat firmware.map

# Disassembly
arm-none-eabi-objdump -d firmware.elf
```

The linker map file is particularly useful for understanding where memory is being consumed.

### **6.14.6 Stack analysis**

A practical stack-analysis process:

1. Enable stack watermarking or fill patterns.
2. Run representative workloads.
3. Exercise worst-case call paths.
4. Trigger expected interrupt nesting.
5. Inspect maximum stack usage.
6. Add a safety margin.
7. Repeat under production-like conditions.

Runtime watermarking is useful, but it does not prove that every worst-case execution path has been exercised.

Static analysis and call-graph examination can complement runtime measurements.

### **6.14.7 Common memory-related failures**

| Failure                                    | Possible cause                   | Investigation                      |
| ------------------------------------------ | -------------------------------- | ---------------------------------- |
| Hard fault at startup                      | Invalid stack or vector table    | Inspect startup and linker symbols |
| Global variable corruption                 | Incorrect `.data` initialization | Inspect startup copy loop          |
| Random crashes                             | Stack overflow                   | Measure stack usage                |
| Firmware will not boot                     | Incorrect Flash placement        | Inspect linker map and image       |
| DMA data corrupted                         | Alignment or cache issue         | Inspect memory attributes          |
| Configuration lost                         | Flash write interruption         | Review persistence design          |
| Firmware update failure                    | Incorrect image layout           | Validate metadata and offsets      |
| Application fails after bootloader handoff | Incorrect CPU state              | Inspect vector table and handoff   |
| Unexpected memory exhaustion               | Heap fragmentation               | Inspect allocation patterns        |
| Old sensor values                          | Cache coherency problem          | Inspect DMA/cache policy           |

### **6.14.8 Hard fault investigation**

When a Cortex-M processor faults, useful diagnostic information may include:

- Stacked Program Counter.
- Stacked Link Register.
- Stacked Program Status Register.
- Fault status registers.
- Fault address registers, where implemented.
- Current stack pointer.
- Exception return value.

The fault handler should capture enough information to identify the failure without introducing another fault.

## **6.15 — Memory Architecture in Different Embedded Platforms**

Memory architecture varies considerably across embedded product categories.

### **6.15.1 Small bare-metal MCU**

Typical characteristics:

- Internal Flash.
- Internal SRAM.
- No MMU.
- Usually no data cache.
- Direct memory mapping.
- Simple startup code.
- Static allocation common.

Example applications:

- Small sensors.
- Appliances.
- Simple motor controllers.
- Basic instrumentation.

### **6.15.2 RTOS-based MCU**

Typical characteristics:

- Internal Flash and SRAM.
- Multiple task stacks.
- Shared buffers.
- Optional MPU.
- DMA.
- Possibly instruction or data cache.
- Controlled memory pools.

Example applications:

- Industrial controllers.
- Networked sensors.
- Robotics subsystems.
- Secure peripherals.

### **6.15.3 Embedded Linux application processor**

Typical characteristics:

- Boot ROM.
- Multiple boot stages.
- External DRAM.
- eMMC or NAND storage.
- MMU.
- Caches.
- Kernel-managed virtual memory.
- Device tree or equivalent hardware description.
- Filesystem and partition management.

Example applications:

- Payment terminals.
- Industrial gateways.
- Smart cameras.
- Automotive infotainment.
- Edge computing systems.

### **6.15.4 Secure embedded devices**

Security-sensitive devices require special attention to memory protection and firmware lifecycle.

Possible features:

- Immutable boot ROM.
- Secure boot.
- Protected key storage.
- Memory isolation.
- Secure and non-secure execution environments.
- Debug authentication.
- Anti-rollback counters.
- Encrypted storage where appropriate.
- Secure firmware update.

A payment terminal, for example, may use a combination of application memory, protected execution environments, secure key storage, and authenticated firmware lifecycle controls.

### **6.15.5 Comparison**

| Property           | Bare-metal MCU   | RTOS MCU                | Embedded Linux    |
| ------------------ | ---------------- | ----------------------- | ----------------- |
| Typical RAM        | Small            | Small to moderate       | Moderate to large |
| MMU                | Usually absent   | Usually absent          | Usually present   |
| Task isolation     | Limited          | Optional MPU-based      | MMU/process-based |
| Dynamic allocation | Optional         | Controlled              | Common            |
| Boot complexity    | Low              | Moderate                | Higher            |
| Filesystem         | Optional         | Optional                | Common            |
| Cache              | Device-dependent | Device-dependent        | Common            |
| Firmware storage   | Internal Flash   | Internal/external Flash | eMMC/NAND/Flash   |

## **6.16 — Practical Laboratory Exercises**

### **Lab 01 — Inspect the memory map**

**Objective:** Understand the physical memory layout of a selected MCU.

Tasks:

1. Identify the MCU and silicon revision.
2. Locate the datasheet.
3. Find Flash and SRAM regions.
4. Identify peripheral address regions.
5. Locate the vector table.
6. Compare the memory map with the linker script.
7. Document reserved regions.

Deliverable: A labeled MCU memory-map diagram.

### **Lab 02 — Inspect ELF sections**

**Objective:** Understand how compiled firmware occupies memory.

Tasks:

1. Build a small C firmware project.
2. Generate an ELF file.
3. Run `arm-none-eabi-size`.
4. Inspect sections with `objdump`.
5. Inspect symbols with `nm`.
6. Open the linker map.
7. Identify `.text`, `.rodata`, `.data`, and `.bss`.
8. Add a large static buffer and observe the SRAM change.

Deliverable: A firmware memory-usage report.

### **Lab 03 — Understand startup initialization**

**Objective:** Follow the execution path from reset to `main()`.

Tasks:

1. Locate the vector table.
2. Find the reset handler.
3. Inspect `.data` initialization.
4. Inspect `.bss` clearing.
5. Set a breakpoint in the reset handler.
6. Step through startup.
7. Observe the initial stack pointer.
8. Verify that global variables contain expected values.

Deliverable: A startup-sequence trace.

### **Lab 04 — Implement persistent configuration**

**Objective:** Store configuration safely in nonvolatile memory.

Tasks:

1. Reserve a Flash region.
2. Define a versioned record format.
3. Include a sequence number and CRC.
4. Write a new record without destroying the previous valid one.
5. Validate records at startup.
6. Simulate an interrupted update.
7. Verify recovery behavior.

Deliverable: A power-fail-aware configuration-storage module.

### **Lab 05 — Build a simple bootloader architecture**

**Objective:** Understand bootloader and application separation.

Tasks:

1. Reserve a protected bootloader region.
2. Configure an application start address.
3. Generate a separate application image.
4. Validate its vector table.
5. Implement image integrity verification.
6. Implement a controlled handoff.
7. Test invalid-image rejection.

Deliverable: A documented bootloader/application memory layout.

For a production design, extend the lab with authenticated firmware images and anti-rollback controls.

### **Lab 06 — DMA and cache-coherency experiment**

**Objective:** Understand memory ownership and cache behavior.

Tasks:

1. Select hardware with a cache-capable CPU and DMA.
2. Configure a DMA transfer into SRAM.
3. Observe the data through CPU reads.
4. Repeat with appropriate cache maintenance.
5. Compare results.
6. Test buffer alignment.
7. Document the required ownership sequence.

Deliverable: A DMA memory-coherency report.

## **6.17 — Key Terminology and Knowledge Checkpoints**

### **Essential terminology**

| Term            | Meaning                                                  |
| --------------- | -------------------------------------------------------- |
| SRAM            | Static Random Access Memory                              |
| DRAM            | Dynamic Random Access Memory                             |
| NOR Flash       | Flash memory commonly used for code and random reads     |
| NAND Flash      | High-density Flash commonly used for bulk storage        |
| EEPROM          | Electrically Erasable Programmable Read-Only Memory      |
| FRAM            | Ferroelectric Random Access Memory                       |
| OTP             | One-Time Programmable memory                             |
| NVRAM           | Nonvolatile Random Access Memory                         |
| MMU             | Memory Management Unit                                   |
| MPU             | Memory Protection Unit                                   |
| VMA             | Virtual Memory Address                                   |
| LMA             | Load Memory Address                                      |
| ELF             | Executable and Linkable Format                           |
| Linker Script   | Defines executable memory placement                      |
| Vector Table    | Maps exceptions and interrupts to handlers               |
| Reset Handler   | Initial firmware execution handler                       |
| Boot ROM        | Manufacturer-provided immutable boot code                |
| Bootloader      | Firmware responsible for application loading and startup |
| `.text`         | Executable code section                                  |
| `.rodata`       | Read-only data section                                   |
| `.data`         | Initialized global/static variables                      |
| `.bss`          | Zero-initialized global/static variables                 |
| Stack           | Automatic execution memory                               |
| Heap            | Dynamic allocation region                                |
| Cache Line      | Unit of cache data transfer                              |
| Cache Coherency | Consistency of cached and underlying memory              |
| DMA             | Direct Memory Access                                     |
| Wear Leveling   | Distributing writes across storage locations             |
| Secure Boot     | Verification of firmware before execution                |
| Anti-rollback   | Prevention of unauthorized downgrade                     |
| Root of Trust   | Foundational trusted component                           |

### **Knowledge checkpoints**

**01.** Why is SRAM normally used for runtime variables rather than ordinary Flash?

**02.** What is the physical difference between SRAM and DRAM?

**03.** What distinguishes NOR Flash from NAND Flash?

**04.** Why must many Flash devices erase a sector before rewriting it?

**05.** What is the difference between an address space and installed physical memory?

**06.** What is the purpose of memory alignment?

**07.** Explain little-endian and big-endian byte ordering.

**08.** What information is commonly stored on the stack?

**09.** Why can dynamic memory allocation be problematic in real-time systems?

**10.** What is the difference between `.data` and `.bss`?

**11.** Why are initialized global variables copied from Flash to RAM at startup?

**12.** What is the difference between VMA and LMA?

**13.** What information is stored in an interrupt vector table?

**14.** Why does startup code execute before `main()`?

**15.** What is the purpose of a bootloader?

**16.** Why is an application handoff more complex than a simple function call?

**17.** How does wear leveling extend Flash service life?

**18.** What is the difference between an MPU and an MMU?

**19.** How can DMA produce stale data when a data cache is enabled?

**20.** What is the difference between firmware integrity and firmware authenticity?

**21.** Why is a cryptographic hash alone insufficient to establish firmware authenticity?

**22.** How does anti-rollback protection improve firmware security?

**23.** Why must DMA buffers be placed in accessible and correctly aligned memory?

**24.** How would you investigate a firmware image that exceeds the available Flash capacity?

## **6.18 — Chapter Summary**

Memory architecture determines how firmware is stored, executed, protected, updated, and maintained throughout a device's lifetime.

The essential engineering principles are:

1. **Memory technologies have different properties.** SRAM, DRAM, Flash, EEPROM, FRAM, and ROM serve different purposes.
2. **The memory map defines the hardware address layout.** Software must use the actual device memory architecture.
3. **Runtime memory must be managed deliberately.** Stack, heap, global variables, and static storage all consume limited resources.
4. **The linker determines firmware placement.** Linker scripts connect software sections to physical memory.
5. **Startup code establishes the runtime environment.** It initializes memory and prepares the processor before application execution.
6. **Bootloaders control firmware activation.** Their design affects recovery, update reliability, and security.
7. **Flash has physical limitations.** Erase granularity, endurance, retention, and interrupted writes must be considered.
8. **Memory protection reduces fault propagation.** MPU and MMU architectures provide different levels of isolation.
9. **Caches improve performance but introduce coherency requirements.** DMA integration must account for cache maintenance and ownership.
10. **Firmware authenticity is a security requirement.** Secure boot, signatures, and anti-rollback mechanisms protect the device's software lifecycle.
11. **Memory budgeting must be performed early.** Flash and SRAM requirements should be measured, analyzed, and monitored.
12. **Hardware documentation is authoritative.** Startup behavior, memory layout, and protection capabilities must be verified against the exact device documentation.

The central principle is:

> Embedded memory engineering is the discipline of controlling where information resides, how it moves, who can access it, how long it persists, and how reliably it survives faults and power transitions.

# **Volume II — Progress**

**Embedded Systems Engineering**

6 / 24 completed

# **25%**

6 completed · 18 remaining

**Completed chapters**

1. Foundations and Intellectual Principles of Embedded Systems Engineering
2. Electrical and Electronic Engineering Foundations
3. Signals, Sensors, Actuators, and Data Acquisition
4. Digital Logic, Computer Architecture, and Processor Design
5. Microcontrollers, SoCs, Buses, and Peripheral Architectures
6. Memory Systems, Boot Processes, and Hardware Initialization

   **Next — Chapter 07**

Embedded C and Low-Level Systems Programming

## **Next chapter — Chapter 07: Embedded C and Low-Level Systems Programming**

The next chapter will explore:

1. C language foundations for embedded development.
2. Integer types, fixed-width types, and integer promotions.
3. Bitwise operations and register manipulation.
4. Pointers, memory addresses, and pointer arithmetic.
5. `volatile`, `const`, `static`, and `extern`.
6. Structures, unions, enumerations, and memory layout.
7. Memory-mapped I/O and peripheral register programming.
8. Interrupt handlers and shared-state management.
9. Startup code, linker interaction, and embedded runtime behavior.
10. Compiler optimization, undefined behavior, and implementation-defined behavior.
11. Inline assembly and architecture-specific instructions.
12. Bare-metal firmware architecture and superloop design.
13. Embedded build systems, cross-compilation, and toolchains.
14. Debugging, static analysis, MISRA C, and defensive programming.
15. Production-quality Embedded C architecture and practical projects.