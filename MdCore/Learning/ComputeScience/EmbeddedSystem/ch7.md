# **Volume II — Embedded Systems Engineering**

## **Chapter 07 — Embedded C and Low-Level Systems Programming**

STAGE II — HARDWARE AND LOW-LEVEL PROGRAMMING

**Chapter objective:** Develop the ability to write, understand, debug, optimize, and maintain production-quality C firmware that interacts directly with microcontrollers, processors, memory, interrupts, and hardware peripherals.

Embedded C is not a separate programming language from C. It is the engineering practice of using C within constrained hardware environments, where memory, timing, electrical interfaces, compiler behavior, and processor architecture directly influence software correctness.

A program that works correctly on a desktop computer may fail on a microcontroller because of differences in:

- Integer widths and representation.
- Memory layout and address spaces.
- Hardware register behavior.
- Interrupt execution.
- Compiler optimization.
- Stack and heap limitations.
- Alignment and memory access constraints.
- Concurrency between foreground code and interrupt handlers.
- Startup and runtime initialization.

This chapter establishes the low-level programming foundation for the remaining embedded systems volume.

# **1. The Role of C in Embedded Systems**

## **1.1 Why C became foundational**

C occupies an important position between hardware and higher-level programming languages.

It provides:

1. Direct access to memory through pointers.
2. Explicit control over data representation.
3. Bitwise operations.
4. Structures that can represent hardware registers and protocol packets.
5. Low runtime overhead.
6. Predictable compilation into machine instructions, subject to compiler and target behavior.
7. Integration with assembly language.
8. Access to processor-specific instructions and memory-mapped peripherals.

C is particularly useful when software must operate within strict resource constraints.

Examples include:

- Microcontroller firmware.
- Bootloaders.
- Device drivers.
- Real-time operating systems.
- Automotive ECUs.
- Industrial controllers.
- Medical devices.
- Payment terminals.
- Networking equipment.
- Embedded Linux components.
- Hardware abstraction layers.

## **1.2 The embedded software execution model**

A typical embedded application passes through several stages before it executes.

```
             C SOURCE CODE
                   |
                   v
             PREPROCESSOR
                   |
                   v
               COMPILER
                   |
                   v
              ASSEMBLER
                   |
                   v
                OBJECTS
                   |
                   v
                 LINKER
                   |
                   v
             ELF / FIRMWARE
                   |
                   v
          FLASH PROGRAMMING
                   |
                   v
             RESET / BOOT
                   |
                   v
          STARTUP INITIALIZATION
                   |
                   v
             MAIN APPLICATION
                   |
                   v
        HARDWARE / PERIPHERALS
```

Unlike a conventional desktop program, embedded firmware may execute without a full operating system, standard process environment, dynamic loader, or conventional application runtime.

The firmware may be responsible for initializing almost everything.

## **1.3 Bare-metal versus operating-system-based C**

| Characteristic     | Bare-metal C                   | RTOS-based C                | Embedded Linux C           |
| ------------------ | ------------------------------ | --------------------------- | -------------------------- |
| Execution          | Directly on MCU                | RTOS-managed tasks          | Linux processes            |
| Scheduling         | Usually application-controlled | RTOS scheduler              | Linux scheduler            |
| Memory             | Fixed hardware map             | Fixed or configured regions | Virtual memory             |
| Interrupts         | Direct ISR                     | ISR plus RTOS mechanisms    | Kernel-managed             |
| Hardware access    | Direct registers or HAL        | Drivers/HAL                 | Kernel drivers             |
| Standard library   | Often reduced                  | Often reduced               | Usually full libc          |
| Dynamic allocation | Often restricted               | Platform-dependent          | Commonly available         |
| Timing             | Direct hardware control        | Real-time scheduling        | General-purpose scheduling |

The same C language is used across all three environments, but the programming constraints differ considerably.

# **2. C Language Foundations for Embedded Development**

## **2.1 Compilation model**

A C program is transformed through several stages.

### **Preprocessing**

The preprocessor handles:

- `#include`
- `#define`
- Conditional compilation.
- Macro expansion.
- Header guards.

Example:

```
#include <stdint.h>

#define SYSTEM_CLOCK_HZ 48000000U

#if defined(ENABLE_DEBUG)
    #define DEBUG_PRINT(x) debug_print(x)
#else
    #define DEBUG_PRINT(x) ((void)0)
#endif
```

### **Compilation**

The compiler translates C into target-specific assembly or an intermediate representation before generating machine code.

### **Assembly**

Assembly instructions are translated into relocatable object files.

### **Linking**

The linker combines object files and libraries, resolves symbols, and places program sections according to the linker script.

```
main.c       drivers.c       startup.s
   |             |               |
   v             v               v
main.o       drivers.o       startup.o
   |             |               |
   +-------------+---------------+
                 |
                 v
               LINKER
                 |
                 v
             firmware.elf
                 |
                 v
             firmware.bin
```

The linker determines where code and data reside in the target's memory map.

## **2.2 Header files and source files**

A conventional embedded project separates declarations from implementations.

```
firmware/
|
+-- include/
|   +-- gpio.h
|   +-- uart.h
|   +-- timer.h
|
+-- src/
|   +-- main.c
|   +-- gpio.c
|   +-- uart.c
|   +-- timer.c
|
+-- startup/
|   +-- startup.s
|
+-- linker/
    +-- memory.ld
```

Example header:

```
#ifndef GPIO_H
#define GPIO_H

#include <stdint.h>

void gpio_init(void);
void gpio_set(uint32_t pin);
void gpio_clear(uint32_t pin);

#endif
```

Implementation:

```
#include "gpio.h"

void gpio_init(void)
{
    /* Hardware initialization */
}

void gpio_set(uint32_t pin)
{
    /* Set GPIO pin */
}

void gpio_clear(uint32_t pin)
{
    /* Clear GPIO pin */
}
```

The header exposes the interface; the source file implements it.

### **Header engineering principles**

- Use include guards.
- Include only required dependencies.
- Avoid defining ordinary global objects in headers.
- Prefer declarations over implementation details.
- Use explicit types for hardware-facing interfaces.
- Avoid unnecessary macros that evaluate arguments multiple times.
- Keep module interfaces small.

## **2.3 Scope, lifetime, and linkage**

These are three separate concepts.

| Concept  | Meaning                                                                |
| -------- | ---------------------------------------------------------------------- |
| Scope    | Where an identifier can be referenced                                  |
| Lifetime | How long an object exists                                              |
| Linkage  | Whether declarations refer to the same entity across translation units |

Consider:

```
void function(void)
{
    int local = 10;
    static int persistent = 20;
}
```

`local` has automatic storage duration. It normally exists for the execution of the function invocation.

`persistent` has static storage duration. Its lifetime extends throughout program execution.

Another example:

```
static uint32_t internal_counter;
```

At file scope, `static` gives the object internal linkage: other translation units cannot refer to it by declaring the same external symbol.

```
extern uint32_t system_ticks;
```

`extern` declares an object or function defined elsewhere, typically with external linkage.

**Important distinction:** `static` does not always mean the same thing. At file scope it affects linkage; for a local variable it affects storage duration.

# **3. Integer Types and Data Representation**

Embedded firmware frequently manipulates registers, memory addresses, counters, protocol fields, and hardware measurements.

The exact representation of data therefore matters.

## **3.1 Fixed-width integer types**

The `<stdint.h>` header provides fixed-width integer types when supported by the implementation.

| Type       | Width   | Range                      |
| ---------- | ------- | -------------------------- |
| `int8_t`   | 8 bits  | -128 to 127                |
| `uint8_t`  | 8 bits  | 0 to 255                   |
| `int16_t`  | 16 bits | -32,768 to 32,767          |
| `uint16_t` | 16 bits | 0 to 65,535                |
| `int32_t`  | 32 bits | approximately ±2.1 billion |
| `uint32_t` | 32 bits | 0 to 4,294,967,295         |
| `int64_t`  | 64 bits | signed 64-bit range        |
| `uint64_t` | 64 bits | unsigned 64-bit range      |

The exact-width types are optional if the implementation cannot provide the requested representation.

Other useful types include:

```
#include <stdint.h>
#include <stddef.h>
#include <stdbool.h>

uint8_t  sensor_status;
uint16_t adc_value;
uint32_t system_ticks;
uint64_t transaction_counter;

size_t buffer_length;
bool initialized;
```

### **Why&#x20;**`uint8_t`**&#x20;is useful**

An 8-bit register or protocol field should often be represented using `uint8_t`.

```
uint8_t device_address = 0x42U;
```

This communicates the intended data width more clearly than relying on the implementation's `int` width.

## **3.2&#x20;**`int`**,&#x20;**`unsigned int`**, and platform variation**

C does not require `int` to be exactly 32 bits.

The minimum guaranteed widths are determined by the C implementation, not by the name of the type.

On many modern embedded toolchains:

- `char` is 8 bits.
- `short` is 16 bits.
- `int` is 32 bits.
- `long` may be 32 or 64 bits.
- `long long` is at least 64 bits.

But these are not universal guarantees.

Use fixed-width types when the exact representation is important.

## **3.3 Signed and unsigned arithmetic**

Unsigned arithmetic wraps modulo \\(2^N\\), where \\(N\\) is the width of the unsigned type.

For an 8-bit unsigned integer:

\\[ 255 + 1 \equiv 0 \pmod{256} \\]

Example:

```
uint8_t value = 255U;
value = (uint8_t)(value + 1U);

/* value becomes 0 */
```

Signed integer overflow is different.

```
int32_t value = INT32_MAX;
value = value + 1;
```

This produces undefined behavior if the signed addition overflows.

It is not safe to assume that the result will wrap around.

### **Defensive arithmetic**

```
#include <stdint.h>
#include <stdbool.h>
#include <limits.h>

bool add_u32(uint32_t a, uint32_t b, uint32_t *result)
{
    if (result == NULL)
    {
        return false;
    }

    if (UINT32_MAX - a < b)
    {
        return false;
    }

    *result = a + b;
    return true;
}
```

This checks whether addition would overflow before performing it.

## **3.4 Integer promotions**

Small integer types are often promoted to `int` or `unsigned int` during expressions.

Example:

```
uint8_t a = 200U;
uint8_t b = 100U;

int result = a + b;
```

The addition generally takes place after integer promotion, not as an 8-bit operation.

The result is then assigned to `int`.

This matters when manipulating hardware registers.

```
uint8_t status = 0x80U;

if ((status << 1) != 0U)
{
    /* Evaluate promoted integer expression */
}
```

The left operand is promoted before shifting. The result is not necessarily limited to eight bits.

## **3.5 Safe shifts**

The following conditions matter for shift expressions:

- The shift count must not be negative.
- The shift count must be smaller than the width of the promoted left operand.
- Left-shifting a signed value into an unrepresentable result can produce undefined behavior.
- Right-shifting a negative signed value has implementation-defined behavior.

Prefer unsigned operands for bit manipulation.

```
uint32_t mask = UINT32_C(1) << 7;
```

A reusable mask macro should make its intended width explicit:

```
#define BIT_U32(n) (UINT32_C(1) << (n))
```

This macro still requires that `n` be between 0 and 31.

A safer function can validate the bit index:

```
#include <stdint.h>
#include <stdbool.h>

bool make_bit_mask(uint8_t bit, uint32_t *mask)
{
    if ((mask == NULL) || (bit >= 32U))
    {
        return false;
    }

    *mask = UINT32_C(1) << bit;
    return true;
}
```

## **3.6 Integer conversion and narrowing**

Consider:

```
uint16_t measurement = 1000U;
uint8_t output = measurement;
```

The assignment converts a larger integer to a smaller unsigned integer type.

The result is reduced modulo 256.

\\[ 1000 \bmod 256 = 232 \\]

The output becomes 232.

A defensive conversion checks the range:

```
bool to_u8(uint16_t input, uint8_t *output)
{
    if ((output == NULL) || (input > UINT8_MAX))
    {
        return false;
    }

    *output = (uint8_t)input;
    return true;
}
```

## **3.7&#x20;**`size_t`**,&#x20;**`uintptr_t`**, and address representation**

`size_t` is the standard unsigned type used for object sizes and array indexing.

```
size_t buffer_size = sizeof(buffer);
```

`uintptr_t`, when provided, is an unsigned integer type capable of holding a converted `void *` pointer value.

It is useful for certain low-level address calculations, but integer-to-pointer conversions remain implementation-dependent in important respects.

Do not assume that every integer is a valid memory address.

# **4. Bitwise Operations and Register Manipulation**

Bitwise operations are fundamental to embedded programming.

Hardware registers commonly encode multiple independent controls and status flags within a single word.

## **4.1 The fundamental operations**

Assume:

```
uint8_t a = 0b10101100;
uint8_t b = 0b00001111;
```

| Operation   | Operator | Purpose                                   |
| ----------- | -------- | ----------------------------------------- |
| AND         | `&`      | Select bits that are set in both operands |
| OR          | `\\|`    | Set bits from either operand              |
| XOR         | `^`      | Toggle differing bits                     |
| NOT         | `~`      | Invert all bits                           |
| Left shift  | `<<`     | Shift bits toward higher positions        |
| Right shift | `>>`     | Shift bits toward lower positions         |

### **AND**

```
uint8_t result = a & b;
```

```
  10101100
& 00001111
----------
  00001100
```

### **OR**

```
uint8_t result = a | b;
```

```
  10101100
| 00001111
----------
  10101111
```

### **XOR**

```
uint8_t result = a ^ b;
```

```
  10101100
^ 00001111
----------
  10100011
```

### **NOT**

```
uint8_t result = (uint8_t)~a;
```

Remember that integer promotions affect the intermediate expression. The cast makes the intended 8-bit result explicit.

## **4.2 Setting a bit**

To set bit \\(n\\):

\\[ R\_{\text{new}} = R\_{\text{old}} \\;|\\; (1 \ll n) \\]

```
#define REG_ENABLE_BIT 3U

register_value |= BIT_U32(REG_ENABLE_BIT);
```

## **4.3 Clearing a bit**

\\[ R\_{\text{new}} = R\_{\text{old}} \\;\\&\\; \sim(1 \ll n) \\]

```
register_value &= ~BIT_U32(3U);
```

## **4.4 Toggling a bit**

\\[ R\_{\text{new}} = R\_{\text{old}} \\;\oplus\\; (1 \ll n) \\]

```
register_value ^= BIT_U32(3U);
```

## **4.5 Testing a bit**

```
if ((register_value & BIT_U32(3U)) != 0U)
{
    /* Bit 3 is set */
}
```

## **4.6 Working with multi-bit fields**

Suppose a control register contains a two-bit operating mode field.

```
Bit:       7 6 5 4 3 2 1 0
Register:  x x x x M M x x
```

Define:

```
#define MODE_SHIFT       2U
#define MODE_MASK        (UINT32_C(3) << MODE_SHIFT)

#define MODE_DISABLED    0U
#define MODE_INPUT       1U
#define MODE_OUTPUT      2U
#define MODE_ALTERNATE   3U
```

To update the field:

```
uint32_t control = register_value;

control &= ~MODE_MASK;
control |= ((uint32_t)MODE_OUTPUT << MODE_SHIFT);

register_value = control;
```

This preserves unrelated bits.

The general formula is:

\\[ R\_{\text{new}} = (R\_{\text{old}} \land \neg M) \lor (V \land M) \\]

Where:

- \\(R\\) is the original register.
- \\(M\\) is the field mask.
- \\(V\\) is the desired field value.

For production code, validate the value before inserting it into the field.

## **4.7 Why read-modify-write can be dangerous**

Consider:

```
GPIO_REG |= BIT_U32(5U);
```

This may compile into:

1. Read the register.
2. Modify the value.
3. Write the new value.

If hardware or an interrupt modifies the register between the read and write, the update may overwrite that change.

Some hardware registers also have special semantics:

- Write-one-to-clear (W1C).
- Write-zero-to-clear.
- Read-to-clear.
- Set-only.
- Clear-only.
- Toggle-on-write.

A generic read-modify-write operation may be incorrect for these registers.

For example, a W1C status register might require:

```
STATUS_REG = STATUS_FLAG_MASK;
```

It should not automatically be handled using:

```
STATUS_REG |= STATUS_FLAG_MASK;
```

The correct operation depends on the device reference manual.

**Rule:** Never assume a hardware register behaves like ordinary RAM.

# **5. Pointers and Memory Addresses**

Pointers are among the most important features of C for embedded development.

They allow firmware to interact with:

- Peripheral registers.
- Memory buffers.
- DMA regions.
- Communication packets.
- Hardware address spaces.
- Data structures.
- Shared memory.

## **5.1 Understanding pointers**

A variable stores a value. A pointer stores an address that can refer to an object or function.

```
uint32_t counter = 100U;

uint32_t *pointer = &counter;
```

```
             counter
        +----------------+
        |      100       |
        +----------------+
                 ^
                 |
                 | address
                 |
        +----------------+
        |    pointer     |
        +----------------+
```

The address operator `&` obtains the address of an object.

The dereference operator `*` accesses the object through a pointer.

```
uint32_t value = *pointer;

*pointer = 200U;
```

After the assignment, `counter` becomes 200.

## **5.2 Pointer types matter**

```
uint8_t  *byte_ptr;
uint16_t *halfword_ptr;
uint32_t *word_ptr;
```

The type influences:

- Dereference width.
- Pointer arithmetic.
- Alignment requirements.
- Type-based aliasing rules.
- Compiler assumptions.

Pointer arithmetic advances in units of the pointed-to type.

```
uint32_t values[4];

uint32_t *p = values;

p++;
```

If `uint32_t` occupies four bytes, `p` advances by four bytes.

## **5.3 Arrays and pointers**

An array is not a pointer, although its name is converted to a pointer to its first element in many expressions.

```
uint8_t data[5] = {10U, 20U, 30U, 40U, 50U};

uint8_t *p = data;
```

Accessing elements:

```
uint8_t first = p[0];
uint8_t second = p[1];
```

The expression:

```
p[i]
```

is equivalent to:

```
*(p + i)
```

within the valid bounds of the array.

## **5.4 Null pointers**

A null pointer does not point to an object.

```
uint8_t *buffer = NULL;
```

Before dereferencing a pointer received from another function, validate it when the interface permits null pointers.

```
bool process_buffer(uint8_t *buffer, size_t length)
{
    if ((buffer == NULL) && (length != 0U))
    {
        return false;
    }

    /* Process data */

    return true;
}
```

This example allows a null pointer only when the requested length is zero.

## **5.5 Pointer validity**

A pointer must not be dereferenced if it:

- Is null.
- Points outside a valid object.
- Refers to an object whose lifetime has ended.
- Is improperly aligned for the access.
- Has been corrupted.
- Refers to inaccessible hardware memory.
- Violates the implementation's address-space rules.

Example of an invalid pointer:

```
uint32_t *bad_pointer = NULL;

/* Invalid operation */
*bad_pointer = 10U;
```

## **5.6 Pointer arithmetic and bounds**

Valid:

```
uint8_t data[10];

uint8_t *start = &data[0];
uint8_t *end = &data[10];
```

`end` is a valid one-past-the-end pointer. It must not be dereferenced.

Invalid:

```
uint8_t *invalid = &data[11];
```

Creating or using out-of-bounds pointers can itself violate C's pointer arithmetic rules.

## **5.7&#x20;**`const`**&#x20;pointers**

These declarations have different meanings.

```
const uint8_t *p;
```

The pointed-to data cannot be modified through `p`.

```
uint8_t *const p = &data[0];
```

The pointer itself cannot be changed after initialization.

```
const uint8_t *const p = &data[0];
```

Neither the pointer nor the data can be modified through that pointer.

This is particularly useful for read-only configuration tables and memory-mapped status registers.

# **6. Memory-Mapped I/O**

Memory-mapped I/O is a technique in which peripheral registers are accessed through addresses in the processor's memory address space.

A microcontroller may expose GPIO, UART, SPI, I2C, timers, ADCs, and other hardware blocks this way.

## **6.1 Conceptual memory map**

```
        PROCESSOR ADDRESS SPACE
        +-------------------------+
        |                         |
        |     FLASH MEMORY        |
        |     Program code        |
        |                         |
        +-------------------------+
        |                         |
        |       SRAM              |
        |       Variables         |
        |       Stack             |
        |       Heap              |
        |                         |
        +-------------------------+
        |                         |
        |     GPIO REGISTERS      |
        |                         |
        +-------------------------+
        |                         |
        |     UART REGISTERS      |
        |                         |
        +-------------------------+
        |                         |
        |     TIMER REGISTERS     |
        |                         |
        +-------------------------+
        |                         |
        |     ADC / SPI / I2C     |
        |                         |
        +-------------------------+
```

These address regions are defined by the MCU architecture and its memory map.

## **6.2 Accessing a peripheral register**

A simplified example:

```
#include <stdint.h>

#define GPIO_BASE_ADDRESS  UINT32_C(0x40020000)
#define GPIO_OUTPUT_OFFSET UINT32_C(0x14)

#define GPIO_OUTPUT_REG \
    (*(volatile uint32_t *)(GPIO_BASE_ADDRESS + GPIO_OUTPUT_OFFSET))
```

Setting bit 5:

```
GPIO_OUTPUT_REG |= (UINT32_C(1) << 5);
```

This is illustrative, not a portable register definition. The address, access width, alignment, and register semantics must be verified against the specific MCU documentation.

A real project should generally use vendor-provided device headers or a verified hardware abstraction layer.

## **6.3 Why&#x20;**`volatile`**&#x20;matters**

Hardware registers may change independently of the program's normal control flow.

For example:

- An ADC conversion completes.
- A UART receives a byte.
- A timer reaches its compare value.
- A DMA transfer completes.
- A hardware error flag is raised.

The compiler must not optimize away or cache accesses when the program relies on observable hardware interactions.

`volatile` tells the compiler that accesses to the object are observable side effects under the C abstract machine's volatile rules.

Example:

```
volatile uint32_t *status_register =
    (volatile uint32_t *)GPIO_BASE_ADDRESS;

uint32_t status = *status_register;
```

## **6.4 What&#x20;**`volatile`**&#x20;does not guarantee**

This distinction is essential.

`volatile` does not guarantee:

- Atomicity.
- Mutual exclusion.
- Thread safety.
- Interrupt safety.
- Memory ordering between ordinary shared objects.
- Cache coherency with DMA.
- Correct hardware bus ordering.
- A particular instruction sequence across all processors.

For example:

```
volatile uint32_t counter;

counter++;
```

This is not necessarily an atomic operation. It may involve a load, increment, and store.

If an interrupt also modifies the counter, an update may be lost.

For synchronization, use suitable atomics, critical sections, interrupt masking, locks, or hardware-specific mechanisms.

## **6.5 Access width and alignment**

Some peripherals require:

- 8-bit accesses.
- 16-bit accesses.
- 32-bit accesses.

Other peripherals permit only particular aligned accesses.

A 32-bit register should not automatically be accessed through a byte pointer.

Always consult the hardware reference manual.

## **6.6 Hardware set and clear registers**

Many MCUs provide separate registers to set or clear output bits.

```
GPIO PORT
|
+-- OUTPUT_REGISTER
|
+-- SET_REGISTER
|
+-- CLEAR_REGISTER
|
+-- INPUT_REGISTER
|
+-- CONFIGURATION_REGISTER
```

This can avoid read-modify-write hazards.

For example:

```
GPIO_SET_REG = BIT_U32(5U);
GPIO_CLEAR_REG = BIT_U32(5U);
```

The exact register names and semantics vary by MCU.

# **7.&#x20;**`volatile`**,&#x20;**`const`**,&#x20;**`static`**, and&#x20;**`extern`

These qualifiers and storage-class specifiers have different purposes.

## **7.1&#x20;**`volatile`

Use for objects whose accesses must remain observable to the implementation, such as certain memory-mapped registers and variables shared with asynchronous execution contexts.

```
volatile uint32_t *timer_status;
```

## **7.2&#x20;**`const`

Use to prevent modification through a particular access path.

```
const uint32_t calibration_value = 1000U;
```

A `const` object is not automatically guaranteed to reside in Flash. Storage placement depends on the compiler, linker, target, and object characteristics.

## **7.3&#x20;**`static`

At file scope:

```
static uint32_t internal_state;
```

The symbol has internal linkage.

At block scope:

```
void update(void)
{
    static uint32_t calls;
    calls++;
}
```

The object retains its value between calls.

## **7.4&#x20;**`extern`

Used to declare an object or function defined elsewhere.

In `system_state.h`:

```
#ifndef SYSTEM_STATE_H
#define SYSTEM_STATE_H

#include <stdint.h>

extern uint32_t system_ticks;

#endif
```

In `system_state.c`:

```
#include "system_state.h"

uint32_t system_ticks = 0U;
```

This prevents multiple definitions of the same global object.

## **7.5 Combining qualifiers**

```
volatile const uint32_t *status;
```

This means the data is not to be modified through this pointer, while accesses are volatile.

This is useful for a read-only hardware status register.

A hardware register that must be written but is externally modified might instead use:

```
volatile uint32_t *control;
```

Use the qualifiers according to the hardware semantics, not by habit.

# **8. Structures, Unions, Enumerations, and Memory Layout**

## **8.1 Structures**

Structures group related values.

```
typedef struct
{
    uint16_t voltage_mv;
    uint16_t current_ma;
    uint32_t timestamp;
    uint8_t status;
} sensor_sample_t;
```

Usage:

```
sensor_sample_t sample;

sample.voltage_mv = 3300U;
sample.current_ma = 250U;
sample.timestamp = 1000U;
sample.status = 1U;
```

Structures are useful for:

- Sensor measurements.
- Device configuration.
- Protocol parsing.
- Driver interfaces.
- Application state.
- Diagnostic records.

## **8.2 Structure padding and alignment**

The compiler may insert padding between members or at the end of a structure.

For example:

```
struct example
{
    uint8_t a;
    uint32_t b;
    uint16_t c;
};
```

A possible memory layout is:

```
Offset   Contents
------   ----------------
0        a
1        padding
2        padding
3        padding
4        b (4 bytes)
8        c (2 bytes)
10       tail padding
11       tail padding
```

The actual layout is implementation-dependent.

Use:

```
sizeof(struct example)
```

to determine the size on the target toolchain.

Use:

```
offsetof(struct example, b)
```

from `<stddef.h>` to inspect member offsets.

### **Why padding matters**

It affects:

- RAM usage.
- DMA buffers.
- Binary protocol serialization.
- Persistent data structures.
- Hardware register mapping.
- ABI compatibility.

Never assume a structure has a particular binary representation unless the implementation and build environment explicitly guarantee it.

## **8.3 Unions**

A union allows multiple members to share the same storage.

```
typedef union
{
    uint32_t word;

    struct
    {
        uint8_t byte0;
        uint8_t byte1;
        uint8_t byte2;
        uint8_t byte3;
    } bytes;

} data_word_t;
```

All members overlap in memory.

```
             UNION STORAGE
        +----------------------+
        |                      |
        |       32 BITS        |
        |                      |
        +----------------------+
          |    |    |    |
          B0   B1   B2   B3
```

Unions are useful for representation-oriented tasks, but accessing a different member from the one most recently stored can involve implementation-specific behavior and C language rules.

Do not use unions as a substitute for explicit protocol serialization.

## **8.4 Enumerations**

Enumerations provide symbolic names for integer values.

```
typedef enum
{
    DEVICE_OFF = 0,
    DEVICE_STARTING,
    DEVICE_READY,
    DEVICE_ERROR
} device_state_t;
```

Usage:

```
device_state_t state = DEVICE_STARTING;
```

An enumeration's compatible integer type is implementation-dependent, subject to the language rules and compiler options.

For externally defined binary formats or hardware registers, use explicit-width integer types and validate values.

## **8.5 Bit-fields**

Bit-fields can describe compact fields.

```
struct status_bits
{
    unsigned int ready : 1;
    unsigned int error : 1;
    unsigned int busy  : 1;
    unsigned int mode  : 2;
};
```

However, bit-field allocation order, storage unit, and layout are implementation-dependent.

They are therefore not automatically suitable for:

- Portable hardware register mappings.
- Network packet layouts.
- Persistent binary files.
- Cross-compiler interfaces.

Explicit masks and shifts are usually safer for such applications.

# **9. Interrupt Handlers and Shared State**

Interrupts introduce asynchronous execution.

A normal function executes because the program calls it. An interrupt handler executes because hardware or the processor's interrupt controller signals an event.

## **9.1 Interrupt execution flow**

```
             MAIN PROGRAM
                  |
                  v
             Execute code
                  |
                  |
             INTERRUPT EVENT
                  |
                  v
          PROCESSOR SAVES STATE
                  |
                  v
            ISR EXECUTION
                  |
                  v
          ACKNOWLEDGE / CLEAR
             INTERRUPT SOURCE
                  |
                  v
          RESTORE PROCESSOR STATE
                  |
                  v
          RETURN TO MAIN PROGRAM
```

The processor's interrupt architecture determines the exact entry and return behavior.

## **9.2 ISR responsibilities**

Interrupt handlers should generally be short and deterministic.

Good ISR responsibilities include:

- Acknowledge the interrupt.
- Capture a hardware status value.
- Read a small amount of time-critical data.
- Update a bounded counter.
- Record an event.
- Trigger a deferred processing mechanism.

Avoid performing long-running operations in an ISR:

- Blocking delays.
- Complex parsing.
- Dynamic memory allocation.
- Blocking I/O.
- Long cryptographic operations.
- Logging through a slow UART.
- Waiting for another interrupt.

## **9.3 Shared variables between ISR and foreground code**

Example:

```
#include <stdint.h>
#include <stdbool.h>

static volatile bool button_event = false;

void GPIO_IRQHandler(void)
{
    /* Hardware-specific interrupt acknowledgement */
    button_event = true;
}

int main(void)
{
    for (;;)
    {
        if (button_event)
        {
            button_event = false;

            /* Handle button event */
        }
    }
}
```

`volatile` ensures the compiler does not treat the flag as an ordinary unchanging value.

However, this pattern has limitations.

If multiple events can occur before the foreground code consumes the flag, they collapse into one event.

A counter may be more appropriate:

```
static volatile uint32_t button_events;

void GPIO_IRQHandler(void)
{
    button_events++;
}
```

But incrementing and reading the counter safely depends on the processor's atomic access guarantees and concurrency model.

## **9.4 Atomicity**

An operation is atomic when it appears indivisible to other execution contexts.

Consider:

```
shared_counter++;
```

The compiler may generate:

```
LOAD shared_counter
ADD  1
STORE shared_counter
```

An interrupt between the load and store can cause a lost update.

The exact solution depends on the target.

Possible mechanisms:

1. Naturally atomic hardware access.
2. C11 atomic operations, when supported and suitable for the target.
3. Interrupt masking around a critical section.
4. RTOS critical-section APIs.
5. Hardware atomic set/clear operations.

## **9.5 Critical sections**

A critical section temporarily prevents a conflicting execution context from modifying shared state.

Conceptual example:

```
uint32_t read_shared_counter(void)
{
    uint32_t value;

    disable_interrupts();

    value = shared_counter;

    enable_interrupts();

    return value;
}
```

This is illustrative. Real implementations must preserve the previous interrupt state rather than blindly enabling interrupts afterward.

Nested critical sections and interrupt priorities also require careful treatment.

## **9.6 Atomic operations**

C11 provides `<stdatomic.h>`.

```
#include <stdatomic.h>
#include <stdint.h>

static atomic_uint_least32_t event_count;

void event_handler(void)
{
    atomic_fetch_add(&event_count, 1U);
}
```

But support is target- and toolchain-dependent.

An atomic operation may not be lock-free. It may invoke runtime support or use critical sections internally.

For ISR usage, confirm:

- Whether the operation is lock-free.
- Whether the implementation supports it in interrupt context.
- Whether the relevant atomic type is correctly aligned.
- Whether the selected memory ordering is appropriate.

## **9.7 Event queues and ring buffers**

For more complex event handling, a bounded queue is often preferable to a collection of shared flags.

```
         HARDWARE ISR
              |
              v
         EVENT PRODUCER
              |
              v
        +-------------+
        | RING BUFFER |
        |             |
        | E1 E2 E3 E4 |
        +-------------+
              |
              v
        MAIN / RTOS TASK
              |
              v
        EVENT PROCESSING
```

A single-producer/single-consumer ring buffer can be efficient, but the index update and memory ordering must be designed for the target's concurrency model.

# **10. Startup Code, Linker Interaction, and Runtime Behavior**

Chapter 06 examined the memory and boot architecture. This section focuses on how C code participates in that process.

## **10.1 What happens before&#x20;**`main()`**?**

A typical microcontroller startup sequence:

```
          POWER ON / RESET
                 |
                 v
          RESET VECTOR
                 |
                 v
           RESET HANDLER
                 |
                 v
         INITIALIZE STACK
                 |
                 v
        COPY .data TO SRAM
                 |
                 v
        ZERO INITIALIZED .bss
                 |
                 v
       INITIALIZE C RUNTIME
                 |
                 v
       RUN STATIC INITIALIZERS
                 |
                 v
              main()
```

The exact sequence varies with the processor, compiler runtime, and startup implementation.

## **10.2&#x20;**`.text`**,&#x20;**`.data`**, and&#x20;**`.bss`

| Section   | Purpose                                  | Typical location |
| --------- | ---------------------------------------- | ---------------- |
| `.text`   | Executable code                          | Flash            |
| `.rodata` | Read-only constants                      | Flash            |
| `.data`   | Initialized writable globals             | SRAM at runtime  |
| `.bss`    | Zero-initialized globals                 | SRAM             |
| `.noinit` | Deliberately uninitialized retained data | SRAM             |
| Stack     | Function calls and local storage         | SRAM             |
| Heap      | Dynamic allocation, if enabled           | SRAM             |

Example:

```
uint32_t global_initialized = 100U;
uint32_t global_zero;
const uint32_t lookup_value = 500U;
```

The compiler and linker determine the precise sections and placement.

## **10.3 The linker script**

A linker script describes memory regions and section placement.

Illustrative GNU linker script fragment:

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

This is an educational example, not a complete production linker script.

A real linker script must also consider:

- Stack and heap reservations.
- Interrupt vector placement.
- Initialization tables.
- Exception tables.
- Constructor arrays.
- DMA regions.
- Retained memory.
- Bootloader/application boundaries.
- Memory protection requirements.
- Device-specific memory banks.

## **10.4 Initialization of&#x20;**`.data`

Initialized writable variables typically have their initial values stored in nonvolatile memory.

At startup, their initial contents are copied to RAM.

```
FLASH:
+------------------------+
| Initial .data contents |
+------------------------+
            |
            | startup copy
            v
SRAM:
+------------------------+
| Runtime .data section  |
+------------------------+
```

## **10.5 Initialization of&#x20;**`.bss`

The startup code normally clears the `.bss` region.

```
BEFORE INITIALIZATION:

+----+----+----+----+----+
| ?? | ?? | ?? | ?? | ?? |
+----+----+----+----+----+

AFTER INITIALIZATION:

+----+----+----+----+----+
| 00 | 00 | 00 | 00 | 00 |
+----+----+----+----+----+
```

This is why zero-initialized static-storage objects are available with defined initial values before `main()` begins, assuming the runtime initialization has completed correctly.

## **10.6 Freestanding versus hosted C**

The C standard distinguishes hosted and freestanding implementations.

A hosted implementation normally provides a full application environment, including the conventional `main()` execution model and standard library facilities.

A freestanding implementation may provide a smaller environment intended for embedded systems and operating-system development.

The implementation defines which standard library facilities are available.

A freestanding firmware project may have:

- No operating system.
- No filesystem.
- No console.
- No standard input/output.
- No process environment.
- A custom startup routine.

## **10.7 Runtime library and system calls**

Some embedded toolchains provide reduced C libraries.

Common choices include:

- Full standard library implementations.
- Reduced-footprint libraries.
- Vendor-specific runtime libraries.
- Custom system-call implementations.

A firmware build may need to provide functions or hooks for:

- `_write`
- `_read`
- `_sbrk`
- `_exit`
- Low-level initialization.

These names are toolchain-specific rather than universal C language interfaces.

# **11. Compiler Optimization and Undefined Behavior**

Embedded firmware depends heavily on compiler optimization.

A correct C program must respect the C language rules so the compiler can safely optimize it.

## **11.1 Optimization levels**

Typical GCC optimization levels include:

| Option | General intent                                               |
| ------ | ------------------------------------------------------------ |
| `-O0`  | Minimal optimization; easier debugging                       |
| `-O1`  | Basic optimization                                           |
| `-O2`  | More extensive optimization                                  |
| `-O3`  | Aggressive optimization, including more code transformations |
| `-Os`  | Optimize for code size                                       |
| `-Og`  | Optimization suitable for debugging                          |

The exact behavior depends on the compiler and version.

An optimized build can behave differently from a debug build when the source contains undefined behavior or depends on undocumented compiler assumptions.

## **11.2 Undefined behavior**

Undefined behavior means the C standard imposes no requirements on the program's behavior.

Examples include:

- Signed integer overflow.
- Dereferencing a null pointer.
- Accessing an array outside its bounds.
- Using an object after its lifetime ends.
- Invalid shifts.
- Certain violations of alignment and aliasing rules.
- Modifying a string literal.

Example:

```
int32_t value = INT32_MAX;

value++;
```

The compiler is not required to produce a wrapped result.

## **11.3 Implementation-defined behavior**

Implementation-defined behavior means the implementation chooses a behavior and documents it.

Examples can include:

- The size of certain integer types.
- Plain `char` signedness.
- Some aspects of right-shifting negative signed values.
- Certain representation details.

## **11.4 Unspecified behavior**

Unspecified behavior allows multiple valid possibilities without requiring the implementation to document which one it chooses.

A developer should not rely on an unspecified outcome.

## **11.5 Strict aliasing**

The compiler may assume that pointers to incompatible types do not refer to the same object, subject to the language's aliasing exceptions.

Incorrect type-punning can therefore cause unexpected optimization results.

For example, this is not a generally portable way to reinterpret a floating-point value:

```
float f = 1.0f;
uint32_t bits = *(uint32_t *)&f;
```

A safer representation-copying approach is:

```
#include <stdint.h>
#include <string.h>

float f = 1.0f;
uint32_t bits;

_Static_assert(sizeof(float) == sizeof(uint32_t),
               "Unexpected float representation size");

memcpy(&bits, &f, sizeof(bits));
```

This avoids the incompatible-pointer dereference, although the floating-point representation itself remains implementation-dependent.

## **11.6 Alignment**

Some processors require data to be accessed at specific address boundaries.

For example, a 32-bit value may need a four-byte-aligned address.

Misaligned accesses may:

- Be handled transparently.
- Require multiple instructions.
- Be slower.
- Raise a processor exception.
- Be prohibited for particular peripherals or memory regions.

Do not cast arbitrary byte-buffer positions to wider pointers unless alignment and object representation are properly established.

## **11.7 Compiler barriers and hardware barriers**

A compiler barrier constrains compiler reordering.

A hardware memory barrier constrains memory operations at the processor or interconnect level.

These are different mechanisms.

Embedded systems may require architecture-specific barriers around:

- Peripheral control operations.
- DMA ownership transitions.
- Cache maintenance.
- Interrupt-controller operations.
- Memory protection changes.

For ARM architectures, examples of barrier instructions include DMB, DSB, and ISB. Their exact semantics and correct usage depend on the architecture version and situation.

`volatile` is not a replacement for these barriers.

# **12. Inline Assembly and Architecture-Specific Instructions**

C provides access to low-level processor functionality, but some operations require architecture-specific assembly.

Examples include:

- Reading processor status registers.
- Enabling or disabling interrupts.
- Accessing special control registers.
- Executing barriers.
- Reading cycle counters.
- Context switching.
- Accessing coprocessor instructions.

## **12.1 Inline assembly concept**

A GCC-style example for ARM might look like:

```
static inline void data_memory_barrier(void)
{
    __asm__ volatile ("dmb" ::: "memory");
}
```

This example is architecture-specific and must be compiled only for a compatible target.

The `"memory"` clobber informs the compiler that the assembly may access memory, constraining certain compiler reorderings.

It does not itself explain or replace the architectural memory-barrier semantics.

## **12.2 When to use assembly**

Use assembly only when:

1. The required operation cannot be expressed adequately in standard C.
2. A vendor intrinsic is unavailable or unsuitable.
3. The performance or architectural requirement is justified.
4. The code is reviewed for each supported target.
5. The instruction's semantics are documented.

Prefer compiler intrinsics or vendor CMSIS functions when available and appropriate.

## **12.3 Portability boundary**

```
        APPLICATION LOGIC
                 |
                 v
          PORTABLE C CODE
                 |
                 v
        HARDWARE ABSTRACTION
                 |
                 v
        ARCHITECTURE-SPECIFIC
             IMPLEMENTATION
                 |
                 v
          PROCESSOR INSTRUCTIONS
```

This separation makes it easier to maintain firmware across different microcontroller families.

# **13. Bare-Metal Firmware Architecture**

A simple bare-metal application often uses a superloop.

## **13.1 Superloop architecture**

```
int main(void)
{
    system_init();

    while (1)
    {
        read_sensors();
        process_inputs();
        update_outputs();
        communicate();
    }
}
```

This is easy to understand, but its execution time depends on every operation in the loop.

A blocking communication function can delay sensor processing or control updates.

## **13.2 Non-blocking superloop**

A more robust design separates operations into periodic or event-driven functions.

```
int main(void)
{
    system_init();

    for (;;)
    {
        if (timer_event_pending())
        {
            timer_event_clear();
            update_control();
        }

        if (uart_data_available())
        {
            process_uart();
        }

        if (sensor_data_ready())
        {
            process_sensor();
        }

        if (communication_pending())
        {
            service_communication();
        }
    }
}
```

This architecture is still cooperative: a long-running function can delay other work.

Each function should therefore have bounded execution time.

## **13.3 State machines**

A finite-state machine provides explicit control over application behavior.

Example device lifecycle:

```
             +----------+
             |   INIT   |
             +----------+
                   |
                   v
             +----------+
             |  READY   |
             +----------+
              |        |
        command        error
              |        |
              v        v
         +---------+  +---------+
         | RUNNING |  |  FAULT  |
         +---------+  +---------+
              |             |
         complete           |
              |             |
              v             |
           READY <----------+
```

C implementation:

```
typedef enum
{
    STATE_INIT,
    STATE_READY,
    STATE_RUNNING,
    STATE_FAULT
} system_state_t;

static system_state_t state = STATE_INIT;

void system_task(void)
{
    switch (state)
    {
        case STATE_INIT:
            if (initialization_complete())
            {
                state = STATE_READY;
            }
            break;

        case STATE_READY:
            if (start_command_received())
            {
                state = STATE_RUNNING;
            }
            break;

        case STATE_RUNNING:
            if (operation_failed())
            {
                state = STATE_FAULT;
            }
            else if (operation_complete())
            {
                state = STATE_READY;
            }
            break;

        case STATE_FAULT:
            perform_fault_handling();
            break;

        default:
            state = STATE_FAULT;
            break;
    }
}
```

This approach is useful for devices with well-defined operating modes.

## **13.4 Layered firmware architecture**

A maintainable firmware project commonly separates responsibilities.

```
+---------------------------------------+
|          APPLICATION LAYER            |
|   State machines / Business logic     |
+---------------------------------------+
|          SERVICE LAYER                 |
|  Logging / Diagnostics / Storage      |
+---------------------------------------+
|          DRIVER LAYER                  |
|   GPIO / UART / SPI / I2C / ADC        |
+---------------------------------------+
|          HAL / BSP                     |
|  Board support / MCU abstractions      |
+---------------------------------------+
|          HARDWARE                      |
|  MCU / Sensors / Actuators / Buses     |
+---------------------------------------+
```

The application should avoid depending directly on raw register addresses.

A driver should encapsulate hardware-specific details.

A hardware abstraction layer should expose stable interfaces to upper layers.

# **14. Embedded Build Systems and Cross-Compilation**

Embedded development often requires a compiler running on one architecture that generates machine code for another.

## **14.1 Host versus target**

```
             DEVELOPMENT HOST
             x86-64 COMPUTER
                    |
                    v
              CROSS-COMPILER
                    |
                    v
             ARM / RISC-V ELF
                    |
                    v
             FLASH PROGRAMMER
                    |
                    v
              TARGET MCU
```

The host and target can differ in:

- Processor instruction set.
- ABI.
- Endianness.
- Integer and pointer sizes.
- Memory layout.
- Available runtime libraries.

## **14.2 Toolchain components**

Common embedded toolchain components include:

| Component        | Purpose                              |
| ---------------- | ------------------------------------ |
| Compiler         | Translates source code               |
| Assembler        | Produces machine-code object files   |
| Linker           | Combines objects and places sections |
| Archiver         | Builds static libraries              |
| Debugger         | Controls and inspects execution      |
| Programmer       | Writes firmware to target memory     |
| Disassembler     | Displays machine instructions        |
| Object inspector | Inspects symbols and sections        |

Examples of tool ecosystems include GCC cross-compilers, LLVM/Clang, vendor toolchains, OpenOCD, GDB, and MCU-specific programming utilities.

## **14.3 Typical GCC commands**

An illustrative ARM embedded build:

```
arm-none-eabi-gcc \
    -mcpu=cortex-m4 \
    -mthumb \
    -std=c11 \
    -Wall \
    -Wextra \
    -Werror \
    -O2 \
    -ffunction-sections \
    -fdata-sections \
    -c main.c \
    -o main.o
```

Linking:

```
arm-none-eabi-gcc \
    -T linker.ld \
    -Wl,--gc-sections \
    main.o \
    startup.o \
    drivers.o \
    -o firmware.elf
```

Generate a binary:

```
arm-none-eabi-objcopy \
    -O binary firmware.elf firmware.bin
```

Inspect the binary and symbol information:

```
arm-none-eabi-size firmware.elf

arm-none-eabi-objdump -h firmware.elf

arm-none-eabi-objdump -d firmware.elf

arm-none-eabi-nm firmware.elf
```

The architecture flags, linker options, and startup objects must match the selected MCU.

## **14.4 Build systems**

Common options include:

- Make.
- CMake.
- Ninja.
- Vendor IDE build systems.
- Meson in supported environments.

A portable project should separate target configuration from application source.

Example:

```
embedded-project/
|
+-- CMakeLists.txt
|
+-- cmake/
|   +-- arm-none-eabi.cmake
|
+-- include/
|
+-- src/
|
+-- drivers/
|
+-- startup/
|
+-- linker/
|
+-- tests/
|
+-- tools/
|
+-- docs/
```

# **15. Debugging, Static Analysis, and Defensive Programming**

Embedded bugs can originate from hardware, software, compiler behavior, timing, or incorrect assumptions about the system.

Debugging therefore requires multiple techniques.

## **15.1 Debugging with a hardware debugger**

A hardware debugger can provide:

- Breakpoints.
- Watchpoints.
- Single stepping.
- Register inspection.
- Memory inspection.
- Call stack inspection.
- Peripheral register inspection.
- Core fault analysis.

Common debug interfaces include SWD and JTAG.

## **15.2 Fault analysis**

For ARM Cortex-M systems, common fault classes include:

- HardFault.
- MemManage.
- BusFault.
- UsageFault.

Potential causes include:

- Invalid memory access.
- Alignment violations.
- Invalid instruction execution.
- Stack corruption.
- Bus access errors.
- Improper exception return.

A useful fault handler should capture diagnostic information without causing another fault.

## **15.3 Defensive programming**

Essential practices:

1. Validate all external inputs.
2. Check array bounds.
3. Check buffer lengths.
4. Validate pointers.
5. Check arithmetic overflow.
6. Avoid unbounded loops.
7. Avoid hidden blocking behavior.
8. Define error states explicitly.
9. Keep resource ownership clear.
10. Make hardware access semantics explicit.

Example:

```
#include <stdint.h>
#include <stdbool.h>
#include <stddef.h>

bool copy_buffer(
    uint8_t *destination,
    size_t destination_size,
    const uint8_t *source,
    size_t source_size)
{
    if ((destination == NULL) || (source == NULL))
    {
        return false;
    }

    if (source_size > destination_size)
    {
        return false;
    }

    for (size_t i = 0U; i < source_size; i++)
    {
        destination[i] = source[i];
    }

    return true;
}
```

For overlapping source and destination regions, use an overlap-safe operation such as `memmove` rather than assuming that this loop is equivalent.

## **15.4 Static analysis**

Static analysis detects potential defects without requiring the program to execute.

Useful categories include:

- Uninitialized variables.
- Null pointer dereferences.
- Out-of-bounds access.
- Integer overflow.
- Dead code.
- Resource leaks.
- Unsafe conversions.
- Unreachable branches.
- Incorrect control flow.
- Concurrency defects.

Tools commonly used in C projects include:

- GCC and Clang warnings.
- Clang Static Analyzer.
- Cppcheck.
- Coverity.
- CodeQL.
- Commercial embedded static analyzers.
- Compiler-based sanitizers where the target or host environment supports them.

## **15.5 MISRA C and CERT C**

MISRA C provides coding guidelines for safety- and reliability-oriented C development, particularly in embedded and automotive contexts.

CERT C provides secure coding guidance for C programs.

They are complementary resources, not substitutes for:

- Architecture review.
- Requirements verification.
- Testing.
- Hazard analysis.
- Security assessment.
- Formal verification where necessary.

A coding standard's adoption does not automatically establish regulatory or functional-safety compliance.

# **16. Production-Quality Embedded C Design**

The difference between a demonstration and production firmware is not simply the amount of code. It is the discipline used to manage complexity, failure, and change.

## **16.1 Core engineering principles**

### **Explicit hardware assumptions**

Document:

- CPU architecture.
- Endianness.
- Clock configuration.
- Memory map.
- Register access widths.
- Interrupt priorities.
- DMA requirements.
- Compiler and ABI.
- Toolchain versions.

### **Controlled global state**

Avoid making every module depend on shared global variables.

Prefer explicit interfaces and well-defined ownership.

### **Bounded execution**

Critical routines should have known execution-time bounds.

### **Clear error handling**

Define what happens when:

- A peripheral fails to initialize.
- Communication times out.
- A sensor returns invalid data.
- A buffer is full.
- An interrupt occurs unexpectedly.
- A memory allocation fails.
- A watchdog reset occurs.

### **Resource ownership**

Define who owns:

- DMA buffers.
- Peripheral instances.
- Communication channels.
- Shared memory.
- Persistent storage.
- Interrupt resources.

### **Defensive interfaces**

Prefer functions that return status values rather than silently ignoring errors.

## **16.2 A driver interface example**

Header:

```
#ifndef UART_DRIVER_H
#define UART_DRIVER_H

#include <stdint.h>
#include <stddef.h>
#include <stdbool.h>

typedef enum
{
    UART_STATUS_OK,
    UART_STATUS_INVALID_ARGUMENT,
    UART_STATUS_TIMEOUT,
    UART_STATUS_HARDWARE_ERROR
} uart_status_t;

uart_status_t uart_init(uint32_t baud_rate);

uart_status_t uart_write(
    const uint8_t *data,
    size_t length);

uart_status_t uart_read(
    uint8_t *data,
    size_t capacity,
    size_t *bytes_read);

#endif
```

This interface communicates:

- Initialization parameters.
- Input buffer requirements.
- Output capacity.
- Number of bytes received.
- Explicit error conditions.

It does not expose the hardware register layout to the application.

## **16.3 Example project: GPIO and UART-based device controller**

A small firmware project can demonstrate several of the concepts in this chapter.

**System requirements**

- Read a physical input.
- Control an LED.
- Receive commands over UART.
- Maintain a device state.
- Report errors.
- Avoid blocking delays.

Architecture:

```
               UART COMMAND
                    |
                    v
             +-------------+
             | UART DRIVER |
             +-------------+
                    |
                    v
             +-------------+
             | COMMAND     |
             | PROCESSOR   |
             +-------------+
                    |
                    v
             +-------------+
             | STATE       |
             | MACHINE     |
             +-------------+
                    |
          +---------+---------+
          |                   |
          v                   v
    +-----------+       +-----------+
    | GPIO      |       | DIAGNOSTIC|
    | DRIVER    |       | SERVICE   |
    +-----------+       +-----------+
          |                   |
          v                   v
        LED                 UART
```

Suggested commands:

```
LED ON
LED OFF
STATUS
RESET
```

Suggested development sequence:

1. Configure the clock and startup.
2. Initialize GPIO.
3. Initialize UART.
4. Implement bounded command reception.
5. Parse commands with explicit length limits.
6. Implement the state machine.
7. Add error handling.
8. Add diagnostic counters.
9. Test malformed commands.
10. Test repeated commands and communication timeouts.
11. Inspect memory consumption.
12. Test under compiler optimization.

# **17. Practical Exercises and Laboratory Work**

The following exercises develop progressively stronger low-level programming skills.

## **Lab 1 — Integer representation**

Write a program that:

- Displays the sizes of integer types.
- Demonstrates signed and unsigned ranges.
- Demonstrates integer promotions.
- Detects arithmetic overflow.
- Tests narrowing conversions.

**Expected result:** A clear understanding of the difference between C type names, actual implementation widths, and arithmetic behavior.

## **Lab 2 — Bit manipulation library**

Implement:

```
bool bit_set_u32(uint32_t *value, uint8_t bit);
bool bit_clear_u32(uint32_t *value, uint8_t bit);
bool bit_toggle_u32(uint32_t *value, uint8_t bit);
bool bit_test_u32(uint32_t value, uint8_t bit, bool *result);
```

Test:

- Bit indices 0 and 31.
- Invalid indices.
- Null pointers.
- Multiple operations on the same value.

## **Lab 3 — Register abstraction**

Create a simulated register interface in ordinary C.

Implement:

- Register read.
- Register write.
- Set bit.
- Clear bit.
- Extract field.
- Update field.

Then compare the simulation with the target MCU's actual peripheral register behavior.

## **Lab 4 — Interrupt event processing**

Create a timer-interrupt-driven event counter.

Implement:

- Timer initialization.
- ISR event capture.
- Foreground event processing.
- Safe shared-state access.
- Overflow handling.

## **Lab 5 — Ring buffer**

Implement a fixed-capacity ring buffer.

Required operations:

```
bool ring_buffer_push(uint8_t value);
bool ring_buffer_pop(uint8_t *value);
bool ring_buffer_is_empty(void);
bool ring_buffer_is_full(void);
```

Then evaluate:

- Wraparound.
- Full and empty distinction.
- Index overflow.
- Single-producer/single-consumer assumptions.
- Interrupt safety.

## **Lab 6 — Memory layout inspection**

Create a program containing:

- Global initialized variables.
- Global zero-initialized variables.
- Static local variables.
- Constant tables.
- Large arrays.
- Function-local variables.

Inspect:

```
arm-none-eabi-size firmware.elf
arm-none-eabi-objdump -h firmware.elf
arm-none-eabi-nm firmware.elf
```

Identify the sections and explain their memory usage.

## **Lab 7 — Optimized firmware debugging**

Compile the same project with:

```
-O0
-O2
-Os
```

Compare:

- Binary size.
- Execution time.
- Stack usage.
- Generated assembly.
- Debugging behavior.

Investigate any unexpected behavior, particularly code involving undefined behavior or concurrency.

# **18. Embedded C Engineering Checklist**

Use this as a baseline review checklist for firmware projects.

| Area          | Essential verification                               |
| ------------- | ---------------------------------------------------- |
| Types         | Fixed-width types used where representation matters  |
| Arithmetic    | Overflow and narrowing conversions checked           |
| Bitwise       | Shift widths and signedness validated                |
| Pointers      | Validity, lifetime, alignment, and bounds checked    |
| Registers     | Hardware access width and semantics verified         |
| Volatile      | Used appropriately, not mistaken for synchronization |
| Concurrency   | ISR/shared-state access designed safely              |
| Structures    | Padding and ABI assumptions documented               |
| Startup       | `.data`, `.bss`, stack, and vector setup verified    |
| Linker        | Memory regions and section placement reviewed        |
| Compiler      | Warnings and optimization behavior reviewed          |
| Assembly      | Architecture-specific code isolated                  |
| Drivers       | Hardware details encapsulated                        |
| Errors        | Failure states and return codes defined              |
| Testing       | Unit, integration, and hardware tests performed      |
| Security      | Input validation and memory safety assessed          |
| Documentation | Hardware and toolchain assumptions recorded          |

# **19. Important Terminology**

| Term               | Definition                                                         |
| ------------------ | ------------------------------------------------------------------ |
| ABI                | Application Binary Interface                                       |
| ISR                | Interrupt Service Routine                                          |
| MMIO               | Memory-Mapped Input/Output                                         |
| HAL                | Hardware Abstraction Layer                                         |
| BSP                | Board Support Package                                              |
| ELF                | Executable and Linkable Format                                     |
| Linker script      | Configuration for memory and section placement                     |
| `.text`            | Code section                                                       |
| `.data`            | Initialized writable data section                                  |
| `.bss`             | Zero-initialized data section                                      |
| Alignment          | Requirement that data addresses satisfy certain boundaries         |
| Endianness         | Byte ordering within multi-byte representations                    |
| Atomicity          | Indivisible operation from the perspective of concurrent execution |
| Strict aliasing    | C rules governing access to objects through different types        |
| Undefined behavior | Behavior for which the C standard imposes no requirements          |
| Cross-compilation  | Building software on one platform for another target               |
| Superloop          | Repeated cooperative foreground execution loop                     |
| Critical section   | Code region protected from conflicting concurrent execution        |
| Ring buffer        | Fixed-capacity circular data structure                             |
| W1C                | Write-one-to-clear register behavior                               |
| Freestanding       | C implementation without the conventional hosted environment       |

# **20. Chapter 07 — Knowledge Check**

Before moving to the next chapter, you should be able to explain the following without relying on memorized definitions.

1. Why is Embedded C not a different language from standard C?
2. Why are fixed-width integer types useful?
3. What is the difference between unsigned wraparound and signed overflow?
4. How do integer promotions affect bitwise operations?
5. Why does pointer arithmetic depend on the pointer's type?
6. Why can a structure contain padding?
7. Why are C bit-fields not universally suitable for hardware register layouts?
8. How does memory-mapped I/O work?
9. What does `volatile` guarantee, and what does it not guarantee?
10. Why can a read-modify-write register operation lose information?
11. Why must ISR execution be bounded?
12. How can foreground code safely share state with an interrupt handler?
13. What happens before `main()`?
14. What is the difference between `.data` and `.bss`?
15. What is the role of a linker script?
16. Why can optimization expose latent undefined behavior?
17. What is strict aliasing?
18. When is architecture-specific assembly justified?
19. Why should application logic avoid direct register access?
20. What makes an embedded driver suitable for production?

# **Chapter 07 — Completion Criteria**

Chapter complete

You should now have a working conceptual foundation in:

- C's compilation and execution model.
- Integer representation and conversion.
- Bitwise operations and hardware register manipulation.
- Pointer semantics and memory safety.
- Memory-mapped peripheral access.
- `volatile`, `const`, `static`, and `extern`.
- Structures, unions, enumerations, and alignment.
- Interrupt handling and shared-state management.
- Startup code and linker interaction.
- Compiler optimization and undefined behavior.
- Inline assembly and processor-specific operations.
- Bare-metal architecture and superloop design.
- Cross-compilation and embedded toolchains.
- Debugging, static analysis, and defensive firmware engineering.

## **Volume II — Embedded Systems Engineering progress**

**Overall progress**

# **7 / 24**

7 completed

17 remaining

Completed chapters

1. Foundations and Intellectual Principles
2. Electrical and Electronic Engineering Foundations
3. Signals, Sensors, Actuators, and Data Acquisition
4. Digital Logic, Computer Architecture, and Processor Design
5. Microcontrollers, SoCs, Buses, and Peripheral Architectures
6. Memory Systems, Boot Processes, and Hardware Initialization
7. Embedded C and Low-Level Systems Programming

   Next

   **Chapter 08 — Embedded Rust, Memory Safety, and Hardware Abstraction**

## **Next chapter preview**

Chapter 08 will examine:

1. Rust's origins, philosophy, and systems-programming model.
2. Ownership, borrowing, and lifetimes.
3. Stack, heap, and static memory in Rust.
4. `no_std` and `no_main` firmware.
5. Unsafe Rust and its soundness requirements.
6. MMIO and volatile access in Rust.
7. Embedded HAL architecture and peripheral traits.
8. Interrupt handling and critical sections.
9. DMA, buffers, and concurrency.
10. PAC, HAL, BSP, and board-level architecture.
11. Rust embedded toolchains and debugging.
12. C interoperability and mixed-language firmware.
13. Production firmware architecture and verification.

The central question will be: **How can Rust provide stronger memory-safety guarantees while retaining the hardware-level control required by embedded systems?**