# **Volume II — Embedded Systems Engineering**

## **Chapter 08 — Embedded Rust, Memory Safety, and Hardware Abstraction**

STAGE II — HARDWARE AND LOW-LEVEL PROGRAMMING

**Chapter objective:** Understand how Rust can be used to develop reliable, resource-efficient embedded firmware while retaining low-level hardware control. The chapter progresses from Rust's language foundations to ownership, borrowing, `no_std`, peripheral access, interrupt handling, DMA, embedded HALs, hardware abstraction, and production firmware architecture.

Rust introduces a different approach to systems programming: rather than relying primarily on coding conventions and runtime checks to manage memory safety, it uses ownership, borrowing, lifetimes, and compile-time analysis to prevent many classes of memory errors.

This is particularly valuable in embedded systems, where a memory defect can cause a processor fault, corrupt a peripheral transaction, damage persistent state, or compromise a security boundary.

However, Rust does not eliminate every embedded risk. Hardware behavior, concurrency, interrupt timing, DMA, unsafe code, compiler assumptions, and device-specific requirements still demand careful engineering.

# **1. Foundations of Rust for Embedded Systems**

## **1.1 Origins and design philosophy**

Rust emerged as a systems programming language intended to combine:

- Low-level control.
- High performance.
- Memory safety.
- Thread safety.
- Strong type checking.
- Modern tooling.
- Practical concurrency.
- Abstraction without unnecessary runtime overhead.

Rust is especially relevant to embedded development because it attempts to provide memory safety without requiring a garbage collector.

Traditional systems languages commonly place substantial responsibility on developers to manage memory lifetimes, pointer validity, and concurrency manually.

Rust moves much of that responsibility into the compiler.

Its central design principle is:

**Memory safety and data-race prevention should be enforced as much as possible before the firmware executes.**

## **1.2 Rust versus C in embedded engineering**

| Dimension         | C                                  | Rust                                             |
| ----------------- | ---------------------------------- | ------------------------------------------------ |
| Memory management | Manual                             | Ownership and borrowing                          |
| Garbage collector | No                                 | No                                               |
| Pointer model     | Raw pointers                       | References and raw pointers                      |
| Memory safety     | Primarily developer responsibility | Enforced by compiler where possible              |
| Data races        | Must be managed manually           | Safe concurrency rules prevent data races        |
| Hardware access   | Direct pointers and registers      | PACs, HALs, volatile access, unsafe abstractions |
| Abstraction       | Functions, structures, macros      | Traits, generics, modules, ownership             |
| Error handling    | Return codes, status values        | `Result`, `Option`, explicit error types         |
| Build system      | Make, CMake, vendor tools          | Cargo, build scripts, target configuration       |
| Runtime           | Often minimal                      | Can be minimal with `no_std`                     |
| Interoperability  | Widely supported                   | C ABI interoperability available                 |
| Legacy ecosystem  | Extensive                          | Growing embedded ecosystem                       |

Rust is not automatically faster than C. Both can generate highly efficient machine code.

Performance depends on implementation, optimization, target architecture, compiler, and hardware.

## **1.3 The Rust compilation model**

```
               RUST SOURCE CODE
                      |
                      v
                 RUSTC COMPILER
                      |
                      v
             INTERMEDIATE REPRESENTATION
                      |
                      v
              OPTIMIZATION PIPELINE
                      |
                      v
               TARGET MACHINE CODE
                      |
                      v
                 OBJECT FILES
                      |
                      v
                 LINKER / LLD
                      |
                      v
                  ELF IMAGE
                      |
                      v
                FLASH PROGRAMMER
                      |
                      v
                  TARGET MCU
```

Cargo manages:

- Dependency resolution.
- Compilation.
- Build profiles.
- Feature selection.
- Tests.
- Documentation.
- Build scripts.
- Workspace organization.

Rust's compiler and Cargo make reproducible builds easier, but reproducibility still requires controlled toolchain versions, dependencies, target configuration, and build inputs.

## **1.4 Rust compilation stages and ownership checking**

Rust source passes through several important compiler stages.

```
SOURCE
  |
  v
PARSING
  |
  v
NAME AND TYPE RESOLUTION
  |
  v
BORROW CHECKING
  |
  v
MIR REPRESENTATION
  |
  v
OPTIMIZATION
  |
  v
CODE GENERATION
  |
  v
LINKING
```

MIR, or Mid-level Intermediate Representation, is an internal representation used by the compiler for analysis and transformation.

Borrow checking analyzes ownership and reference rules before machine code generation.

The exact internal compiler implementation can evolve, but the conceptual distinction is important: many safety properties are established at compile time rather than by runtime garbage collection.

# **2. Rust Language Fundamentals**

## **2.1 Variables and immutability**

Rust variables are immutable by default.

```
fn main() {
    let temperature = 25;
    println!("{temperature}");
}
```

Attempting to change `temperature` produces a compilation error.

Mutable variables require explicit declaration:

```
fn main() {
    let mut temperature = 25;

    temperature = 30;

    println!("{temperature}");
}
```

This default encourages explicit state modification.

In firmware, it helps make state transitions and hardware interactions easier to review.

## **2.2 Constants and static variables**

Rust distinguishes between `const` and `static`.

```
const SYSTEM_CLOCK_HZ: u32 = 48_000_000;

static DEVICE_ID: u32 = 1001;
```

A constant is an inlined compile-time value where applicable.

A static item represents a program-wide allocation with a fixed memory location.

Mutable statics require unsafe access because unrestricted shared mutable global state can violate Rust's safety guarantees.

```
static mut COUNTER: u32 = 0;
```

This declaration is possible, but it does not make concurrent access safe.

Modern embedded Rust generally prefers controlled abstractions over direct use of `static mut`.

## **2.3 Primitive data types**

Rust provides explicit integer widths.

| Type    | Width         | Description                    |
| ------- | ------------- | ------------------------------ |
| `i8`    | 8 bits        | Signed integer                 |
| `u8`    | 8 bits        | Unsigned integer               |
| `i16`   | 16 bits       | Signed integer                 |
| `u16`   | 16 bits       | Unsigned integer               |
| `i32`   | 32 bits       | Signed integer                 |
| `u32`   | 32 bits       | Unsigned integer               |
| `i64`   | 64 bits       | Signed integer                 |
| `u64`   | 64 bits       | Unsigned integer               |
| `i128`  | 128 bits      | Signed integer                 |
| `u128`  | 128 bits      | Unsigned integer               |
| `isize` | Pointer width | Signed pointer-sized integer   |
| `usize` | Pointer width | Unsigned pointer-sized integer |

Other primitive types:

```
let enabled: bool = true;
let symbol: char = 'R';

let voltage: f32 = 3.3;
let precise_measurement: f64 = 3.1415926535;
```

In embedded development, fixed-width integers are useful for:

- Register fields.
- Protocol packets.
- Sensor values.
- Memory layouts.
- Hardware addresses.
- Cryptographic data structures.

## **2.4 Integer overflow**

Rust provides several explicit overflow behaviors.

For unsigned integers, wrapping arithmetic can be requested:

```
let value: u8 = 255;
let result = value.wrapping_add(1);

assert_eq!(result, 0);
```

Checked arithmetic:

```
let value: u8 = 255;
let result = value.checked_add(1);

assert_eq!(result, None);
```

Saturating arithmetic:

```
let value: u8 = 255;
let result = value.saturating_add(1);

assert_eq!(result, 255);
```

Overflowing arithmetic:

```
let value: u8 = 255;
let (result, overflowed) = value.overflowing_add(1);

assert_eq!(result, 0);
assert!(overflowed);
```

Ordinary integer overflow behavior depends on build configuration and operation semantics. Debug builds commonly detect many overflow conditions, whereas optimized builds may use wrapping behavior for ordinary integer operations.

Production firmware should select arithmetic behavior intentionally rather than depending on debug-versus-release differences.

## **2.5 Type conversion**

Rust does not silently perform many implicit numeric conversions.

```
let sensor_value: u16 = 1000;

let output_value: u8 = sensor_value as u8;
```

The `as` operator performs a cast, but it does not validate whether the value fits.

A safer conversion uses `TryFrom`:

```
use core::convert::TryFrom;

let sensor_value: u16 = 1000;

let output_value = u8::try_from(sensor_value);

match output_value {
    Ok(value) => {
        // Conversion succeeded.
    }
    Err(_) => {
        // Value does not fit.
    }
}
```

For hardware and protocol code, explicit range validation is important.

## **2.6 Arrays and slices**

Arrays have a fixed size encoded in their type.

```
let samples: [u16; 4] = [100, 200, 300, 400];
```

A slice is a view over a contiguous sequence.

```
fn process_samples(samples: &[u16]) {
    for sample in samples {
        // Process sample.
    }
}
```

Mutable slices:

```
fn clear_buffer(buffer: &mut [u8]) {
    for byte in buffer {
        *byte = 0;
    }
}
```

Slices are particularly useful in firmware because they carry a length alongside a reference to the data.

This makes buffer interfaces more expressive than raw pointers without length information.

## **2.7 Tuples and structures**

Tuples group values:

```
let measurement: (u16, u16) = (3300, 250);
```

Structures provide named fields:

```
struct SensorReading {
    voltage_mv: u16,
    current_ma: u16,
    timestamp: u32,
}
```

Usage:

```
let reading = SensorReading {
    voltage_mv: 3300,
    current_ma: 250,
    timestamp: 1000,
};
```

A structure is usually preferable for application-level data because its fields are self-describing.

## **2.8 Enumerations**

Rust enumerations are more expressive than traditional C enumerations.

```
enum DeviceState {
    Initializing,
    Ready,
    Running,
    Fault,
}
```

A state machine can use the enumeration directly:

```
fn transition(state: DeviceState) -> DeviceState {
    match state {
        DeviceState::Initializing => DeviceState::Ready,
        DeviceState::Ready => DeviceState::Running,
        DeviceState::Running => DeviceState::Fault,
        DeviceState::Fault => DeviceState::Fault,
    }
}
```

The `match` expression must handle every possible variant unless a wildcard pattern is used.

This exhaustive checking is particularly useful for safety-critical state machines.

## **2.9 Pattern matching**

Pattern matching allows explicit handling of alternatives.

```
fn interpret_status(status: u8) {
    match status {
        0 => {
            // Normal.
        }
        1 => {
            // Warning.
        }
        2 => {
            // Fault.
        }
        _ => {
            // Unknown status.
        }
    }
}
```

For protocol parsing, pattern matching can make response-code handling clearer and reduce accidental omission of cases.

# **3. Ownership — Rust's Core Memory Model**

## **3.1 What is ownership?**

Ownership defines which part of a program is responsible for a value.

Every Rust value has an owner.

When the owner goes out of scope, the value is normally dropped and its resources are released.

Three foundational ownership rules:

1. Each value has one owner at a time.
2. Ownership can be transferred.
3. When an owner goes out of scope, its value is dropped unless ownership has been transferred elsewhere.

This system enables memory management without a garbage collector.

## **3.2 Ownership and scope**

```
fn main() {
    let device_name = String::from("Sensor");

    println!("{device_name}");
}
```

The variable `device_name` owns a dynamically allocated string.

At the end of its scope, Rust invokes the value's destructor through its `Drop` implementation, releasing its allocated resources.

```
main()
  |
  +-- device_name owns String
  |
  +-- String uses allocated storage
  |
  +-- scope ends
  |
  +-- String dropped
  |
  +-- allocation released
```

For embedded firmware, this is useful because resource lifetime becomes explicit in the program structure.

## **3.3 Move semantics**

Consider:

```
let first = String::from("embedded");

let second = first;
```

The ownership of the string is moved to `second`.

After the move, `first` cannot be used.

```
let first = String::from("embedded");
let second = first;

// Compilation error if first is used here.
```

This prevents two owners from independently freeing the same allocation.

## **3.4 Copy semantics**

Small types implementing the `Copy` trait are copied rather than moved.

```
let first: u32 = 100;
let second = first;

println!("{first}");
println!("{second}");
```

Both values remain usable.

Typical `Copy` types include:

- Integer primitives.
- Boolean values.
- Floating-point primitives.
- Characters.
- Tuples of `Copy` values.
- Some small user-defined structures.

A type that owns a heap allocation, such as `String`, is not `Copy`.

## **3.5 Clone semantics**

`Clone` explicitly duplicates a value.

```
let first = String::from("firmware");
let second = first.clone();
```

Both strings can now be used independently.

However, cloning an allocated string generally requires allocation and copying.

This may be inappropriate in constrained firmware, especially in interrupt handlers or timing-sensitive code.

# **4. Borrowing and References**

Ownership controls who owns a value. Borrowing allows other parts of a program to access that value temporarily without taking ownership.

Rust uses references for borrowing.

## **4.1 Immutable references**

An immutable reference allows reading a value without owning it.

```
fn print_device_name(name: &String) {
    println!("{name}");
}

fn main() {
    let device_name = String::from("Temperature Sensor");

    print_device_name(&device_name);

    // Ownership remains with device_name.
    println!("{device_name}");
}
```

The `&` operator creates a reference.

The function receives a reference rather than taking ownership of the string.

For read-only function parameters, prefer `&str` when the function only needs string data:

```
fn print_device_name(name: &str) {
    println!("{name}");
}
```

This accepts string slices and borrowed string data without requiring ownership transfer.

## **4.2 Mutable references**

A mutable reference permits modification of the borrowed value.

```
fn update_voltage(voltage: &mut u16) {
    *voltage = 3300;
}

fn main() {
    let mut voltage = 0;

    update_voltage(&mut voltage);

    assert_eq!(voltage, 3300);
}
```

The `&mut` syntax creates a mutable reference.

The `*` operator dereferences the reference to access the underlying value.

## **4.3 Borrowing rules**

Rust's fundamental borrowing rules are:

- You can have multiple immutable references to a value.
- You can have one mutable reference to a value at a time.
- You cannot have mutable and immutable references that overlap in ways that violate the borrowing rules.
- References must not outlive the data they reference.

Conceptually:

```
                  ONE VALUE
                      |
          +-----------+-----------+
          |                       |
          v                       v
    IMMUTABLE BORROW         IMMUTABLE BORROW
          |                       |
          +-----------+-----------+
                      |
                   ALLOWED
```

But:

```
                  ONE VALUE
                      |
          +-----------+-----------+
          |                       |
          v                       v
    MUTABLE BORROW          IMMUTABLE BORROW
          |                       |
          +-----------+-----------+
                      |
               NOT ALLOWED
               IF OVERLAPPING
```

These rules prevent many data races and invalid references.

## **4.4 Borrowing in embedded applications**

Consider a sensor buffer.

```
fn calculate_average(samples: &[u16]) -> u32 {
    let mut total = 0u32;

    for sample in samples {
        total += u32::from(*sample);
    }

    if samples.is_empty() {
        return 0;
    }

    total / samples.len() as u32
}
```

The function borrows the buffer immutably.

It does not need to:

- Copy the complete buffer.
- Take ownership.
- Allocate memory.
- Return ownership to the caller.

This is useful for communication packets, ADC samples, DMA buffers, and diagnostic records.

## **4.5 Mutable slices**

A mutable slice allows a function to modify an existing region of memory.

```
fn clear_samples(samples: &mut [u16]) {
    for sample in samples {
        *sample = 0;
    }
}
```

The caller retains ownership of the original array.

This is an effective interface for fixed-capacity firmware buffers.

# **5. Lifetimes and Reference Validity**

## **5.1 Why lifetimes exist**

A reference must never outlive the object it references.

Consider:

```
fn invalid_reference() -> &str {
    let message = String::from("ready");

    &message
}
```

This is rejected by the compiler because `message` is destroyed when the function returns.

Returning a reference to its data would create a dangling reference.

## **5.2 Lifetime annotations**

Lifetimes describe relationships between references.

```
fn longer<'a>(first: &'a str, second: &'a str) -> &'a str {
    if first.len() >= second.len() {
        first
    } else {
        second
    }
}
```

The lifetime parameter `'a` communicates that the returned reference is valid for the lifetime shared by the input references.

A lifetime annotation does not extend the actual lifetime of data. It describes constraints that must already be satisfied.

## **5.3 Structs containing references**

```
struct SensorView<'a> {
    samples: &'a [u16],
}
```

The structure borrows a slice. Its lifetime is constrained by the lifetime of that slice.

```
fn process_sensor<'a>(samples: &'a [u16]) -> SensorView<'a> {
    SensorView { samples }
}
```

This is useful for temporary views of hardware data, packet buffers, and read-only configuration.

## **5.4&#x20;**`'static`**&#x20;lifetime**

The `'static` lifetime means that a reference is valid for the entire program execution.

String literals are a common example:

```
let message: &'static str = "System ready";
```

Static storage can also be referenced for the program's lifetime:

```
static CONFIGURATION: [u8; 4] = [1, 2, 3, 4];

fn configuration() -> &'static [u8; 4] {
    &CONFIGURATION
}
```

In embedded systems, static memory is useful for:

- Fixed lookup tables.
- Hardware configuration.
- Constant messages.
- Device descriptors.
- Persistent application state.
- Statically allocated task stacks.

However, `'static` does not mean that a value is stored in Flash. Placement depends on mutability, compiler decisions, linker configuration, and the target memory map.

## **5.5 Lifetime design in driver APIs**

A driver may borrow a peripheral for its lifetime.

Conceptually:

```
struct UartDriver<'a> {
    peripheral: &'a mut UartPeripheral,
}
```

The driver cannot outlive the peripheral reference it holds.

This can prevent two independent drivers from simultaneously claiming exclusive ownership of the same hardware peripheral.

# **6. Traits, Generics, and Zero-Cost Abstraction**

Traits define shared behavior. Generics allow code to operate over multiple types that implement the required behavior.

These mechanisms are central to reusable embedded driver design.

## **6.1 Defining a trait**

```
trait OutputPin {
    fn set_high(&mut self);
    fn set_low(&mut self);
}
```

A hardware-specific type can implement the trait:

```
struct LedPin {
    state: bool,
}

impl OutputPin for LedPin {
    fn set_high(&mut self) {
        self.state = true;
    }

    fn set_low(&mut self) {
        self.state = false;
    }
}
```

A generic function can then operate on any compatible output pin:

```
fn blink<P: OutputPin>(pin: &mut P) {
    pin.set_high();
    pin.set_low();
}
```

The application does not need to know the hardware implementation details.

## **6.2 Static dispatch**

Generic functions commonly use static dispatch.

```
fn control<P: OutputPin>(pin: &mut P) {
    pin.set_high();
}
```

The compiler generates specialized code for concrete types used by the program.

This can avoid runtime dispatch overhead.

The trade-off is that multiple instantiations can increase code size.

This is particularly important on MCUs with limited Flash.

## **6.3 Dynamic dispatch**

Traits can also be used through trait objects.

```
fn control(pin: &mut dyn OutputPin) {
    pin.set_high();
}
```

This uses dynamic dispatch, typically through a virtual method table.

It can provide flexibility when the concrete implementation is not known at compile time.

The trade-offs include:

- Indirect calls.
- Additional representation requirements.
- Object-safety restrictions.
- Possible runtime overhead.

In small firmware, static dispatch is often preferred, but dynamic dispatch can be appropriate when its flexibility justifies the cost.

## **6.4 Associated types**

Traits can define associated types.

```
trait Sensor {
    type Reading;

    fn read(&mut self) -> Self::Reading;
}
```

A temperature sensor might implement:

```
struct TemperatureSensor;

impl Sensor for TemperatureSensor {
    type Reading = i16;

    fn read(&mut self) -> Self::Reading {
        250
    }
}
```

Associated types make driver interfaces more expressive.

## **6.5 Zero-cost abstractions**

Rust's zero-cost abstraction philosophy aims to make high-level constructs compile into code comparable to manually written low-level code when equivalent operations are used.

Examples include:

- Generic functions.
- Iterator abstractions.
- Trait-based interfaces.
- Borrowed slices.
- Compile-time constants.
- Strongly typed wrappers.

However, zero-cost does not mean zero resource usage in every case.

Code size, stack usage, monomorphization, and compiler optimization still need measurement.

# **7.&#x20;**`no_std`**,&#x20;**`no_main`**, and Bare-Metal Rust**

Embedded Rust frequently operates without a conventional operating system or hosted runtime.

Two important attributes are `no_std` and `no_main`.

## **7.1 What is&#x20;**`no_std`**?**

The `#![no_std]` attribute tells Rust not to link the standard library.

```
#![no_std]
```

Instead, firmware normally uses the `core` library.

The `core` library includes essential language facilities such as:

- Primitive types.
- Slices.
- References.
- Iterators.
- Option and Result.
- Formatting traits.
- Atomic types where supported.
- Fundamental memory and pointer abstractions.

It does not require a conventional operating system.

## **7.2&#x20;**`core`**,&#x20;**`alloc`**, and&#x20;**`std`

| Library | Purpose                            | Typical embedded use                   |
| ------- | ---------------------------------- | -------------------------------------- |
| `core`  | Fundamental language functionality | Nearly universal in `no_std`           |
| `alloc` | Allocation-aware collections       | Optional, when an allocator exists     |
| `std`   | Hosted standard library            | Embedded Linux and hosted environments |

`alloc` provides types such as:

- `String`.
- `Vec`.
- `Box`.
- `BTreeMap`.

But these require an allocator.

A bare-metal MCU application does not automatically have a heap allocator simply because the Rust language supports allocation.

## **7.3 What is&#x20;**`no_main`**?**

In conventional hosted Rust applications, the runtime provides the entry point.

A bare-metal firmware may provide its own entry point.

```
#![no_std]
#![no_main]
```

A runtime or startup crate typically provides the reset handling and entry-point integration.

The exact setup depends on the target architecture and runtime ecosystem.

## **7.4 Panic handling**

Rust panics indicate that execution encountered an unrecoverable failure in the current execution model.

In `no_std` firmware, a panic handler must be provided.

Illustrative example:

```
#![no_std]
#![no_main]

use core::panic::PanicInfo;

#[panic_handler]
fn panic(_info: &PanicInfo) -> ! {
    loop {
        // Platform-specific safe fault handling.
    }
}
```

An actual production panic handler may:

- Capture diagnostic information.
- Disable unsafe peripheral activity.
- Record a crash marker.
- Reset the device.
- Enter a controlled fault state.
- Notify a watchdog or supervisor.

The handler must not depend on unavailable runtime facilities.

## **7.5 Embedded entry point**

Using a suitable runtime crate, a simplified firmware application can look like:

```
#![no_std]
#![no_main]

use cortex_m_rt::entry;

#[entry]
fn main() -> ! {
    loop {
        // Firmware main loop.
    }
}
```

This example assumes a compatible Cortex-M target and runtime dependency.

It is not a complete standalone build: the project also requires a target configuration, linker setup, panic handler, and appropriate dependency versions.

## **7.6 Why embedded Rust needs a runtime crate**

A runtime crate may provide:

- Reset vector integration.
- Interrupt vector table.
- Startup initialization.
- `.data` copying.
- `.bss` initialization.
- Stack setup.
- Entry-point support.
- Exception handling integration.

The runtime must match the target architecture and the selected startup and linker configuration.

# **8. Rust Memory Model and Embedded Allocation**

## **8.1 Stack allocation**

Local values with ordinary automatic lifetimes are commonly placed on the stack, although the compiler may optimize their storage.

```
fn process() {
    let sample: u16 = 1024;
}
```

The stack is generally appropriate for:

- Small local values.
- Temporary state.
- Bounded intermediate buffers.
- Function call frames.

Large stack allocations can be dangerous on small MCUs.

## **8.2 Static allocation**

Static objects are useful for fixed-size firmware resources.

```
static DEVICE_BUFFER: [u8; 128] = [0; 128];
```

Mutable static memory requires an appropriate synchronization and ownership strategy.

A static declaration alone does not make concurrent access safe.

## **8.3 Heap allocation**

Dynamic allocation is possible when an allocator is configured.

```
extern crate alloc;

use alloc::vec::Vec;

fn collect_samples() -> Vec<u16> {
    let mut samples = Vec::new();

    samples.push(100);
    samples.push(200);

    samples
}
```

This requires:

- An allocator implementation.
- Heap memory configuration.
- Sufficient memory.
- Defined allocation-failure behavior.

In many constrained firmware systems, heap allocation is restricted or avoided.

## **8.4 Why heap use can be problematic**

Potential concerns include:

- Fragmentation.
- Unpredictable allocation time.
- Allocation failure.
- Increased RAM usage.
- More complex failure recovery.
- Difficult worst-case timing analysis.

For real-time firmware, static allocation and fixed-capacity data structures can provide more predictable resource behavior.

## **8.5 Fixed-capacity containers**

A fixed-capacity collection stores data in a bounded region.

For example, the `heapless` ecosystem provides allocation-free collections suitable for `no_std` applications.

Conceptually:

```
use heapless::Vec;

fn create_samples() -> Vec<u16, 8> {
    let mut samples = Vec::new();

    let _ = samples.push(100);
    let _ = samples.push(200);

    samples
}
```

The capacity is encoded in the type.

A production implementation should handle `push` failure rather than silently ignoring it.

This design is useful for:

- Sensor sample queues.
- Communication buffers.
- Command queues.
- Fixed-size event lists.
- Embedded protocol processing.

## **8.6 Memory budgeting**

An embedded Rust application still requires a complete memory budget.

```
              MCU SRAM
      +-----------------------+
      | Static application    |
      +-----------------------+
      | Peripheral buffers    |
      +-----------------------+
      | RTOS task stacks      |
      +-----------------------+
      | Main / interrupt stack|
      +-----------------------+
      | Optional heap         |
      +-----------------------+
      | Safety margin         |
      +-----------------------+
```

The exact arrangement depends on the linker script, memory architecture, and runtime.

Measure actual section sizes and stack usage rather than assuming Rust's abstractions make memory consumption negligible.

# **9. Unsafe Rust and Hardware Access**

Rust's safe language rules cannot directly express every hardware operation.

Embedded programming sometimes requires interaction with memory addresses, processor registers, interrupt state, and hardware-managed memory.

Rust provides `unsafe` for operations that require additional guarantees from the programmer.

## **9.1 What does&#x20;**`unsafe`**&#x20;mean?**

An unsafe block permits certain operations that the compiler cannot fully verify.

It does not disable all Rust safety checks.

```
unsafe {
    // Operations requiring additional guarantees.
}
```

Unsafe Rust is needed for operations such as:

- Dereferencing raw pointers.
- Accessing mutable static variables under applicable rules.
- Calling unsafe functions.
- Accessing certain foreign interfaces.
- Implementing unsafe traits.

The programmer must uphold the documented safety requirements.

## **9.2 Raw pointers**

Rust has two fundamental raw pointer types:

```
*const T
*mut T
```

Example:

```
let value: u32 = 100;

let pointer: *const u32 = &value;
```

Dereferencing a raw pointer requires an unsafe block:

```
unsafe {
    let result = *pointer;
    assert_eq!(result, 100);
}
```

Unlike references, raw pointers may be null, dangling, misaligned, or point to hardware addresses. Their validity must be established by the programmer before dereferencing.

## **9.3 Memory-mapped register access**

A hardware register can be represented using a raw pointer.

```
const GPIO_BASE: usize = 0x4002_0000;
const GPIO_OUTPUT_OFFSET: usize = 0x14;

fn set_gpio_register(value: u32) {
    let address = GPIO_BASE + GPIO_OUTPUT_OFFSET;

    let register = address as *mut u32;

    unsafe {
        core::ptr::write_volatile(register, value);
    }
}
```

This is illustrative only.

The address, access width, alignment, and register semantics must match the actual device.

`write_volatile` requests a volatile memory write. It does not prove that the address is valid or that the operation is correct for the peripheral.

## **9.4 Volatile reads and writes**

Rust provides volatile operations through `core::ptr`.

```
unsafe {
    let value = core::ptr::read_volatile(register);
}
```

```
unsafe {
    core::ptr::write_volatile(register, value);
}
```

These operations are useful for MMIO because a peripheral register may change independently of normal program execution.

However, volatile operations do not automatically provide:

- Atomicity.
- Mutual exclusion.
- Cache coherency.
- Hardware memory barriers.
- Correct peripheral sequencing.
- Protection from concurrent register modification.

These guarantees must be provided by the appropriate architecture-specific mechanism.

## **9.5 Encapsulating unsafe code**

A major Rust engineering principle is to keep unsafe code small and expose a safe interface when its invariants can be upheld.

```
          APPLICATION
               |
               v
       SAFE GPIO INTERFACE
               |
               v
       DRIVER IMPLEMENTATION
               |
               v
         SMALL UNSAFE AREA
               |
               v
         MMIO REGISTER
               |
               v
            HARDWARE
```

For example, an application should ideally call:

```
led.set_high();
```

rather than repeatedly manipulating raw hardware addresses.

The driver owns the unsafe implementation details.

## **9.6 Safety invariants**

Every unsafe abstraction should document its invariants.

For an MMIO abstraction, these may include:

1. The register address exists on the selected device.
2. The pointer is correctly aligned.
3. The access width is supported.
4. The register has the expected read/write behavior.
5. No conflicting access violates peripheral requirements.
6. The hardware clock and power domain are enabled.
7. Any required barriers or sequencing are applied.

Unsafe code should be reviewed as carefully as a hardware driver written in C.

# **10. Peripheral Access Crates, HALs, and BSPs**

Rust's embedded ecosystem commonly separates peripheral access from higher-level device behavior.

Three important layers are PAC, HAL, and BSP.

## **10.1 Peripheral Access Crate (PAC)**

A PAC provides low-level access to the MCU's peripheral registers.

It is generally generated from hardware descriptions such as SVD files.

It commonly provides:

- Peripheral structures.
- Register definitions.
- Bit-field accessors.
- Interrupt identifiers.
- Peripheral ownership tokens.

Conceptual example:

```
let peripherals = pac::Peripherals::take().unwrap();

let gpio = peripherals.GPIOA;
```

The exact names and API vary by MCU family and PAC.

A PAC is generally closer to the hardware reference manual than a HAL.

## **10.2 Hardware Abstraction Layer (HAL)**

A HAL provides higher-level peripheral operations.

For example:

```
let led = gpioa.pa5.into_push_pull_output();

led.set_high();
```

This is a representative pattern, not a universal API.

The HAL may encapsulate:

- Register configuration.
- Pin modes.
- Clock setup.
- Peripheral initialization.
- Interrupt configuration.
- Communication protocols.
- Hardware-specific behavior.

A well-designed HAL reduces application dependence on raw register layouts.

## **10.3 Board Support Package (BSP)**

A BSP represents the complete board-specific hardware configuration.

It may include:

- MCU peripheral configuration.
- Pin assignments.
- Clock configuration.
- External memory setup.
- Sensor drivers.
- Display drivers.
- Board-level power control.
- Debug interfaces.

The relationship can be represented as:

```
              APPLICATION
                   |
                   v
             BOARD SUPPORT
                PACKAGE
                   |
                   v
          HARDWARE ABSTRACTION
                LAYER
                   |
                   v
         PERIPHERAL ACCESS CRATE
                   |
                   v
               MCU REGISTERS
                   |
                   v
                HARDWARE
```

A BSP is particularly useful when the same application must support multiple development boards or production hardware revisions.

## **10.4 Ownership-based peripheral access**

Many embedded Rust PACs use a singleton ownership model.

Conceptually:

```
let peripherals = pac::Peripherals::take()
    .expect("Peripherals already taken");
```

This prevents ordinary safe application code from independently acquiring the same peripheral singleton multiple times.

The model reduces accidental peripheral aliasing.

However, it does not automatically prevent every hardware conflict. Raw pointers, unsafe code, external bus masters, DMA, and other execution contexts still require appropriate synchronization and ownership rules.

## **10.5 The Embedded HAL ecosystem**

The embedded-hal project defines common traits for hardware abstraction.

Its interfaces can cover:

- Digital input pins.
- Digital output pins.
- Delay operations.
- SPI.
- I2C.
- PWM.
- Serial communication.
- Other embedded capabilities.

A driver built against a compatible trait can potentially work with multiple MCU families without rewriting its application logic.

This is an important architectural advantage.

# **11. Interrupt Handling in Rust**

Interrupts are a central part of embedded systems. Rust's ownership model changes how shared state should be designed.

## **11.1 Interrupt handlers**

A Cortex-M runtime can provide interrupt-handler attributes.

Illustrative example:

```
use cortex_m_rt::interrupt;

#[interrupt]
fn TIM2() {
    // Handle timer interrupt.
}
```

This requires a compatible target and runtime configuration.

The interrupt handler must use the correct interrupt name and satisfy the runtime's requirements.

## **11.2 Shared mutable state**

Consider a counter shared between an interrupt handler and foreground code.

Unrestricted mutable global access is unsafe.

A better design uses a synchronization abstraction appropriate to the execution environment.

Conceptually:

```
             TIMER ISR
                 |
                 v
           EVENT PRODUCER
                 |
                 v
         SHARED EVENT STATE
                 |
                 v
            MAIN LOOP
                 |
                 v
          EVENT PROCESSING
```

## **11.3 Critical sections**

Critical-section abstractions allow shared state to be accessed while temporarily preventing conflicting execution.

An ecosystem crate provides portable interfaces for critical sections.

Illustrative example:

```
use core::cell::Cell;
use critical_section::Mutex;

static EVENT_COUNT: Mutex<Cell<u32>> =
    Mutex::new(Cell::new(0));

fn increment_event_count() {
    critical_section::with(|cs| {
        EVENT_COUNT
            .borrow(cs)
            .set(EVENT_COUNT.borrow(cs).get() + 1);
    });
}
```

This is an illustration of the abstraction pattern. Production code should ensure that the selected critical-section implementation supports the actual interrupt and multicore environment.

The mechanism's implementation is target-dependent.

## **11.4 Why critical sections matter**

A critical section can protect a compound operation that is not otherwise atomic.

For example:

```
READ SHARED VALUE
       |
       v
MODIFY VALUE
       |
       v
WRITE SHARED VALUE
```

Without protection, an interrupt could modify the same value between these steps.

The protected operation prevents that conflicting execution during the critical section.

Critical sections should remain short because they increase interrupt latency.

## **11.5 Atomic types**

Rust provides atomic types through `core::sync::atomic`.

Example:

```
use core::sync::atomic::{AtomicU32, Ordering};

static EVENT_COUNT: AtomicU32 = AtomicU32::new(0);

fn record_event() {
    EVENT_COUNT.fetch_add(1, Ordering::Relaxed);
}

fn read_event_count() -> u32 {
    EVENT_COUNT.load(Ordering::Relaxed)
}
```

The `Relaxed` ordering provides atomicity for the counter operation but does not establish synchronization ordering for unrelated data.

Other orderings include:

- `Acquire`
- `Release`
- `AcqRel`
- `SeqCst`

The correct ordering depends on the data-sharing protocol.

An atomic operation is not necessarily lock-free on every target.

Before using atomics in an ISR, verify the target's atomic support and the operation's implementation.

## **11.6 Interrupt latency and priority**

Rust does not change the fundamental hardware constraints of interrupts.

Important metrics include:

- Interrupt latency.
- Interrupt response time.
- ISR execution time.
- Interrupt nesting depth.
- Priority inversion.
- Worst-case execution time.
- Maximum interrupt masking duration.

A memory-safe program can still have unacceptable real-time behavior.

## **11.7 Deferred interrupt processing**

A robust architecture keeps ISR work short and transfers complex processing to the main loop or an RTOS task.

```
        HARDWARE EVENT
               |
               v
          INTERRUPT
               |
               v
       CAPTURE MINIMUM DATA
               |
               v
        ACKNOWLEDGE SOURCE
               |
               v
         RECORD EVENT
               |
               v
          RETURN FROM ISR
               |
               v
        MAIN LOOP / TASK
               |
               v
         COMPLEX PROCESSING
```

This separation improves timing predictability and makes application logic easier to test.

# **12. DMA, Buffers, and Memory Safety**

Direct Memory Access allows a peripheral to transfer data to or from memory without requiring the CPU to move each byte individually.

Rust ownership helps model buffer access, but DMA introduces an important complication: hardware accesses memory independently of the CPU's ordinary execution.

## **12.1 DMA architecture**

```
             PERIPHERAL
                  |
                  v
              DMA ENGINE
                  |
                  v
             MEMORY BUFFER
                  |
                  v
                CPU
                  |
                  v
            APPLICATION
```

The DMA controller and CPU may access the same memory region.

This creates an ownership and synchronization problem.

## **12.2 CPU and DMA ownership**

A useful conceptual rule is:

**At any given moment, one execution agent should have clearly defined authority to modify a particular buffer region.**

Example lifecycle:

```
         CPU OWNS BUFFER
                |
                v
         PREPARE TRANSFER
                |
                v
        TRANSFER TO DMA
                |
                v
          DMA OWNS BUFFER
                |
                v
        TRANSFER COMPLETES
                |
                v
        VERIFY / SYNCHRONIZE
                |
                v
          CPU OWNS BUFFER
```

The exact memory and cache operations depend on the MCU.

## **12.3 Why borrowing alone is insufficient**

Rust's borrow checker tracks access through Rust references and ownership rules.

It does not automatically know that a DMA engine is modifying memory.

A DMA driver must use a safe abstraction that ensures:

- The buffer remains alive during the transfer.
- The CPU does not access it incompatibly.
- DMA cannot write beyond the allocated region.
- The memory is accessible to the DMA controller.
- Alignment and transfer width are correct.
- Cache maintenance is performed when necessary.
- Transfer completion is observed correctly.

## **12.4 Cache coherency**

Some processors use data caches.

If DMA writes to RAM while the CPU has a cached copy of the same region, the CPU might read stale data.

Likewise, DMA might read stale RAM contents if the CPU's modified data remains only in cache.

Possible mechanisms include:

- Cache clean operations.
- Cache invalidate operations.
- Memory barriers.
- Non-cacheable memory regions.
- Dedicated DMA memory.
- Hardware-coherent interconnects.

The correct sequence is architecture- and device-specific.

`volatile` does not solve cache coherency.

## **12.5 DMA-safe abstractions**

A robust DMA interface may use ownership transfer:

```
APPLICATION
     |
     v
OWNED BUFFER
     |
     v
DMA DRIVER
     |
     v
TRANSFER IN PROGRESS
     |
     v
TRANSFER COMPLETION
     |
     v
OWNED BUFFER RETURNED
     |
     v
APPLICATION
```

The application cannot safely access the transferred buffer while the DMA driver owns it.

This is a powerful use of Rust's ownership model, but the driver still needs carefully audited unsafe code to interact with the DMA hardware.

# **13. C Interoperability and Mixed-Language Firmware**

Embedded systems frequently contain legacy C code, vendor libraries, assembly startup routines, and Rust application logic.

Rust can interoperate with C through a defined ABI.

## **13.1 Calling C from Rust**

Rust can declare foreign functions.

```
unsafe extern "C" {
    fn hardware_reset();
    fn read_adc(channel: u8) -> u16;
}
```

Calling these functions requires unsafe because Rust cannot independently verify the foreign implementation's behavior.

```
fn reset_device() {
    unsafe {
        hardware_reset();
    }
}
```

The declaration must match the C function's ABI and actual signature.

## **13.2 Exporting Rust functions to C**

```
#[unsafe(no_mangle)]
pub extern "C" fn firmware_status() -> u32 {
    0
}
```

This exposes a function with a C-compatible calling convention and symbol name.

The exact attribute syntax can depend on the Rust edition and toolchain. Modern editions require an unsafe attribute form for certain symbol-affecting attributes.

## **13.3 C-compatible structures**

Rust's default structure layout is not guaranteed to match C layout.

Use `#[repr(C)]` when a structure crosses a C ABI boundary.

```
#[repr(C)]
pub struct SensorReading {
    pub voltage_mv: u16,
    pub current_ma: u16,
    pub status: u8,
}
```

This requests C-compatible field layout according to the target ABI.

It does not automatically make every possible Rust type suitable for C interoperability.

Avoid passing Rust-specific types such as `String`, `Vec`, trait objects, or references across a C ABI boundary unless a carefully designed interface defines how their representations and ownership are handled.

## **13.4 Mixed-language architecture**

```
               APPLICATION
                    |
                    v
                RUST CORE
                    |
             +------+------+
             |             |
             v             v
        RUST DRIVER     C LIBRARY
             |             |
             v             v
        PAC / HAL      VENDOR SDK
             |             |
             +------+------+
                    |
                    v
                HARDWARE
```

This can be useful when:

- Existing C drivers are stable.
- Vendor SDK support is stronger in C.
- A team wants gradual migration.
- Legacy code cannot be rewritten immediately.
- Rust is introduced for new application modules.

## **13.5 FFI safety rules**

Every C/Rust interface should define:

- Function calling convention.
- Integer widths.
- Structure layout.
- Pointer validity.
- Buffer lengths.
- Ownership transfer.
- Nullability.
- Error representation.
- Thread and interrupt safety.
- Resource lifetime.

The interface should use explicit contracts rather than relying on assumptions.

# **14. Embedded Rust Toolchains and Development Environment**

## **14.1 Rust toolchain components**

The Rust embedded development environment commonly includes:

| Component       | Purpose                                     |
| --------------- | ------------------------------------------- |
| `rustc`         | Rust compiler                               |
| Cargo           | Build and dependency management             |
| `rustup`        | Toolchain and target management             |
| `rustfmt`       | Code formatting                             |
| Clippy          | Linting and static checks                   |
| `rust-analyzer` | Editor language intelligence                |
| `probe-rs`      | Embedded debugging and flashing ecosystem   |
| GDB             | Low-level target debugging                  |
| OpenOCD         | Debug and programming interface             |
| LLVM tools      | Object inspection and machine-code analysis |

## **14.2 Installing a cross-compilation target**

For a typical Cortex-M4F target using the Thumb instruction set:

```
rustup target add thumbv7em-none-eabihf
```

The target triple communicates important platform information:

```
thumbv7em-none-eabihf
|
+-- thumb: instruction set
|
+-- v7em: ARM architecture profile
|
+-- none: no hosted operating system
|
+-- eabihf: hard-float ABI
```

This target is not appropriate for every Cortex-M4 device. The exact target depends on the processor's floating-point support and selected ABI.

Other examples include:

| Target                         | General platform                   |
| ------------------------------ | ---------------------------------- |
| `thumbv6m-none-eabi`           | ARMv6-M class devices              |
| `thumbv7m-none-eabi`           | ARMv7-M devices                    |
| `thumbv7em-none-eabi`          | ARMv7E-M without hard-float ABI    |
| `thumbv7em-none-eabihf`        | ARMv7E-M with hard-float ABI       |
| `thumbv8m.main-none-eabihf`    | ARMv8-M Mainline hard-float target |
| `riscv32imac-unknown-none-elf` | RISC-V bare-metal target           |

Always verify target support against the actual processor and toolchain.

## **14.3 A minimal Cargo project**

```
cargo new embedded-controller --bin
cd embedded-controller
```

A typical project structure:

```
embedded-controller/
|
+-- Cargo.toml
|
+-- .cargo/
|   +-- config.toml
|
+-- src/
|   +-- main.rs
|   +-- lib.rs
|   +-- drivers/
|   +-- services/
|
+-- memory.x
|
+-- build.rs
|
+-- tests/
|
+-- docs/
```

A simplified Cargo manifest:

```
[package]
name = "embedded-controller"
version = "0.1.0"
edition = "2024"

[dependencies]

[profile.dev]
panic = "abort"

[profile.release]
panic = "abort"
lto = true
codegen-units = 1
opt-level = "s"
```

These settings are examples, not universal production defaults. Panic behavior, LTO, optimization level, and code-generation settings should be selected according to debugging, performance, code-size, and reliability requirements.

## **14.4 Target configuration**

A simplified `.cargo/config.toml`:

```
[build]
target = "thumbv7em-none-eabihf"

[target.thumbv7em-none-eabihf]
rustflags = [
    "-C", "link-arg=-Tmemory.x"
]
```

The actual linker configuration may require additional runtime, memory, and architecture-specific options.

## **14.5 Useful Cargo commands**

```
cargo build
```

Build the project.

```
cargo build --release
```

Build an optimized version.

```
cargo check
```

Perform compilation checks without generating a final executable.

```
cargo test
```

Run tests supported by the configured test environment.

```
cargo fmt
```

Format the code.

```
cargo clippy
```

Run Rust's Clippy lint collection.

```
cargo tree
```

Inspect the dependency graph.

```
cargo metadata
```

Inspect project and dependency metadata.

## **14.6 Firmware inspection**

Useful inspection tools include:

```
llvm-size firmware
```

```
llvm-objdump -h firmware
```

```
llvm-objdump -d firmware
```

```
llvm-nm firmware
```

These help inspect:

- Memory sections.
- Symbols.
- Generated machine instructions.
- Code size.
- Linker placement.

The corresponding tool may also be available through a target-prefixed GNU toolchain.

## **14.7 Dependency management**

Rust uses `Cargo.toml` and `Cargo.lock`.

For controlled firmware builds:

- Commit the lockfile for applications.
- Pin the toolchain where reproducibility matters.
- Review dependency versions.
- Avoid unnecessary dependencies.
- Audit dependency updates.
- Check license compatibility.
- Build with controlled feature selections.
- Verify that dependencies support the intended `no_std` target.

A small dependency graph is particularly valuable for firmware with strict code-size and security requirements.

# **15. Rust Testing, Debugging, and Verification**

Rust improves certain classes of safety, but testing remains essential.

## **15.1 Host-based unit testing**

One of Rust's strengths is that much application logic can be tested on a normal computer without the actual MCU.

For example:

```
fn calculate_average(samples: &[u16]) -> Option<u32> {
    if samples.is_empty() {
        return None;
    }

    let total: u32 = samples
        .iter()
        .map(|value| u32::from(*value))
        .sum();

    Some(total / samples.len() as u32)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn average_is_correct() {
        let samples = [100, 200, 300];

        assert_eq!(calculate_average(&samples), Some(200));
    }

    #[test]
    fn empty_input_returns_none() {
        assert_eq!(calculate_average(&[]), None);
    }
}
```

This logic is independent of the hardware interface.

It can be tested on the host while the actual sensor driver is tested on the MCU.

## **15.2 Hardware-in-the-loop testing**

A hardware-in-the-loop test uses real or simulated hardware to verify firmware behavior.

```
        TEST COMPUTER
              |
              v
        TEST FRAMEWORK
              |
              v
         DEBUG / UART
              |
              v
         TARGET BOARD
              |
       +------+------+
       |             |
       v             v
     SENSOR        ACTUATOR
       |             |
       +------+------+
              |
              v
        TEST OBSERVATIONS
```

Possible test scenarios:

- Startup and reset.
- Peripheral initialization.
- Sensor input boundaries.
- Communication timeouts.
- Interrupt behavior.
- Power-loss recovery.
- Fault injection.
- Watchdog reset.
- DMA transfer completion.

## **15.3 Debugging with probe-rs**

`probe-rs` provides a Rust-oriented embedded tooling ecosystem for supported debug probes and targets.

It can support workflows such as:

- Flashing firmware.
- Starting debug sessions.
- Inspecting memory.
- Reading registers.
- Setting breakpoints.
- Examining execution state.

Compatibility depends on the MCU, probe, and debug interface.

## **15.4 Debugging fault conditions**

Useful diagnostic information includes:

- Reset reason.
- Fault status registers.
- Program counter.
- Link register.
- Stack pointer.
- Exception state.
- Interrupt state.
- Peripheral status.
- Watchdog information.

A production firmware design should define what happens after:

- A panic.
- A processor exception.
- A watchdog timeout.
- A memory integrity failure.
- A peripheral failure.
- An unexpected reset.

## **15.5 Static checks and unsafe auditing**

Useful checks include:

```
cargo fmt --check
cargo clippy --all-targets
cargo check
cargo test
```

For embedded applications, these should be run for the actual target and feature configuration as well.

An unsafe-code review should ask:

1. Is every raw pointer valid?
2. Are alignment and access-width requirements satisfied?
3. Can a reference outlive its data?
4. Can two execution contexts mutate the same data?
5. Can DMA access the buffer unexpectedly?
6. Are interrupt handlers correctly synchronized?
7. Are external functions correctly declared?
8. Are memory barriers required?
9. Are hardware register semantics respected?
10. Are all invariants documented?

# **16. Rust Embedded Firmware Architecture**

A good Rust firmware architecture should make the boundary between application logic and hardware explicit.

## **16.1 Layered architecture**

```
+------------------------------------------------+
|              APPLICATION LAYER                 |
|                                                |
|     State Machines / Control / Workflows       |
+------------------------------------------------+
|               SERVICE LAYER                    |
|                                                |
|    Diagnostics / Storage / Communication       |
+------------------------------------------------+
|               DRIVER LAYER                     |
|                                                |
|      UART / SPI / I2C / ADC / GPIO / DMA       |
+------------------------------------------------+
|                  HAL LAYER                     |
|                                                |
|       Common Peripheral Abstractions           |
+------------------------------------------------+
|                  PAC LAYER                     |
|                                                |
|           MCU Peripheral Registers             |
+------------------------------------------------+
|                 HARDWARE                      |
|                                                |
|         CPU / SRAM / Flash / Peripherals       |
+------------------------------------------------+
```

The application layer should ideally remain independent of the exact MCU model.

The driver and HAL layers handle hardware-specific details.

## **16.2 Module organization**

A practical project:

```
firmware/
|
+-- Cargo.toml
|
+-- src/
|   |
|   +-- main.rs
|   |
|   +-- app/
|   |   +-- mod.rs
|   |   +-- state.rs
|   |   +-- controller.rs
|   |
|   +-- drivers/
|   |   +-- mod.rs
|   |   +-- gpio.rs
|   |   +-- uart.rs
|   |   +-- sensor.rs
|   |
|   +-- services/
|   |   +-- mod.rs
|   |   +-- diagnostics.rs
|   |   +-- communication.rs
|   |
|   +-- board/
|   |   +-- mod.rs
|   |   +-- pins.rs
|   |   +-- clocks.rs
|   |
|   +-- error.rs
|
+-- memory.x
|
+-- build.rs
|
+-- tests/
|
+-- docs/
```

This structure is a starting point, not a mandatory architecture.

Small firmware may need fewer modules. Larger systems may require separate crates for drivers, protocol layers, board support, and application logic.

## **16.3 Error handling**

Rust makes error handling explicit through `Result` and `Option`.

```
enum SensorError {
    CommunicationFailure,
    InvalidMeasurement,
    Timeout,
}

fn read_sensor() -> Result<u16, SensorError> {
    // Hardware-specific reading implementation.
    Ok(250)
}
```

Usage:

```
match read_sensor() {
    Ok(value) => {
        // Process valid measurement.
    }

    Err(SensorError::Timeout) => {
        // Handle timeout.
    }

    Err(SensorError::CommunicationFailure) => {
        // Handle communication failure.
    }

    Err(SensorError::InvalidMeasurement) => {
        // Handle invalid data.
    }
}
```

This is valuable in embedded systems because failure handling must be intentional.

However, returning an error is not itself a recovery strategy. Each failure class needs a defined response.

## **16.4 State machines with Rust enums**

```
enum ControllerState {
    Initializing,
    Ready,
    Operating,
    Recovering,
    Fault,
}

enum Event {
    InitializationComplete,
    Start,
    OperationComplete,
    CommunicationFailure,
    RecoveryComplete,
}
```

A transition function can be explicit:

```
fn transition(
    state: ControllerState,
    event: Event,
) -> ControllerState {
    use ControllerState::*;
    use Event::*;

    match (state, event) {
        (Initializing, InitializationComplete) => Ready,
        (Ready, Start) => Operating,
        (Operating, OperationComplete) => Ready,
        (Operating, CommunicationFailure) => Recovering,
        (Recovering, RecoveryComplete) => Ready,
        (_, CommunicationFailure) => Fault,
        (current, _) => current,
    }
}
```

For production code, the state machine should also define invalid transitions, fault priorities, recovery limits, and diagnostic behavior.

## **16.5 Resource ownership as architecture**

Rust can encode peripheral ownership into types.

For example, a UART driver can own the UART peripheral rather than exposing unrestricted register access to every module.

```
          APPLICATION
               |
               v
          UART SERVICE
               |
               v
          UART DRIVER
               |
               v
        OWNED UART HANDLE
               |
               v
          UART HARDWARE
```

The driver becomes the authoritative owner of the peripheral interface.

This makes accidental duplicate configuration less likely.

# **17. Real-Time Behavior and Performance Engineering**

Rust's safety features do not automatically guarantee real-time behavior.

A firmware application must still satisfy timing requirements.

## **17.1 Worst-case execution time**

Worst-case execution time (WCET) is the maximum execution time of a routine under defined assumptions.

For a periodic control task:

\\[ T\_{\text{execution}} \leq T\_{\text{deadline}} \\]

A task that runs every 10 ms must complete within its assigned deadline, including relevant scheduling and interference effects.

## **17.2 Sources of execution-time variability**

- Interrupts.
- Cache misses.
- Flash wait states.
- Bus contention.
- DMA traffic.
- Peripheral latency.
- Branching.
- Memory allocation.
- Lock contention.
- RTOS scheduling.
- Compiler-generated runtime operations.

## **17.3 Predictable memory design**

For strict real-time firmware, consider:

- Static buffers.
- Fixed-capacity collections.
- Bounded loops.
- Avoidance of unbounded allocation.
- Explicit error paths.
- Limited interrupt masking.
- Measured stack usage.
- Carefully controlled synchronization.

## **17.4 Optimization profiles**

Cargo supports different build profiles.

A typical development configuration:

```
[profile.dev]
opt-level = 0
debug = true
panic = "abort"
```

A size-focused release configuration:

```
[profile.release]
opt-level = "s"
lto = true
codegen-units = 1
panic = "abort"
```

Possible optimization goals:

| Goal               | Strategy                                    |
| ------------------ | ------------------------------------------- |
| Minimum code size  | Size-oriented optimization                  |
| Maximum throughput | Performance-oriented optimization           |
| Predictable timing | Measure and constrain generated code        |
| Debug visibility   | Retain debug information                    |
| Fast builds        | Reduce expensive whole-program optimization |
| Lower RAM use      | Inspect static allocations and stack usage  |

Optimization should be based on measurement, not assumptions about what Rust or C will generate.

## **17.5 Code size and monomorphization**

Generic Rust code can produce specialized machine code for different concrete types.

This is called monomorphization.

It can improve performance but may increase binary size.

Possible mitigation strategies include:

- Avoiding unnecessary generic instantiations.
- Reusing shared implementations.
- Considering dynamic dispatch where appropriate.
- Enabling link-time optimization.
- Removing unused sections.
- Reviewing dependency features.

# **18. Embedded Rust Security and Reliability**

Rust's memory safety properties are useful for security-sensitive devices, but firmware security remains a system-level discipline.

## **18.1 Memory safety**

Rust's safe subset prevents many common errors:

- Use-after-free.
- Double-free.
- Many buffer overflows.
- Dangling references.
- Data races in safe concurrent code.

However, these protections depend on correct unsafe abstractions and correct interaction with hardware.

## **18.2 Unsafe code as a trust boundary**

A useful architecture is to isolate unsafe code into small modules.

```
            SAFE APPLICATION
                    |
                    v
            SAFE DRIVER API
                    |
                    v
            UNSAFE HARDWARE
              ABSTRACTION
                    |
                    v
               PERIPHERAL
```

The unsafe boundary should be documented, reviewed, and tested.

## **18.3 Secure firmware practices**

Embedded Rust projects should still implement:

- Secure boot.
- Firmware signature verification.
- Anti-rollback protection.
- Secure update mechanisms.
- Key protection.
- Debug-port protection.
- Input validation.
- Cryptographic verification.
- Fault handling.
- Secure diagnostics.
- Memory isolation where supported.

Rust does not replace cryptographic engineering or hardware security controls.

## **18.4 Panic and fault policy**

A panic policy should define:

- Whether the device resets.
- Whether the fault is logged.
- Whether a watchdog is activated.
- Whether unsafe outputs are disabled.
- Whether the failure is recoverable.
- Whether a crash record is retained.
- Whether repeated faults trigger a safe state.

For devices that control motors, heaters, power systems, or payment transactions, the appropriate failure behavior must be established from system requirements and hazard analysis.

# **19. Practical Projects and Laboratory Work**

The following projects build progressively from Rust language fundamentals to hardware-level firmware development.

## **Lab 1 — Rust language and ownership**

Implement:

- Integer arithmetic.
- Fixed-width conversions.
- Arrays and slices.
- Structures and enumerations.
- Ownership transfer.
- Immutable and mutable borrowing.
- Lifetime-aware functions.

**Objective:** Understand how Rust manages values and references without a garbage collector.

## **Lab 2 — Fixed-capacity sensor buffer**

Implement a sensor data buffer using fixed-capacity storage.

Requirements:

- Store a maximum of 32 readings.
- Reject new readings when full.
- Remove readings safely.
- Calculate minimum, maximum, and average.
- Avoid dynamic allocation.
- Test empty and full conditions.

**Objective:** Practice bounded memory management.

## **Lab 3 — State-machine implementation**

Implement a controller with these states:

```
       INITIALIZING
             |
             v
           READY
             |
             v
          RUNNING
          /     \
         v       v
      RECOVERY  COMPLETE
         |        |
         v        v
       READY    READY

       Any unrecoverable error
                 |
                 v
                FAULT
```

Requirements:

- Explicit state enumeration.
- Explicit event enumeration.
- Valid transition handling.
- Invalid transition detection.
- Recovery attempt limits.
- Fault diagnostics.

**Objective:** Use Rust's type system to build reliable application logic.

## **Lab 4 —&#x20;**`no_std`**&#x20;firmware**

Create a minimal firmware application.

Requirements:

1. Configure a supported embedded target.
2. Use `#![no_std]`.
3. Use a compatible runtime.
4. Configure the linker script.
5. Define panic behavior.
6. Build an ELF image.
7. Inspect memory sections.
8. Flash the firmware.
9. Verify startup.

**Objective:** Understand how Rust executes without a hosted operating system.

## **Lab 5 — GPIO driver**

Implement a GPIO abstraction.

Required interface:

```
trait DigitalOutput {
    fn set_high(&mut self);
    fn set_low(&mut self);
}

trait DigitalInput {
    fn is_high(&self) -> bool;
}
```

Requirements:

- Configure the pin mode.
- Set and clear the output.
- Read the input.
- Validate pin configuration.
- Separate hardware-specific implementation from application logic.

**Objective:** Understand trait-based hardware abstraction.

## **Lab 6 — UART communication**

Implement a UART driver.

Requirements:

- Configure baud rate.
- Transmit bytes.
- Receive bytes.
- Handle buffer boundaries.
- Handle timeouts.
- Detect communication errors.
- Support non-blocking operation where appropriate.

**Objective:** Build a reusable communication interface.

## **Lab 7 — Interrupt-driven event processing**

Implement a timer interrupt.

Requirements:

- Configure a periodic timer.
- Capture interrupt events.
- Share event state safely.
- Use an appropriate critical-section or atomic mechanism.
- Process events outside the ISR.
- Measure interrupt latency.

**Objective:** Understand embedded concurrency and synchronization.

## **Lab 8 — DMA-based sensor acquisition**

Implement a DMA-based data acquisition system.

Requirements:

- Configure a peripheral.
- Allocate a DMA-compatible buffer.
- Transfer buffer ownership.
- Detect transfer completion.
- Handle cache maintenance if required.
- Validate data integrity.
- Recover from transfer errors.

**Objective:** Understand hardware-managed memory access.

## **Lab 9 — Mixed C and Rust firmware**

Create a small firmware project with:

- A Rust application.
- A C-based vendor driver.
- A C-compatible shared data structure.
- A defined FFI interface.
- Explicit error handling.
- Linker integration.

**Objective:** Understand how Rust can be introduced into existing embedded C projects.

## **Lab 10 — Production firmware integration**

Build a complete small controller with:

- GPIO.
- UART.
- Timer.
- Sensor input.
- State machine.
- Fixed-capacity event queue.
- Diagnostic counters.
- Watchdog handling.
- Error recovery.

Perform:

- Unit testing.
- Hardware testing.
- Static analysis.
- Memory inspection.
- Timing measurement.
- Fault injection.

**Objective:** Integrate language, architecture, and hardware engineering into one firmware system.

# **20. Rust Embedded Engineering Checklist**

| Area        | Engineering requirement                                  |
| ----------- | -------------------------------------------------------- |
| Language    | Understand ownership, borrowing, lifetimes, and traits   |
| Types       | Use appropriate fixed-width integer types                |
| Arithmetic  | Handle overflow and narrowing intentionally              |
| Memory      | Budget static, stack, and optional heap memory           |
| Allocation  | Avoid unbounded allocation in timing-critical paths      |
| `no_std`    | Configure the correct runtime and core environment       |
| Panic       | Define explicit panic and fault behavior                 |
| Unsafe      | Minimize, document, and review unsafe blocks             |
| MMIO        | Validate address, alignment, access width, and semantics |
| PAC         | Use the correct peripheral access definitions            |
| HAL         | Keep application logic independent of register details   |
| BSP         | Centralize board-specific configuration                  |
| Interrupts  | Keep handlers short and bounded                          |
| Concurrency | Use appropriate atomics or critical sections             |
| DMA         | Define buffer ownership and cache-coherency rules        |
| FFI         | Define ABI, memory layout, and ownership contracts       |
| Build       | Pin and verify toolchain and dependency versions         |
| Debugging   | Inspect registers, memory, faults, and generated code    |
| Testing     | Combine host tests with target hardware tests            |
| Timing      | Measure WCET, latency, and interrupt interference        |
| Security    | Implement system-level firmware security controls        |

# **21. Rust Embedded Ecosystem and Further Study**

The following ecosystem components are particularly important.

**Language and compiler**

- The Rust Programming Language — language fundamentals.
- Rust Reference — language rules and semantics.
- Rust Compiler — compilation and target support.
- Cargo — dependency and build management.

  **Embedded development**
- The Embedded Rust Book — bare-metal development concepts.
- Embedded Rust Discovery — practical learning material.
- embedded-hal — reusable hardware traits.
- cortex-m — Cortex-M abstractions.
- cortex-m-rt — startup and runtime support.
- probe-rs — flashing and debugging.

  **Memory and concurrency**
- heapless — allocation-free collections.
- critical-section — synchronization abstraction.
- portable-atomic — atomic operation support.
- RTIC — real-time concurrency framework.

  **Hardware ecosystems**
- Embassy — asynchronous embedded development.
- RISC-V Rust — RISC-V development.
- STM32 Rust — ARM MCU development.

Useful starting resources:

- [The Rust Programming Language](https://doc.rust-lang.org/book/?utm_source=chatgpt.com)
- [The Rust Reference](https://doc.rust-lang.org/reference/?utm_source=chatgpt.com)
- [The Embedded Rust Book](https://docs.rust-embedded.org/book/?utm_source=chatgpt.com)
- [embedded-hal repository](https://github.com/rust-embedded/embedded-hal?utm_source=chatgpt.com)
- [probe-rs documentation](https://probe.rs/?utm_source=chatgpt.com)
- [heapless documentation](https://docs.rs/heapless/?utm_source=chatgpt.com)
- [Embassy embedded framework](https://embassy.dev/?utm_source=chatgpt.com)
- [RTIC documentation](https://rtic.rs/?utm_source=chatgpt.com)

# **22. C and Rust: Choosing the Right Engineering Approach**

C and Rust are both valuable in embedded systems. A production engineering organization does not necessarily need to choose only one.

| Engineering requirement      | C                                | Rust                                        |
| ---------------------------- | -------------------------------- | ------------------------------------------- |
| Legacy MCU firmware          | Excellent ecosystem              | Possible through integration                |
| Vendor SDK support           | Often strongest                  | Depends on vendor and community             |
| Direct register manipulation | Excellent                        | Supported through unsafe abstractions       |
| Memory safety                | Requires discipline and analysis | Strong compile-time guarantees in safe code |
| Concurrency safety           | Requires manual discipline       | Stronger language-level protection          |
| Fixed-memory firmware        | Excellent                        | Excellent                                   |
| Hardware abstraction         | Structs and function interfaces  | Traits and ownership                        |
| C library integration        | Native                           | FFI                                         |
| Existing RTOS integration    | Mature                           | Platform-dependent                          |
| Type-safe state machines     | Possible                         | Strong language support                     |
| Ecosystem maturity           | Extensive                        | Growing                                     |
| High-assurance software      | Supported with rigorous controls | Potentially valuable with rigorous controls |

## **22.1 A practical mixed-language strategy**

For a complex device, one possible architecture is:

```
                  DEVICE APPLICATION
                           |
               +-----------+-----------+
               |                       |
               v                       v
         RUST APPLICATION         C LEGACY DRIVERS
               |                       |
               v                       v
         RUST SERVICES             VENDOR SDK
               |                       |
               +-----------+-----------+
                           |
                           v
                     HARDWARE LAYER
                           |
                           v
                        MCU / SoC
```

Rust can be introduced incrementally:

1. Start with a new application module.
2. Define explicit interfaces to existing C modules.
3. Establish stable data representations.
4. Isolate unsafe FFI.
5. Add host-based tests.
6. Validate the integration on hardware.
7. Expand Rust ownership into additional modules.

The important architectural principle is to make the boundaries explicit and testable.

# **23. Chapter 08 — Knowledge Check**

You should be able to explain the following concepts before proceeding.

1. What problems was Rust designed to address?
2. Why is Rust suitable for systems programming without a garbage collector?
3. What is ownership?
4. What is the difference between moving and copying a value?
5. What is borrowing?
6. Why does Rust restrict simultaneous mutable and immutable references?
7. What problem do lifetimes solve?
8. What does `'static` mean?
9. What is the role of traits and generics?
10. What is monomorphization?
11. What is a zero-cost abstraction?
12. What is the difference between `core`, `alloc`, and `std`?
13. Why are `no_std` and `no_main` relevant to firmware?
14. Why is a panic handler required in a typical bare-metal application?
15. What is the purpose of `unsafe`?
16. Why should unsafe code be encapsulated?
17. What is the difference between PAC, HAL, and BSP?
18. How does Rust manage peripheral ownership?
19. Why does DMA require special memory-ownership considerations?
20. Why is `volatile` not a complete synchronization mechanism?
21. How do critical sections and atomic operations differ?
22. How does Rust interoperate with C?
23. Why is `#[repr(C)]` important?
24. How do Cargo and `rustc` participate in cross-compilation?
25. Why does memory safety not guarantee real-time performance?
26. What are the trade-offs of static allocation and heap allocation?
27. How should panic and hardware-fault handling be designed?
28. How can Rust be introduced into an existing C firmware project?

# **Chapter 08 — Completion Criteria**

Chapter complete

The chapter establishes the following competencies:

- Rust systems-programming foundations.
- Ownership, borrowing, and lifetimes.
- Type safety and error handling.
- Traits, generics, and zero-cost abstractions.
- `no_std` and bare-metal execution.
- Static and dynamic memory management.
- Unsafe Rust and MMIO.
- PAC, HAL, and BSP architecture.
- Interrupts, critical sections, and atomics.
- DMA and memory coherency.
- C interoperability.
- Rust cross-compilation and embedded toolchains.
- Firmware testing, debugging, and performance analysis.
- Production-oriented Rust firmware architecture.

# **Volume II — Embedded Systems Engineering progress**

**Overall progress**

# **8 / 24**

8 completed

16 remaining

Completed chapters

1. Foundations and Intellectual Principles of Embedded Systems Engineering
2. Electrical and Electronic Engineering Foundations
3. Signals, Sensors, Actuators, and Data Acquisition
4. Digital Logic, Computer Architecture, and Processor Design
5. Microcontrollers, SoCs, Buses, and Peripheral Architectures
6. Memory Systems, Boot Processes, and Hardware Initialization
7. Embedded C and Low-Level Systems Programming
8. Embedded Rust, Memory Safety, and Hardware Abstraction

   Next

   **Chapter 09 — Firmware Architecture, Drivers, HALs, and Board Support Packages**

## **Next chapter preview**

Chapter 09 will examine the architecture of complete embedded firmware systems, moving beyond individual C and Rust language techniques.

Planned coverage:

1. Firmware architecture principles and design methodologies.
2. Hardware/software partitioning.
3. Layered architecture and modularity.
4. Device drivers and driver lifecycle.
5. Hardware abstraction layers.
6. Board Support Packages and hardware variants.
7. Peripheral ownership and resource management.
8. Clock, power, pin, and reset management.
9. Communication driver architecture.
10. Sensor, actuator, and storage drivers.
11. Configuration and device-tree concepts.
12. Driver testing and hardware simulation.
13. C/Rust interoperability at the architectural level.
14. Production firmware architecture and maintainability.
15. Integrated reference architecture for a complete embedded device.

The next chapter will bring together the hardware, memory, C, and Rust foundations to establish how a maintainable embedded firmware platform is actually structured.