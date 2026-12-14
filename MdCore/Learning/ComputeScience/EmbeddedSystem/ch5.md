# **Volume II — Embedded Systems Engineering**

# **Chapter 05 — Microcontrollers, SoCs, Buses, and Peripheral Architectures**

Stage II — Hardware and Low-Level Programming

Chapter 05

Comprehensive technical reference

15 major sections

## **5.1 — Introduction: The Microcontroller as an Integrated Computing System**

A microcontroller (MCU) is an integrated computing device designed to control electronic systems. It combines a processor core, memory, peripheral controllers, clock-generation circuitry, interrupt-management hardware, and internal communication infrastructure within a single integrated circuit.

Unlike a general-purpose computer, which typically relies on external components for most system functions, a microcontroller integrates the components necessary to execute control-oriented software and interact directly with the physical world.

A microcontroller is not simply a small CPU. It is an entire computing subsystem.

### **5.1.1 A conceptual MCU architecture**

```
                   MICROCONTROLLER
        +--------------------------------------+
        |                                      |
        |              CPU CORE                |
        |  +-------------------------------+   |
        |  | ALU                           |   |
        |  | Registers                     |   |
        |  | Control Unit                  |   |
        |  | Instruction Decoder           |   |
        |  | Pipeline / Execution Units     |   |
        |  +-------------------------------+   |
        |                  |                   |
        |           Internal Interconnect      |
        |                  |                   |
        |  +---------------+----------------+  |
        |  |               |                |  |
        |  v               v                v  |
        | Flash           SRAM          Peripherals
        |                  |                |
        |                  |       +--------+--------+
        |                  |       |        |        |
        |                 DMA     GPIO    Timers    ADC
        |                          |        |        |
        |                          v        v        v
        |                        Pins     PWM     Sensors
        |                                      |
        |  +--------------------------------+  |
        |  | UART | SPI | I2C | CAN | USB  |  |
        |  +--------------------------------+  |
        |                                      |
        |  +--------------------------------+  |
        |  | Clock | Reset | Power | NVIC   |  |
        |  +--------------------------------+  |
        +--------------------------------------+
                         |
                  Physical Pins
                         |
                 External Electronics
```

The processor executes instructions, but the peripheral hardware performs many operations independently of the CPU.

For example:

- A timer can count clock cycles without software repeatedly incrementing a variable.
- A UART can transmit a complete byte after software places it in a transmit register.
- A DMA controller can transfer sensor samples into memory without CPU intervention for every sample.
- An ADC can convert an analog voltage into a digital value.
- An interrupt controller can notify the processor when a peripheral requires attention.

This division of responsibility is fundamental to embedded-system efficiency.

### **5.1.2 The MCU as a collection of cooperating subsystems**

An MCU can be understood through five major subsystems:

| Subsystem            | Responsibility                                   |
| -------------------- | ------------------------------------------------ |
| Processing           | Execute instructions and control program flow    |
| Storage              | Store firmware, data, stack, and runtime state   |
| Timing               | Generate clocks, delays, capture events, and PWM |
| Communication        | Exchange information with external components    |
| Physical interaction | Read sensors and control electrical outputs      |

A sixth subsystem—system management—coordinates power, resets, interrupts, security, and device configuration.

## **5.2 — Microcontroller Internal Architecture**

### **5.2.1 CPU core**

The CPU core is the computational engine of an MCU.

Its responsibilities include:

1. Fetching instructions from memory.
2. Decoding instructions.
3. Performing arithmetic and logical operations.
4. Reading and writing registers.
5. Accessing memory and peripherals.
6. Managing branches and program execution.
7. Responding to interrupts and exceptions.

A simplified CPU execution cycle:

```
          +----------------+
          | Fetch          |
          | Instruction   |
          +-------+--------+
                  |
                  v
          +----------------+
          | Decode         |
          | Instruction   |
          +-------+--------+
                  |
                  v
          +----------------+
          | Execute        |
          | Operation      |
          +-------+--------+
                  |
                  v
          +----------------+
          | Memory Access  |
          | If Required    |
          +-------+--------+
                  |
                  v
          +----------------+
          | Write Back     |
          | Result         |
          +-------+--------+
                  |
                  v
             Next Instruction
```

Modern processors may overlap these stages through pipelining, execute multiple operations in parallel, or use more sophisticated instruction scheduling.

### **5.2.2 Arithmetic Logic Unit**

The Arithmetic Logic Unit (ALU) performs operations such as:

- Addition and subtraction.
- Bitwise AND, OR, XOR, and NOT.
- Comparisons.
- Shifts and rotations.
- Integer arithmetic.

Example:

```
uint32_t a = 20;
uint32_t b = 10;

uint32_t sum  = a + b;
uint32_t diff = a - b;
uint32_t mask = a & b;
uint32_t x    = a ^ b;
```

At the hardware level, these operations are implemented using logic circuits within the processor's execution units.

### **5.2.3 Registers**

Registers are small, high-speed storage locations located inside the processor.

Common register categories include:

| Register category         | Purpose                                                        |
| ------------------------- | -------------------------------------------------------------- |
| General-purpose registers | Hold operands and temporary values                             |
| Program Counter (PC)      | Identifies the next instruction                                |
| Stack Pointer (SP)        | Tracks the active stack                                        |
| Link Register (LR)        | Stores return-address information in architectures such as ARM |
| Status register           | Stores execution flags and processor state                     |
| Control registers         | Configure processor operation                                  |
| Special-purpose registers | Support architecture-specific functions                        |

Registers are substantially faster to access than external memory because they are physically integrated into the processor's execution architecture.

### **5.2.4 Control unit**

The control unit coordinates instruction execution.

It determines:

- Which instruction is being executed.
- Which registers are read.
- Which execution units are activated.
- Whether memory must be accessed.
- Whether execution continues sequentially or branches elsewhere.

### **5.2.5 Instruction set architecture**

An Instruction Set Architecture (ISA) defines the instructions and execution model visible to software.

It specifies:

- Instruction formats.
- Registers.
- Data types and sizes.
- Addressing modes.
- Memory-access behavior.
- Exception and interrupt behavior.
- Privilege and security mechanisms.

The ISA is the contract between software and the processor implementation.

Examples include:

- ARM architecture.
- RISC-V.
- AVR instruction set.
- Xtensa architectures.
- MIPS architectures.
- Renesas-specific processor architectures.

Two processors may implement the same ISA but have very different internal microarchitectures.

For example, two ARM Cortex-M processors can support the same general instruction architecture while differing in clock frequency, pipeline implementation, memory system, peripherals, and debugging features.

### **5.2.6 Harvard, von Neumann, and modified Harvard architectures**

These terms describe how instructions and data are accessed.

**von Neumann architecture**

Instructions and data share a common memory address space and typically a common access path.

```
       +---------+
       |   CPU   |
       +----+----+
            |
       +----+----+
       | Shared  |
       | Memory  |
       +---------+
       Instructions
       and Data
```

**Harvard architecture**

Instructions and data use separate memory spaces or access paths.

```
              +---------+
              |   CPU   |
              +----+----+
                   |
          +--------+--------+
          |                 |
          v                 v
    +-----------+     +-----------+
    | Program   |     | Data      |
    | Memory    |     | Memory    |
    +-----------+     +-----------+
```

**Modified Harvard architecture**

A common practical arrangement in modern MCUs: separate instruction and data paths at certain levels, while presenting a unified or partially unified address space to software.

Many Cortex-M systems use this kind of architecture.

The distinction matters when analyzing:

- Instruction-fetch performance.
- Data-memory access.
- Flash wait states.
- Memory buses.
- DMA access.
- Cache behavior.

## **5.3 — MCU vs MPU vs SoC**

These terms describe different degrees of integration and system organization.

### **5.3.1 Microcontroller Unit (MCU)**

An MCU usually integrates:

- CPU core.
- On-chip SRAM.
- Flash or other program memory.
- GPIO.
- Timers.
- Communication controllers.
- ADC and other peripherals.
- Clock and reset circuitry.

It is designed to run control-oriented firmware, frequently without a full operating system.

Examples:

- STM32
- ATmega328P
- ESP32
- RP2040

[Placa de Desenvolvimento ARM STM32 - STM32F103C6T6 - Smartcomp seu fornecedor confiável. Atendemos pessoa jurídica](https://images.openai.com/static-rsc-4/CBMXo0NhCrYNID3gZ-8U4cTpsJP-0D_8STs5zjvmMlzcsNh8g8ohy0SzKhU3Hj5_x7rI2pKlTQUPOMKPuouWSuf4biXbFyWjrZpB06jLC3JH4w1TQhfAMRXyZylRer1RDUC9f78oLfLsOLULoUAfg6I_UC_EIdf0BQCrrLwnAZw?purpose=inline)

[ATMEGA328P-PU by Microchip Technology | Microcontrollers - MCUs | Arrow.com](https://images.openai.com/static-rsc-4/3VOLgCDILZjgbcJRGKwUdPpDD7Wpg2zIe6moXfyL0E_0fybrgozkz7aVH_V7IoGOgiOswIeKo7YgLjH50itysKKHgHzk9RMLOg8JRZwHioIPlWhWYH2xyClvY0ofY9QqmNlQrh8Zgyl9eFYLErzSZJLzzZVnLX1QIJO68JOfYI8?purpose=inline)

[ESP32 WiFi + Bluetooth Ultra-faible consommation d’énergie 2.4GHz double cœur ESP-32](https://images.openai.com/static-rsc-4/7qQHF40saybO5CIc_NUesXvJ1hfrAb6ox9Srj5fqjIzvbu8NY5eNNt8SDsIbY1R60_LdLYfyufG56zQwrgMiOiZSFMvyB8Tvue2EKppCurKoOSP8iK9F8MwYc-tsj-YdxGyJR5uK4xkmubDEZrA714rhrgaCiDAjxu7uIKaSdSU?purpose=inline)

7

### **5.3.2 Microprocessor Unit (MPU)**

An MPU generally focuses on processing rather than integrating every system component.

A typical MPU-based design may require:

- External DRAM.
- External nonvolatile storage.
- Power-management IC.
- External peripheral controllers.
- Boot firmware.
- A more complex board-level power and clock architecture.

MPUs are commonly used in systems running Linux or other feature-rich operating systems.

### **5.3.3 System on Chip (SoC)**

A System on Chip integrates multiple computing and system components into one chip.

An SoC may contain:

- One or more CPU cores.
- GPU.
- DSP.
- Neural processing accelerator.
- Memory controllers.
- Security processors.
- Video and image processors.
- Network interfaces.
- High-speed peripheral controllers.

An SoC may be designed for embedded Linux, mobile devices, networking equipment, automotive systems, or edge AI.

[i.MX 93 Power Efficient Applications Processors - NXP Semiconductors | Mouser](https://images.openai.com/static-rsc-4/A0kEeTc9LwEgF2ytRpoQ0VxUOJxx9ABlJ7vfIoMXmQ6w_TscoTHYAVYcZlNUzVTz3iTiadSpc6eZ-qU_OAySDvvmdDqKH78r-xDl7W0lJt2RMclQEJSWqCX44La6m2VSLGunpYNL7226nNBx8RBh6PxLKY8QzxOvP9eQ_FzURaA?purpose=inline)

[Buy Raspberry Pi Compute Module 4 - 4GB + 16GB WiFi CM4 at the right price @ electrokit](https://images.openai.com/static-rsc-4/S9hLpQEyfDw3d5c4Fqgh3ic4LoV0pdc-9kaLoXS566fBvN9DBFaYYn8CHqgKsudro5Kn3CXttNicV4j05iSMCrKPEkn4qqxdMy7O67tBi0I-YYVuzKhLn9_RKklFK-K8NSMrKjA0534rbw7ACGKBNdSfpTyxb-P7YWFkxZQaHWY?purpose=inline)

[NVIDIA Jetson Orin NX 16GB - 900-13767-0000-001](https://images.openai.com/static-rsc-4/AjZzcN3iXXl4P1Hrq_8ehXg1fwC327ljUUsKsiZeXrg28b6NSHoqVTQPsduUrRHczaPaB5Wnu-SS23HnVPRaDxc7FfF7MpKISWVTXMmt2KERIE8hTwJo0ODSmPdqi-2Ldis0mcn1l1V8pi9LxBj2xuokzy6m17zitJ6dljTMRdQ?purpose=inline)

7

### **5.3.4 Comparison**

| Property               | MCU                | MPU                | SoC                         |
| ---------------------- | ------------------ | ------------------ | --------------------------- |
| CPU                    | Integrated         | Integrated         | Integrated                  |
| RAM                    | Usually on-chip    | Often external     | Varies                      |
| Program storage        | Usually integrated | Often external     | Varies                      |
| Peripheral integration | High               | Varies             | Very high                   |
| Power profile          | Often low          | Often higher       | Wide range                  |
| Typical software       | Bare-metal/RTOS    | Linux/OS           | RTOS/Linux/hybrid           |
| Board complexity       | Often low          | Often higher       | Varies                      |
| Primary role           | Control            | General processing | Integrated computing system |

These are architectural categories rather than rigid definitions. Modern devices increasingly blur the boundaries.

### **5.3.5 Choosing an architecture**

Consider a simple decision:

```
          What is the primary workload?
                       |
          +------------+------------+
          |                         |
     Deterministic              Complex OS,
     control and I/O             applications,
          |                      networking
          v                         |
         MCU                        v
                              MPU / Application SoC
                                      |
                           +----------+----------+
                           |                     |
                     External RAM          Integrated RAM
                     required?             sufficient?
                           |                     |
                           +----------+----------+
                                      |
                                  Select SoC
```

A device may also combine an MCU and MPU in one system, with each handling different workloads.

For example, an industrial gateway could use an application processor for Linux, networking, and management, alongside a dedicated MCU for deterministic motor control.

## **5.4 — CPU Cores and Processor Families**

### **5.4.1 ARM Cortex-M**

The ARM Cortex-M family is widely used in microcontrollers.

Its design focuses on:

- Low-power execution.
- Efficient interrupt handling.
- Embedded control workloads.
- Predictable processor behavior.
- Compact implementations.

Common families include:

| Core       | General characteristics                          |
| ---------- | ------------------------------------------------ |
| Cortex-M0  | Small, simple, low-cost                          |
| Cortex-M0+ | Improved low-power implementation                |
| Cortex-M3  | General-purpose 32-bit embedded processing       |
| Cortex-M4  | DSP-oriented extensions; optional floating point |
| Cortex-M7  | Higher-performance embedded processing           |
| Cortex-M23 | Armv8-M baseline and security extensions         |
| Cortex-M33 | Armv8-M mainline, optional TrustZone             |
| Cortex-M55 | Helium vector-processing extensions              |
| Cortex-M85 | Higher-performance Armv8.1-M implementation      |

Specific features depend on the exact core configuration and chip implementation.

### **5.4.2 RISC-V**

RISC-V is an open-standard instruction set architecture.

Its modular design allows implementations to select instruction-set extensions.

Common concepts include:

- RV32 and RV64 base architectures.
- Integer extensions.
- Multiplication and division.
- Atomic instructions.
- Floating-point extensions.
- Compressed instructions.
- Vector extensions.
- Privilege architecture.

RISC-V is used in microcontrollers, application processors, accelerators, and research systems.

### **5.4.3 Other processor families**

| Family | Typical application                                   |
| ------ | ----------------------------------------------------- |
| AVR    | Small microcontrollers and control devices            |
| PIC    | General-purpose embedded control                      |
| MSP430 | Low-power microcontrollers                            |
| Xtensa | Wireless and application-specific embedded processing |
| RL78   | Low-power embedded control                            |
| RX     | Industrial and general embedded processing            |

### **5.4.4 Processor selection criteria**

Do not select a CPU solely by its clock frequency.

Evaluate:

1. ISA and compiler support.
2. Performance per watt.
3. Interrupt latency.
4. Memory architecture.
5. DSP and floating-point capability.
6. Hardware security features.
7. Debugging support.
8. Peripheral availability.
9. Toolchain maturity.
10. Long-term component availability.

A 100 MHz MCU with suitable DMA, timers, and peripheral hardware may outperform a faster processor in a particular control workload.

## **5.5 — Clock Trees, Oscillators, PLLs, and Clock Configuration**

Clock signals establish the timing reference for digital hardware.

Without a clock source, synchronous digital circuits cannot perform their normal clocked operations.

### **5.5.1 Clock sources**

Common clock sources include:

| Source                 | Characteristics                         |
| ---------------------- | --------------------------------------- |
| Internal RC oscillator | Low cost, convenient, moderate accuracy |
| External crystal       | Good frequency stability                |
| Ceramic resonator      | Moderate accuracy and cost              |
| External clock input   | Driven by another circuit               |
| Low-speed oscillator   | Often used for RTC                      |
| High-speed oscillator  | Main processor and peripheral clocking  |

### **5.5.2 Clock frequency**

Clock frequency represents the number of clock cycles per second.

\\[ f=\frac{1}{T} \\]

Where:

- \\(f\\) is frequency in hertz.
- \\(T\\) is the clock period in seconds.

For a 100 MHz clock:

\\[ T=\frac{1}{100\times10^6}=10\text{ ns} \\]

A higher clock frequency can increase potential processing throughput, but it also increases dynamic switching power and may require more careful timing and power design.

### **5.5.3 Phase-Locked Loop (PLL)**

A PLL synthesizes a clock frequency from a reference source.

A simplified conceptual relationship is:

\\[ f\_{\text{out}}= f\_{\text{in}}\times\frac{N}{M\times P} \\]

Where \\(N\\), \\(M\\), and \\(P\\) represent multiplier and divider settings. Actual PLL implementations differ.

Example:

```
             8 MHz Crystal
                    |
                    v
              +-----------+
              |    PLL    |
              |           |
              | Multiply  |
              |  and      |
              | Divide    |
              +-----+-----+
                    |
                 96 MHz
                    |
             +------+------+
             |             |
             v             v
          CPU Clock     Peripheral
                         Clock Tree
```

The clock configuration may include:

- PLL input selection.
- Multiplication and division.
- CPU clock prescaler.
- Bus prescalers.
- Peripheral clock gates.
- Low-speed clock selection.

### **5.5.4 Clock tree architecture**

A microcontroller often distributes different clock frequencies to different subsystems.

```
              Oscillator
                   |
                   v
                  PLL
                   |
             System Clock
                   |
          +--------+--------+
          |        |        |
          v        v        v
        CPU      AHB      APB
                 Bus      Bus
                          |
                   +------+------+
                   |      |      |
                   v      v      v
                 UART   Timer   I2C
```

The exact clock-domain organization depends on the MCU.

A timer clock may differ from the CPU clock because of bus prescalers or peripheral-specific multipliers.

### **5.5.5 Clock gating**

Clock gating disables clock delivery to an unused peripheral.

Benefits:

- Reduces dynamic power.
- Reduces unnecessary switching.
- Allows peripheral-specific power management.

A typical firmware operation is:

```
enable_clock(GPIO_PORT_A);
configure_gpio();
```

The function name is illustrative; actual clock-control APIs vary by platform.

### **5.5.6 Clock configuration risks**

Incorrect clock configuration can cause:

- Invalid UART baud rates.
- Incorrect timer intervals.
- Incorrect PWM frequency.
- ADC clock violations.
- USB clock incompatibility.
- Processor overclocking.
- Flash access timing failures.
- Boot instability.

Always calculate derived peripheral frequencies from the actual clock tree, not simply the CPU's advertised frequency.

## **5.6 — Reset Architecture and Startup Sequencing**

A reset places the MCU into a defined initial state.

Reset is not merely restarting the application. It is a hardware and software initialization process.

### **5.6.1 Common reset sources**

| Reset type      | Trigger                                       |
| --------------- | --------------------------------------------- |
| Power-on reset  | Device power is applied                       |
| Brown-out reset | Supply voltage falls below a threshold        |
| External reset  | Reset pin is activated                        |
| Software reset  | Firmware requests reset                       |
| Watchdog reset  | Watchdog is not serviced correctly            |
| Low-power reset | Device-specific power-state event             |
| Lockup reset    | Some devices can reset after processor lockup |

Not all MCUs implement every reset source.

### **5.6.2 Reset sequence**

A simplified startup sequence:

```
        Power Applied
              |
              v
       Power Stabilization
              |
              v
         Reset Asserted
              |
              v
        Reset Released
              |
              v
       Initial CPU State
              |
              v
       Read Vector Table
              |
              v
       Execute Reset Handler
              |
              v
      Initialize .data/.bss
              |
              v
       Initialize Hardware
              |
              v
       Initialize Runtime
              |
              v
          main()
```

On a Cortex-M device, the initial vector table commonly provides the initial stack pointer and reset-handler address.

The exact startup behavior is architecture-specific.

### **5.6.3 Startup code**

Startup code prepares the C runtime environment.

Typical responsibilities:

- Initialize the stack.
- Copy initialized variables from Flash to RAM.
- Clear zero-initialized variables.
- Configure memory regions when required.
- Initialize processor-specific features.
- Call the application entry point.

Example:

```
int main(void)
{
    system_clock_init();
    gpio_init();
    uart_init();

    while (1)
    {
        application_task();
    }
}
```

The code before `main()` is equally important. It is generally provided by startup assembly, runtime libraries, linker scripts, and platform initialization code.

### **5.6.4 Bootloader versus application**

A bootloader executes before the main application and can provide:

- Firmware update support.
- Image verification.
- Recovery mechanisms.
- Device provisioning.
- Firmware rollback.
- Secure boot verification.

```
        Reset
          |
          v
     Boot ROM / Bootloader
          |
          v
     Validate Application
          |
     +----+----+
     |         |
   Valid     Invalid
     |         |
     v         v
  Execute    Recovery
  Firmware   / Update
```

For security-sensitive systems, firmware authenticity and integrity should be verified before execution.

## **5.7 — GPIO Architecture and Electrical Configuration**

General-Purpose Input/Output (GPIO) pins allow the MCU to interact with external circuits.

A GPIO pin may operate as:

- Digital input.
- Digital output.
- Alternate-function pin.
- Analog input.
- Special-purpose pin.

### **5.7.1 GPIO internal structure**

A conceptual GPIO architecture:

```
             Internal MCU Bus
                    |
                    v
            GPIO Register Block
                    |
          +---------+---------+
          |                   |
          v                   v
      Output Register     Input Register
          |                   ^
          v                   |
      Output Driver        Input Buffer
          |                   |
          +---------+---------+
                    |
                 GPIO Pin
                    |
              External Circuit
```

Actual implementations may include additional multiplexers, protection structures, pull resistors, analog switches, and configuration registers.

### **5.7.2 GPIO modes**

| Mode               | Description                             |
| ------------------ | --------------------------------------- |
| Input floating     | Input without an internal pull resistor |
| Input pull-up      | Internal resistor biases pin high       |
| Input pull-down    | Internal resistor biases pin low        |
| Push-pull output   | Drives both logic high and low          |
| Open-drain output  | Drives low or releases the line         |
| Alternate function | Connects pin to a peripheral            |
| Analog mode        | Connects pin to analog circuitry        |

### **5.7.3 Push-pull output**

A push-pull output actively drives both logic levels.

```
          VDD
           |
        High-side
         Driver
           |
           +-------- GPIO PIN
           |
        Low-side
         Driver
           |
          GND
```

When configured high, the upper driver sources current.

When configured low, the lower driver sinks current.

### **5.7.4 Open-drain output**

An open-drain output can pull a line low but does not actively drive it high.

```
              VDD
               |
            Pull-up
           Resistor
               |
               +-------- Shared Line
               |
             Drain
               |
          MOSFET Switch
               |
             Source
               |
              GND
```

When the transistor is off, the pull-up resistor raises the line.

When the transistor is on, the line is pulled low.

Open-drain signaling is fundamental to I²C.

### **5.7.5 GPIO alternate functions**

A physical pin can be assigned to a peripheral.

For example:

```
                 Physical Pin
                      |
                Pin Multiplexer
                      |
        +-------------+-------------+
        |             |             |
        v             v             v
       GPIO          UART          SPI
```

A pin may support multiple alternate functions, but only one selected configuration is active at a time, subject to the MCU's pin-multiplexing architecture.

### **5.7.6 Electrical limitations**

GPIO configuration must respect:

- Maximum input voltage.
- Output current limits.
- Total port current.
- Total device current.
- Input leakage.
- Output drive strength.
- Rise and fall times.
- Logic thresholds.
- Absolute maximum ratings.

A 3.3 V GPIO must not automatically be assumed to tolerate 5 V.

Some MCUs have 5 V-tolerant pins, but tolerance depends on the exact pin, operating mode, and datasheet conditions.

### **5.7.7 Practical GPIO example**

```
#define LED_PIN 5

void led_init(void)
{
    gpio_enable_clock();

    gpio_configure_output(
        LED_PIN,
        GPIO_PUSH_PULL
    );
}

void led_on(void)
{
    gpio_write(LED_PIN, 1);
}

void led_off(void)
{
    gpio_write(LED_PIN, 0);
}
```

This is platform-independent illustrative pseudocode. Production code should use the MCU's supported hardware abstraction or register definitions.

## **5.8 — Timers, Counters, Input Capture, Output Compare, and PWM**

Timers are among the most important MCU peripherals.

They allow hardware to measure and generate time-based events without requiring continuous CPU execution.

### **5.8.1 Timer architecture**

A basic timer contains:

- Clock input.
- Prescaler.
- Counter.
- Auto-reload register.
- Compare registers.
- Capture registers.
- Event-generation logic.

```
       Peripheral Clock
              |
              v
          Prescaler
              |
              v
         Counter (CNT)
              |
       +------+------+
       |             |
       v             v
  Compare Unit   Overflow
       |             |
       v             v
    Output       Interrupt /
    Event        DMA Request
```

### **5.8.2 Prescaler**

A prescaler divides the incoming clock frequency.

\\[ f\_{\text{counter}}= \frac{f\_{\text{timer}}}{PSC+1} \\]

Where:

- \\(f\_{\text{timer}}\\) is the input timer clock.
- \\(PSC\\) is the prescaler register value.

Suppose:

- Timer clock = 72 MHz.
- Prescaler = 71.

Then:

\\[ f\_{\text{counter}}=\frac{72\\,000\\,000}{72} =1\\,000\\,000\text{ Hz} \\]

Each counter increment represents one microsecond.

### **5.8.3 Auto-reload and overflow**

A counter increments until it reaches its configured limit.

For a simple up-counter:

\\[ T\_{\text{period}}= \frac{(PSC+1)(ARR+1)}{f\_{\text{timer}}} \\]

Where \\(ARR\\) is the auto-reload value.

If:

- Timer clock = 72 MHz.
- Prescaler = 71.
- Auto-reload = 999.

Then:

\\[ T\_{\text{period}}= \frac{72\times1000}{72\\,000\\,000} =1\text{ ms} \\]

The timer can generate an interrupt every millisecond.

### **5.8.4 Input capture**

Input capture records the timer count when an external signal changes state.

Applications:

- Frequency measurement.
- Pulse-width measurement.
- Speed measurement.
- Ultrasonic distance measurement.
- Encoder signal measurement.

```
External Signal

       +-------+       +-------+
       |       |       |       |
_______|       |_______|       |_______

       ^               ^
       |               |
   Capture 1       Capture 2
```

The time difference between captures can be used to determine pulse duration.

### **5.8.5 Output compare**

Output compare activates an output or produces an event when the counter matches a configured value.

Applications include:

- Periodic event generation.
- Waveform generation.
- Precise output timing.
- Triggering ADC conversions.

### **5.8.6 Pulse Width Modulation**

PWM controls the proportion of time a digital output remains high.

\\[ D=\frac{T\_{\text{ON}}}{T\_{\text{PERIOD}}} \\]

Where \\(D\\) is the duty cycle.

In percentage form:

\\[ D\_{\\%}= \frac{T\_{\text{ON}}}{T\_{\text{PERIOD}}}\times100 \\]

```
25% Duty Cycle

HIGH  +--+          +--+
      |  |          |  |
LOW --+  +----------+  +----------

50% Duty Cycle

HIGH  +------+      +------+
      |      |      |      |
LOW --+      +------+      +------

75% Duty Cycle

HIGH  +----------+  +----------+
      |          |  |          |
LOW --+          +--+          +--
```

PWM is used for:

- LED brightness.
- Motor speed control.
- Fan control.
- Switching power converters.
- Servo control.
- Audio generation.

PWM frequency and duty-cycle resolution are determined by timer configuration.

### **5.8.7 Timer resolution**

For a timer with an \\(n\\)-bit counter:

\\[ N\_{\text{states}}=2^n \\]

An 8-bit timer has 256 possible count values.

A 16-bit timer has 65,536 possible count values.

A larger counter allows longer periods or finer resolution, depending on the clock and configuration.

## **5.9 — ADC, DAC, Comparators, and Analog Peripherals**

Embedded systems frequently need to interact with analog physical signals.

The MCU therefore includes analog peripherals to convert, compare, condition, or generate electrical signals.

### **5.9.1 Analog-to-Digital Converter**

An ADC converts an analog input voltage into a digital value.

```
        Analog Sensor
              |
              v
        Signal Conditioning
              |
              v
             ADC
              |
              v
        Digital Sample
              |
              v
          MCU Software
```

For an ideal \\(N\\)-bit ADC:

\\[ \text{Number of levels}=2^N \\]

The approximate voltage represented by a code is:

\\[ V\_{\text{IN}}\approx \frac{\text{ADC Code}}{2^N-1} \times V\_{\text{REF}} \\]

Example:

For a 12-bit ADC with a 3.3 V reference:

\\[ 2^{12}=4096 \\]

\\[ \text{LSB}=\frac{3.3}{4096} \approx0.806\text{ mV} \\]

This is the nominal ideal quantization step.

### **5.9.2 ADC sample-and-hold**

An ADC typically samples the input voltage and holds it stable during conversion.

```
          Analog Input
                |
                v
          Sampling Switch
                |
                v
          Hold Capacitor
                |
                v
          ADC Conversion
                |
                v
          Digital Result
```

The source impedance must be compatible with the ADC's acquisition time and input capacitance.

A high-impedance sensor may require:

- A buffer amplifier.
- Longer sampling time.
- An external capacitor.
- Signal conditioning.

### **5.9.3 ADC performance parameters**

Important characteristics include:

| Parameter         | Meaning                      |
| ----------------- | ---------------------------- |
| Resolution        | Number of output bits        |
| Reference voltage | Voltage scale for conversion |
| Sampling rate     | Samples per second           |
| INL               | Integral nonlinearity        |
| DNL               | Differential nonlinearity    |
| Offset error      | Deviation at the lower end   |
| Gain error        | Scale deviation              |
| ENOB              | Effective number of bits     |
| Input impedance   | Loading behavior             |
| Acquisition time  | Time allowed for sampling    |

Nominal bit depth does not guarantee equivalent measurement accuracy.

### **5.9.4 Digital-to-Analog Converter**

A DAC converts a digital value into an analog voltage or current.

```
         Digital Value
               |
               v
              DAC
               |
               v
         Analog Output
               |
         Filter / Buffer
               |
               v
          External Circuit
```

Applications:

- Audio generation.
- Analog control signals.
- Waveform generation.
- Reference voltage generation.
- Instrumentation.

Some MCUs do not include a true DAC. PWM with a low-pass filter can sometimes approximate an analog output.

### **5.9.5 Analog comparator**

An analog comparator compares two voltages.

Its output indicates which input is greater.

```
       Voltage A --------+
                         |
                         v
                    +---------+
       Voltage B -->|Comparator|---- Digital Output
                    +---------+
```

Applications:

- Overvoltage detection.
- Undervoltage detection.
- Threshold-based sensing.
- Zero-crossing detection.
- Protection circuits.

Comparators can often react faster than software-controlled ADC sampling for threshold-detection tasks.

### **5.9.6 Other analog peripherals**

Depending on the MCU, analog subsystems may include:

- Operational amplifiers.
- Programmable gain amplifiers.
- Voltage references.
- Temperature sensors.
- Touch-sensing controllers.
- Analog watchdogs.
- Digital filtering support.

## **5.10 — Communication Controllers and Peripheral Interfaces**

Communication peripherals allow an MCU to exchange data with other chips, sensors, computers, and networks.

The peripheral controller implements much of the electrical and protocol-level behavior in hardware.

### **5.10.1 UART**

Universal Asynchronous Receiver/Transmitter is a serial communication peripheral.

UART commonly uses:

- TX: transmit.
- RX: receive.
- Optional RTS/CTS hardware flow control.

```
 MCU A                  MCU B
+------+               +------+
|  TX  |-------------->|  RX  |
|  RX  |<--------------|  TX  |
| GND  |---------------| GND  |
+------+               +------+
```

UART is asynchronous, meaning there is no shared clock signal between the endpoints.

Both devices must agree on:

- Baud rate.
- Data bits.
- Parity.
- Stop bits.
- Electrical signaling.

A typical configuration is 115200 baud, 8 data bits, no parity, and one stop bit.

UART logic-level signals are not automatically compatible with RS-232 voltage levels. RS-232 requires appropriate line-driver hardware.

### **5.10.2 SPI**

Serial Peripheral Interface is a synchronous serial bus.

Typical signals:

- SCLK: serial clock.
- MOSI: controller-to-peripheral data.
- MISO: peripheral-to-controller data.
- CS/SS: chip select.

```
               MCU
          +------------+
          |            |
          | SCLK       |----------+
          | MOSI       |-------+  |
          | MISO       |<----+ |  |
          |            |     | |  |
          +------------+     | |  |
                             | |  |
                 +-----------+ |  |
                 |             |  |
              +------+      +------+
              | SPI  |      | SPI  |
              | Dev1 |      | Dev2 |
              +------+      +------+
```

SPI is commonly used for:

- Displays.
- Flash memory.
- Sensors.
- ADCs.
- Radio modules.

Important configuration properties:

- Clock polarity (CPOL).
- Clock phase (CPHA).
- Clock frequency.
- Bit order.
- Chip-select behavior.

SPI is generally faster and simpler than I²C in many short-distance board-level applications, but it uses more signal lines.

### **5.10.3 I²C**

Inter-Integrated Circuit is a synchronous, two-wire serial bus.

Its primary signals are:

- SDA: serial data.
- SCL: serial clock.

```
              VDD
               |
          +----+----+
          |         |
        Pull-up   Pull-up
          |         |
          |         |
         SDA       SCL
          |         |
     +----+---------+----+
     |         |         |
     v         v         v
   MCU      Sensor A   Sensor B
```

Devices typically use addressing to identify the intended target.

Common concepts:

- START condition.
- Address transmission.
- Read/write bit.
- ACK/NACK.
- Data bytes.
- STOP condition.
- Clock stretching.
- Arbitration.

I²C uses open-drain signaling with pull-up resistors.

Its maximum reliable bus speed depends on the supported mode, capacitance, pull-up resistance, voltage, and device limitations.

### **5.10.4 CAN**

Controller Area Network is a robust multi-node communication protocol widely used in automotive and industrial systems.

Typical CAN features:

- Message-oriented communication.
- Identifier-based arbitration.
- Error detection.
- Automatic retransmission in many error conditions.
- Fault confinement.
- Multi-node bus operation.

```
        +---------+
        |  MCU A  |
        +----+----+
             |
          CAN Transceiver
             |
             +======================+
             | CAN_H / CAN_L        |
             +======================+
                    |          |
              +-----+--+   +---+-----+
              | Node B |   | Node C  |
              +--------+   +---------+
```

The CAN controller and physical-layer transceiver are distinct components.

The controller handles protocol functions; the transceiver connects logic signals to the differential bus.

CAN FD extends the original CAN format to support larger data payloads and faster data-phase signaling.

### **5.10.5 USB**

USB supports device-to-host and host-to-device communication, with multiple device classes and transfer types.

MCUs may implement:

- USB device controllers.
- USB host controllers.
- USB OTG capabilities.
- USB Full-Speed.
- USB High-Speed, sometimes requiring an external PHY.

USB system design involves more than connecting data pins. It requires correct electrical signaling, descriptors, endpoint management, power behavior, and protocol compliance.

### **5.10.6 Ethernet**

Ethernet enables wired network communication.

An MCU or embedded SoC may include an Ethernet MAC.

A MAC generally needs an external PHY unless the chip integrates both.

```
           MCU / SoC
        +-------------+
        | Ethernet MAC|
        +------+------+
               |
             MII/RMII
               |
        +------+------+
        | Ethernet PHY|
        +------+------+
               |
          Magnetics
               |
          RJ45 Connector
               |
            Ethernet
```

The MAC handles frame-level communication, while the PHY handles physical-layer signaling.

Some chips integrate the PHY, reducing external component requirements.

### **5.10.7 Interface comparison**

| Interface | Clocking                       | Typical topology      | Common use                 |
| --------- | ------------------------------ | --------------------- | -------------------------- |
| UART      | Asynchronous                   | Point-to-point        | Debug, modules             |
| SPI       | Synchronous                    | Controller/peripheral | Displays, memory           |
| I²C       | Synchronous                    | Shared bus            | Sensors, configuration ICs |
| CAN       | Synchronous physical signaling | Multi-node bus        | Automotive, industrial     |
| USB       | Host-controlled protocol       | Host/device           | Peripherals, updates       |
| Ethernet  | Network clocking               | Network topology      | IP networking              |

The correct interface depends on speed, topology, distance, noise immunity, power, cost, and protocol requirements.

## **5.11 — DMA Controllers and Peripheral Data Movement**

Direct Memory Access (DMA) allows hardware to transfer data between memory and peripherals with reduced CPU involvement.

Without DMA, the CPU may need to handle each transfer through polling or interrupts.

With DMA, the CPU configures the transfer and the DMA controller performs much of the movement.

### **5.11.1 DMA architecture**

```
               CPU
                |
         Configure Transfer
                |
                v
           DMA Controller
                |
         +------+------+
         |             |
         v             v
      Memory        Peripheral
         ^             |
         |             |
         +-------------+
          Data Movement
```

Common DMA transfer directions:

- Peripheral to memory.
- Memory to peripheral.
- Memory to memory.

### **5.11.2 Example: ADC with DMA**

Imagine an ADC sampling a sensor at a fixed rate.

Without DMA:

```
ADC Conversion
      |
      v
Interrupt CPU
      |
      v
Read ADC Register
      |
      v
Store Sample
      |
      v
Return from ISR
```

With DMA:

```
ADC Conversion
      |
      v
DMA Request
      |
      v
DMA Copies Sample
      |
      v
Memory Buffer
      |
      v
Buffer Complete Interrupt
      |
      v
CPU Processes Batch
```

The CPU processes a batch of samples instead of handling each conversion individually.

### **5.11.3 DMA configuration parameters**

Typical DMA configuration includes:

- Source address.
- Destination address.
- Transfer direction.
- Transfer length.
- Data width.
- Source increment.
- Destination increment.
- Priority.
- Circular mode.
- Burst configuration.
- Interrupt events.

### **5.11.4 Circular DMA**

Circular mode allows the DMA controller to reuse a buffer repeatedly.

```
             Buffer
       +-------------------+
       | 0 | 1 | 2 | 3 | 4 |
       +-------------------+
         ^             ^
         |             |
      Half-transfer   Complete
         Event          Event

        DMA wraps around
        to the beginning
```

This is useful for:

- Continuous ADC sampling.
- UART reception.
- Audio streams.
- Sensor acquisition.
- Continuous communication.

### **5.11.5 DMA and cache coherency**

On MCUs with data caches, DMA introduces an important complication.

The CPU cache and main memory may contain different versions of data.

Potential problems:

- CPU reads stale data after DMA writes memory.
- DMA reads old memory after CPU modifies cached data.
- Buffer ownership becomes unclear.

Solutions may involve:

- Cache clean operations before DMA reads CPU-produced data.
- Cache invalidate operations before CPU reads DMA-produced data.
- Non-cacheable memory regions.
- Memory barriers.
- DMA-capable memory placement.

The correct approach depends on the architecture and memory system.

### **5.11.6 When DMA is beneficial**

DMA is particularly valuable when:

- Data transfer is frequent.
- Data rates are high.
- CPU utilization must be reduced.
- Timing must be more consistent.
- A peripheral supports hardware request generation.

DMA is not always necessary for very small or infrequent transfers. Configuration complexity and buffer management should be justified by the workload.

## **5.12 — Interrupt Controllers and Peripheral Interrupt Architecture**

An interrupt is a mechanism by which hardware requests processor attention.

Interrupts allow the CPU to respond to events without continuously polling peripheral status registers.

### **5.12.1 Interrupt architecture**

```
        Peripheral Event
               |
               v
        Peripheral Status
               |
               v
        Interrupt Request
               |
               v
        Interrupt Controller
               |
               v
             CPU
               |
               v
       Interrupt Service
          Routine (ISR)
               |
               v
        Return to Program
```

### **5.12.2 Interrupt sources**

Common interrupt sources include:

- Timer overflow.
- GPIO edge detection.
- UART receive.
- SPI completion.
- DMA completion.
- ADC conversion completion.
- Communication errors.
- Watchdog events.

### **5.12.3 Interrupt priority**

Some interrupt controllers support configurable priorities.

Higher-priority interrupts may preempt lower-priority interrupts, depending on the architecture and current execution state.

For ARM Cortex-M devices, the Nested Vectored Interrupt Controller (NVIC) manages interrupt prioritization and exception entry.

### **5.12.4 Interrupt Service Routine**

An ISR is the code executed in response to an interrupt.

Example:

```
volatile uint8_t button_event = 0;

void GPIO_IRQHandler(void)
{
    if (gpio_interrupt_pending(BUTTON_PIN))
    {
        gpio_clear_interrupt(BUTTON_PIN);
        button_event = 1;
    }
}

int main(void)
{
    gpio_interrupt_init(BUTTON_PIN);

    while (1)
    {
        if (button_event)
        {
            button_event = 0;
            process_button_event();
        }
    }
}
```

This example demonstrates a common pattern: the ISR records an event, and the main execution context performs the heavier work.

### **5.12.5 ISR design principles**

An ISR should generally:

- Execute quickly.
- Acknowledge or clear the interrupt source.
- Avoid blocking operations.
- Avoid long loops.
- Avoid unbounded waits.
- Avoid complex logging.
- Minimize shared-state modifications.
- Defer lengthy processing to a task or main loop.

### **5.12.6 Shared data and concurrency**

Interrupts introduce concurrency even in systems without an RTOS.

Consider:

```
volatile uint32_t sample_count = 0;

void TIMER_IRQHandler(void)
{
    sample_count++;
}
```

`volatile` tells the compiler that accesses have externally observable behavior and should not be optimized away in the ordinary way.

However, `volatile` does not guarantee:

- Atomicity.
- Mutual exclusion.
- Thread safety.
- Memory ordering.
- Safe multi-variable updates.

If the variable is accessed concurrently by an ISR and the main program, the appropriate synchronization mechanism must be chosen for the architecture and compiler.

### **5.12.7 Interrupt latency**

Interrupt latency is the time between an interrupt event and the beginning of its handler.

It depends on:

- Current CPU execution state.
- Interrupt masking.
- Higher-priority interrupts.
- Processor exception-entry behavior.
- Memory wait states.
- Bus contention.
- Cache state.
- Software overhead.

Real-time systems must consider worst-case interrupt latency, not only typical latency.

## **5.13 — On-Chip Buses and Interconnects**

An MCU contains multiple components that must exchange instructions, data, addresses, and control signals.

The internal interconnect provides this communication.

### **5.13.1 Bus fundamentals**

A traditional bus contains three conceptual signal groups:

| Signal group | Function                         |
| ------------ | -------------------------------- |
| Address      | Identifies the target location   |
| Data         | Carries information              |
| Control      | Defines the transaction behavior |

Modern interconnects can be significantly more complex than a simple shared bus.

They may use bridges, crossbars, separate channels, arbitration, multiple masters, and multiple slaves.

### **5.13.2 Bus architecture**

```
                 CPU
                  |
                  |
             System Bus
                  |
          +-------+-------+
          |       |       |
          v       v       v
        SRAM    Flash   Peripheral
                          Bus
                            |
                +-----------+-----------+
                |           |           |
                v           v           v
              GPIO        UART        Timer
```

### **5.13.3 Bus masters and slaves**

A bus master initiates a transaction.

Examples:

- CPU.
- DMA controller.
- Other bus-capable hardware engines.

A bus slave responds to transactions.

Examples:

- SRAM.
- Flash controller.
- GPIO register block.
- UART register block.
- Timer register block.

The exact terminology and protocol behavior depend on the interconnect standard.

### **5.13.4 AMBA architecture**

ARM's Advanced Microcontroller Bus Architecture (AMBA) is widely used in ARM-based embedded systems.

Important protocols include:

| Protocol  | General role                                        |
| --------- | --------------------------------------------------- |
| APB       | Simple, low-complexity peripheral access            |
| AHB       | Higher-performance system bus                       |
| AHB-Lite  | Simplified AHB architecture                         |
| AXI       | High-performance, channel-based interconnect        |
| AXI-Lite  | Simplified memory-mapped control access             |
| AHB5/APB4 | Later protocol generations with additional features |

A common architecture:

```
                   CPU
                    |
                   AXI
                    |
             +------+------+
             |             |
             v             v
            SRAM         AHB Bridge
                            |
                           AHB
                            |
                      +-----+-----+
                      |           |
                      v           v
                    DMA        APB Bridge
                                  |
                                 APB
                                  |
                       +----------+----------+
                       |          |          |
                       v          v          v
                     GPIO       UART       Timer
```

A low-speed peripheral may be accessed through APB while higher-bandwidth components use a more capable interconnect.

### **5.13.5 Bus arbitration**

When multiple bus masters request access to shared resources, arbitration determines who receives access.

For example, CPU and DMA may compete for SRAM or a memory bus.

Arbitration affects:

- Memory access latency.
- Throughput.
- CPU performance.
- DMA performance.
- Real-time predictability.

A design that relies on tight timing should consider worst-case bus contention.

### **5.13.6 Memory and peripheral bridges**

Bridges connect components operating on different bus protocols or clock domains.

A bridge may perform:

- Protocol conversion.
- Address translation.
- Clock-domain crossing.
- Access-width adaptation.
- Transaction buffering.

This explains why a peripheral register access may take more than one processor cycle.

## **5.14 — Peripheral Register Maps and Memory-Mapped I/O**

Peripheral registers are control and status locations exposed to software.

The CPU interacts with them using defined addresses.

This is commonly known as Memory-Mapped I/O (MMIO).

### **5.14.1 What is a peripheral register?**

A GPIO peripheral might expose registers such as:

| Register | Purpose                                               |
| -------- | ----------------------------------------------------- |
| MODER    | Configure pin modes                                   |
| OTYPER   | Configure output type                                 |
| OSPEEDR  | Configure output speed                                |
| PUPDR    | Configure pull resistors                              |
| IDR      | Read input state                                      |
| ODR      | Read or write output state                            |
| BSRR     | Set/reset output bits atomically on supported devices |

The actual names and behavior vary across MCU families.

### **5.14.2 Memory map**

A memory map divides the processor's address space into defined regions.

```
        Address Space
       +------------------+
       | Boot ROM         |
       +------------------+
       | Flash            |
       +------------------+
       | SRAM             |
       +------------------+
       | Peripheral Space |
       |                  |
       | GPIO             |
       | UART             |
       | SPI              |
       | Timer            |
       | ADC              |
       +------------------+
       | System Control   |
       +------------------+
```

A peripheral may be mapped to an address range reserved for its register block.

### **5.14.3 Register access in C**

A simplified example:

```
#include <stdint.h>

#define GPIO_BASE       0x40020000UL
#define GPIO_MODE_REG   (*(volatile uint32_t *)(GPIO_BASE + 0x00))
#define GPIO_OUT_REG    (*(volatile uint32_t *)(GPIO_BASE + 0x14))

void configure_pin(void)
{
    GPIO_MODE_REG |= (1U << 10);
}

void set_pin(void)
{
    GPIO_OUT_REG |= (1U << 5);
}
```

This is illustrative only. The addresses, register offsets, access width, bit positions, and required initialization must be obtained from the exact MCU documentation.

### **5.14.4 Why volatile matters**

Peripheral registers can change independently of the program.

For example:

- Hardware may update a status register.
- A UART may receive a new byte.
- An ADC may complete a conversion.
- A timer may update its counter.

Without appropriate volatile semantics, the compiler might cache or eliminate accesses in ways that are incompatible with MMIO behavior.

However, `volatile` does not provide all the synchronization or ordering guarantees required by every architecture.

### **5.14.5 Register access patterns**

Common operations include:

**Set a bit**

```
REG |= (1U << BIT);
```

**Clear a bit**

```
REG &= ~(1U << BIT);
```

**Toggle a bit**

```
REG ^= (1U << BIT);
```

**Replace a field**

```
REG = (REG & ~FIELD_MASK) | FIELD_VALUE;
```

These read-modify-write operations are not always safe.

Potential hazards include:

- Concurrent ISR modification.
- Hardware-updated fields.
- Write-one-to-clear status registers.
- Reserved bits.
- Atomicity limitations.
- Register-specific write semantics.

For example, a write-one-to-clear register may require writing a `1` to clear a status bit. Applying a conventional read-modify-write operation can unintentionally clear other pending flags.

Always understand the register's access semantics.

### **5.14.6 Bit-band and atomic operations**

Some processor architectures provide mechanisms for atomic bit manipulation.

Depending on the MCU, these may include:

- Dedicated set/reset registers.
- Bit-band alias regions.
- Atomic instruction extensions.
- Peripheral-specific atomic operations.

For example, a dedicated set/reset register can allow a GPIO pin to be changed without reading and rewriting the entire output register.

## **5.15 — Reference Manuals, Datasheets, Errata, and Hardware Abstraction**

The most important skill in low-level embedded engineering is learning how to extract reliable implementation details from manufacturer documentation.

A product-page summary is not enough to design reliable firmware.

### **5.15.1 Documentation hierarchy**

| Document              | Primary purpose                                 |
| --------------------- | ----------------------------------------------- |
| Datasheet             | Electrical and device-level specifications      |
| Reference manual      | Internal architecture and peripheral behavior   |
| Programming manual    | Processor architecture and instruction behavior |
| Errata sheet          | Known silicon defects and workarounds           |
| Application note      | Recommended implementation guidance             |
| Board schematic       | Actual board-level connections                  |
| User manual           | Development board usage                         |
| Package documentation | Pinout and package constraints                  |

### **5.15.2 Datasheet**

A datasheet commonly provides:

- Device variants.
- Pin assignments.
- Electrical characteristics.
- Supply voltage range.
- Operating temperature.
- Memory capacity.
- Peripheral availability.
- Package information.
- Clock limits.
- Absolute maximum ratings.

It is the primary source for determining whether a device can safely operate in a particular electrical environment.

### **5.15.3 Reference manual**

The reference manual explains how to use the MCU's internal hardware.

Typical contents:

- Clock configuration.
- Reset and power control.
- GPIO.
- Timers.
- ADC.
- DMA.
- Communication peripherals.
- Interrupt configuration.
- Memory maps.
- Register descriptions.

For register-level programming, the reference manual is essential.

### **5.15.4 Errata**

Silicon errata documents known hardware defects.

A peripheral may behave differently from the intended specification under particular conditions.

Examples of errata categories:

- Unexpected interrupt behavior.
- DMA transfer limitations.
- ADC accuracy problems.
- Clock startup failures.
- USB communication defects.
- Flash programming restrictions.

A production firmware release should be checked against the errata for the exact silicon revision.

### **5.15.5 Hardware abstraction layer**

A Hardware Abstraction Layer (HAL) provides higher-level functions for accessing hardware.

Example:

```
gpio_write(LED_PIN, 1);
```

Instead of:

```
*(volatile uint32_t *)GPIO_REGISTER = VALUE;
```

Benefits:

- Improved portability.
- Easier maintenance.
- Reduced register-level complexity.
- Consistent APIs.
- Better separation of application and hardware code.

Limitations:

- Additional abstraction overhead.
- Possible performance constraints.
- Reduced visibility into peripheral behavior.
- Vendor-specific dependencies.
- Inconsistent abstraction quality.

### **5.15.6 Abstraction hierarchy**

```
          Application Logic
                 |
                 v
          Peripheral Service
                 |
                 v
          Hardware Abstraction
                 |
                 v
             Device Driver
                 |
                 v
          Peripheral Registers
                 |
                 v
          Internal Interconnect
                 |
                 v
             Physical MCU
```

The correct abstraction level depends on the system's reliability, performance, portability, and maintainability requirements.

### **5.15.7 CMSIS**

The Common Microcontroller Software Interface Standard (CMSIS) provides standardized interfaces and definitions for ARM Cortex-based microcontrollers.

Important components include:

- CMSIS-Core.
- CMSIS-Device.
- CMSIS-DSP.
- CMSIS-RTOS2.
- CMSIS-NN.
- CMSIS-Driver.

CMSIS is particularly useful when working across multiple Cortex-M device families.

## **5.16 — Practical MCU Selection and Architecture Analysis**

Selecting an MCU is a system-engineering decision.

The cheapest MCU or the MCU with the highest advertised frequency is not necessarily the best choice.

### **5.16.1 Define requirements first**

A practical requirements matrix:

| Requirement           | Example                |
| --------------------- | ---------------------- |
| CPU architecture      | ARM Cortex-M4          |
| Clock frequency       | 120 MHz                |
| Flash                 | 512 KB                 |
| SRAM                  | 128 KB                 |
| GPIO                  | 40 usable pins         |
| ADC                   | 12-bit                 |
| Timers                | Multiple 16/32-bit     |
| Communication         | UART, SPI, I²C, CAN    |
| DMA                   | Required               |
| Security              | Secure boot capability |
| Operating temperature | Industrial range       |
| Power                 | Battery-operated       |
| Toolchain             | GCC and vendor support |

These are example requirements, not a recommendation for a particular product.

### **5.16.2 Important selection factors**

**Processing**

- Core architecture.
- Clock frequency.
- DSP and floating-point capabilities.
- Interrupt latency.
- Worst-case workload.

**Memory**

- Flash capacity.
- SRAM capacity.
- EEPROM or emulated nonvolatile storage.
- External memory requirements.
- Memory protection.

**Peripherals**

- GPIO count.
- Timers.
- PWM channels.
- ADC/DAC.
- UART, SPI, I²C.
- CAN, USB, Ethernet.
- DMA.

**Electrical characteristics**

- Supply voltage.
- I/O voltage compatibility.
- Operating temperature.
- Power consumption.
- Package and PCB requirements.

**Engineering ecosystem**

- Compiler.
- Debugger.
- Programmer.
- SDK.
- HAL.
- RTOS support.
- Documentation quality.
- Community and long-term vendor support.

**Security and lifecycle**

- Secure boot.
- Hardware cryptographic acceleration.
- Secure key storage.
- Debug-port control.
- Firmware update support.
- Silicon lifecycle and availability.

### **5.16.3 Worked architecture example: Industrial sensor controller**

Consider an industrial controller with:

- Four analog sensors.
- Two digital inputs.
- Two relay outputs.
- One motor-control output.
- UART service interface.
- CAN communication.
- Periodic sensor sampling.
- Fault detection.
- Watchdog supervision.

A suitable conceptual architecture:

```
                Industrial Controller
        +----------------------------------+
        |              MCU                 |
        |                                  |
        |  +----------------------------+  |
        |  | CPU Core                   |  |
        |  | Flash / SRAM               |  |
        |  +----------------------------+  |
        |                                  |
        |  +----------------------------+  |
        |  | ADC                        |<---- Analog Sensors
        |  +----------------------------+  |
        |                                  |
        |  +----------------------------+  |
        |  | GPIO                       |<---- Digital Inputs
        |  +----------------------------+  |
        |                                  |
        |  +----------------------------+  |
        |  | Timer / PWM                |----> Motor Driver
        |  +----------------------------+  |
        |                                  |
        |  +----------------------------+  |
        |  | GPIO                       |----> Relay Drivers
        |  +----------------------------+  |
        |                                  |
        |  +----------------------------+  |
        |  | UART                       |<---> Service Port
        |  +----------------------------+  |
        |                                  |
        |  +----------------------------+  |
        |  | CAN Controller             |----> CAN Transceiver
        |  +----------------------------+  |
        |                                  |
        |  +----------------------------+  |
        |  | DMA / Interrupt Controller |  |
        |  +----------------------------+  |
        +----------------------------------+
```

The design process should also include:

1. Sensor voltage-range analysis.
2. Input protection.
3. ADC reference selection.
4. Analog filtering.
5. Relay driver sizing.
6. Motor-driver compatibility.
7. CAN transceiver selection.
8. Power-supply design.
9. EMC and ESD protection.
10. Fault detection and safe-state behavior.

The MCU is only one part of the complete embedded design.

## **5.17 — Hardware Debugging and Peripheral Inspection**

When a peripheral does not work, debugging should proceed systematically rather than relying on random code modifications.

### **5.17.1 A systematic debugging sequence**

```
        Peripheral Not Working
                  |
                  v
          Verify Power Supply
                  |
                  v
          Verify Reset State
                  |
                  v
          Verify Clock Source
                  |
                  v
          Verify Peripheral Clock
                  |
                  v
          Verify Pin Multiplexing
                  |
                  v
          Verify Register Settings
                  |
                  v
          Verify Interrupt / DMA
                  |
                  v
          Inspect Physical Signals
                  |
                  v
          Compare Against Datasheet
                  |
                  v
             Root Cause
```

### **5.17.2 Common debugging tools**

| Tool               | Use                                 |
| ------------------ | ----------------------------------- |
| Multimeter         | Voltage, continuity, resistance     |
| Oscilloscope       | Waveforms, timing, signal integrity |
| Logic analyzer     | Digital protocol inspection         |
| SWD/JTAG debugger  | CPU state, registers, breakpoints   |
| UART console       | Firmware diagnostics                |
| Bench power supply | Controlled power delivery           |
| Protocol analyzer  | Detailed communication analysis     |

### **5.17.3 Debugging UART**

If UART communication fails:

1. Confirm peripheral clock.
2. Confirm GPIO alternate-function mapping.
3. Confirm TX/RX wiring.
4. Confirm common ground.
5. Confirm baud-rate calculation.
6. Confirm parity and stop bits.
7. Inspect TX with an oscilloscope or logic analyzer.
8. Inspect the receiver's electrical-level compatibility.

### **5.17.4 Debugging ADC**

If ADC readings are unstable:

1. Check the reference voltage.
2. Verify the analog input range.
3. Check sensor output impedance.
4. Review acquisition time.
5. Inspect analog grounding.
6. Check input filtering.
7. Confirm conversion timing.
8. Compare readings against a known voltage.

### **5.17.5 Debugging DMA**

If DMA transfers fail:

1. Verify the DMA channel or stream assignment.
2. Check source and destination addresses.
3. Verify transfer widths.
4. Verify buffer alignment.
5. Check memory accessibility.
6. Inspect DMA status flags.
7. Check interrupt configuration.
8. Review cache-coherency requirements.

## **5.18 — Embedded Architecture Design Principles**

The previous sections describe individual hardware components. Real embedded systems require them to work together.

The following principles help create robust designs.

### **5.18.1 Separate application logic from hardware details**

Application code should not need to know the precise register offsets of a particular MCU.

A well-structured design separates:

- Application logic.
- Device services.
- Drivers.
- HAL.
- Hardware configuration.

### **5.18.2 Use hardware peripherals instead of software emulation when appropriate**

Prefer hardware timers over software delay loops for precise timing.

Prefer DMA over repeated CPU copying for high-throughput transfers.

Prefer hardware input capture over frequent polling for precise pulse measurements.

This reduces CPU load and often improves timing consistency.

### **5.18.3 Treat clocks as system dependencies**

Clock configuration affects nearly every peripheral.

Centralize clock configuration and document the derived clock frequencies.

### **5.18.4 Make initialization explicit**

Use a defined initialization sequence.

```
1. Reset and early startup
2. Clock configuration
3. Power and peripheral clocks
4. GPIO and pin multiplexing
5. Memory and DMA setup
6. Communication peripherals
7. Timers and ADC
8. Interrupt configuration
9. Safety checks
10. Application execution
```

The actual order may need to differ depending on hardware dependencies.

### **5.18.5 Design for failure**

A production embedded system should consider:

- Peripheral timeouts.
- Bus failures.
- Clock failures.
- Invalid sensor values.
- Memory corruption.
- Watchdog recovery.
- Brown-out conditions.
- Unexpected resets.
- Firmware corruption.

A system that works only under ideal conditions is not a robust embedded system.

## **5.19 — Practical Laboratory Exercises**

The following exercises connect the architectural concepts to real hardware.

### **Lab 01 — MCU architecture inspection**

**Objective:** Understand a selected MCU's internal organization.

Tasks:

1. Select an MCU development board.
2. Identify its exact processor and device variant.
3. Locate its datasheet.
4. Locate its reference manual.
5. Identify its CPU core.
6. Identify Flash and SRAM capacity.
7. Draw its peripheral architecture.
8. Identify its clock sources.
9. Find its memory map.

Deliverable: A one-page MCU architecture document.

### **Lab 02 — GPIO and register inspection**

**Objective:** Configure GPIO and understand its registers.

Tasks:

1. Configure an LED output.
2. Configure a button input.
3. Identify the GPIO clock gate.
4. Inspect GPIO mode registers.
5. Toggle the LED.
6. Read the button state.
7. Compare HAL behavior with register-level behavior.

Deliverable: GPIO initialization and operation documentation.

### **Lab 03 — Timer and PWM generation**

**Objective:** Generate accurate periodic signals.

Tasks:

1. Calculate a timer prescaler.
2. Configure a periodic interrupt.
3. Generate a PWM output.
4. Measure its frequency.
5. Measure duty cycle.
6. Compare theoretical and measured results.

Deliverable: Timer configuration report with oscilloscope measurements.

### **Lab 04 — ADC with DMA**

**Objective:** Acquire analog samples efficiently.

Tasks:

1. Configure an ADC input.
2. Configure a periodic trigger.
3. Configure DMA.
4. Store samples in a buffer.
5. Implement half-transfer and complete-transfer events.
6. Process a batch of samples.
7. Measure CPU utilization.

Deliverable: ADC acquisition firmware and performance analysis.

### **Lab 05 — Communication interfaces**

**Objective:** Compare serial communication peripherals.

Tasks:

1. Transmit data through UART.
2. Read a sensor through I²C.
3. Read a device through SPI.
4. Capture signals with a logic analyzer.
5. Compare transaction structure and timing.
6. Document electrical and protocol differences.

Deliverable: Communication-interface comparison.

### **Lab 06 — Interrupt and DMA integration**

**Objective:** Build an event-driven acquisition system.

Tasks:

1. Configure a timer to trigger ADC sampling.
2. Use DMA to store samples.
3. Generate an interrupt when the buffer is ready.
4. Process the buffer outside the ISR.
5. Track missed samples.
6. Test behavior under CPU load.

Deliverable: Event-driven sensor-acquisition system.

## **5.20 — Key Terminology and Knowledge Checkpoints**

### **Essential terminology**

| Term  | Meaning                                            |
| ----- | -------------------------------------------------- |
| MCU   | Microcontroller Unit                               |
| MPU   | Microprocessor Unit                                |
| SoC   | System on Chip                                     |
| CPU   | Central Processing Unit                            |
| ISA   | Instruction Set Architecture                       |
| ALU   | Arithmetic Logic Unit                              |
| PC    | Program Counter                                    |
| SP    | Stack Pointer                                      |
| PLL   | Phase-Locked Loop                                  |
| RCC   | Reset and Clock Control                            |
| GPIO  | General-Purpose Input/Output                       |
| AF    | Alternate Function                                 |
| PWM   | Pulse Width Modulation                             |
| ADC   | Analog-to-Digital Converter                        |
| DAC   | Digital-to-Analog Converter                        |
| UART  | Universal Asynchronous Receiver/Transmitter        |
| SPI   | Serial Peripheral Interface                        |
| I²C   | Inter-Integrated Circuit                           |
| CAN   | Controller Area Network                            |
| USB   | Universal Serial Bus                               |
| MAC   | Media Access Control                               |
| PHY   | Physical Layer                                     |
| DMA   | Direct Memory Access                               |
| ISR   | Interrupt Service Routine                          |
| NVIC  | Nested Vectored Interrupt Controller               |
| MMIO  | Memory-Mapped Input/Output                         |
| HAL   | Hardware Abstraction Layer                         |
| APB   | Advanced Peripheral Bus                            |
| AHB   | Advanced High-performance Bus                      |
| AXI   | Advanced eXtensible Interface                      |
| CMSIS | Common Microcontroller Software Interface Standard |

### **Knowledge checkpoints**

**01.** What distinguishes an MCU from an MPU and an SoC?

**02.** What is the difference between an ISA and a processor microarchitecture?

**03.** Why do many MCUs use modified Harvard architectures?

**04.** What is the function of a PLL?

**05.** Why might a peripheral clock differ from the CPU clock?

**06.** What is the purpose of a reset vector?

**07.** How does open-drain output differ from push-pull output?

**08.** Why is I²C normally implemented using open-drain signaling?

**09.** How does a timer prescaler affect timer resolution?

**10.** What is the difference between input capture and output compare?

**11.** Why does ADC acquisition time matter?

**12.** What is the difference between an SPI controller and an SPI peripheral?

**13.** Why does CAN require a physical-layer transceiver?

**14.** What problem does DMA solve?

**15.** Why can DMA cause cache-coherency problems?

**16.** What is interrupt latency?

**17.** What is the difference between a bus master and a bus slave?

**18.** Why should register access semantics be checked before using read-modify-write operations?

**19.** What is the difference between a datasheet and a reference manual?

**20.** Why is checking silicon errata important before releasing production firmware?

## **5.21 — Chapter 05 Summary**

The microcontroller is an integrated hardware platform consisting of a processor core, memory, peripherals, clock and reset infrastructure, interrupt management, and internal interconnects.

The most important architectural concepts are:

1. The CPU executes instructions, while peripherals perform specialized hardware operations.
2. MCU, MPU, and SoC describe different integration and system-design approaches.
3. Processor families differ in ISA, microarchitecture, performance, power, and available features.
4. Clock trees determine the timing of the CPU and peripheral subsystems.
5. Reset and startup architecture determine how the system enters a valid execution state.
6. GPIO provides the physical interface between digital firmware and external electronics.
7. Timers enable precise hardware-based time measurement and signal generation.
8. ADC, DAC, and comparators connect embedded systems to analog signals.
9. Communication controllers implement standardized interfaces for exchanging information.
10. DMA reduces CPU involvement in repetitive data transfers.
11. Interrupt controllers coordinate asynchronous hardware events.
12. On-chip buses connect processing, memory, and peripheral components.
13. MMIO exposes hardware registers to firmware.
14. Datasheets, reference manuals, and errata are essential engineering sources.
15. MCU selection must be driven by complete system requirements rather than isolated specifications.

The key engineering principle is that effective embedded development requires understanding not only what a peripheral does, but also how it is clocked, connected, configured, accessed, interrupted, and electrically interfaced with the rest of the system.

# **Volume II — Progress**

**Embedded Systems Engineering**

5 / 24 completed

# **20.83%**

5 completed · 19 remaining

**Completed chapters**

1. Foundations and Intellectual Principles of Embedded Systems Engineering
2. Electrical and Electronic Engineering Foundations
3. Signals, Sensors, Actuators, and Data Acquisition
4. Digital Logic, Computer Architecture, and Processor Design
5. Microcontrollers, SoCs, Buses, and Peripheral Architectures

   **Next — Chapter 06**

Memory Systems, Boot Processes, and Hardware Initialization

## **Next chapter — Chapter 06: Memory Systems, Boot Processes, and Hardware Initialization**

The next chapter will explore:

1. Memory hierarchy and embedded memory architecture.
2. SRAM, DRAM, Flash, EEPROM, ROM, and FRAM.
3. Static versus dynamic memory.
4. Memory maps and address spaces.
5. Stack, heap, globals, and static storage.
6. Linker scripts and memory-region configuration.
7. Sections: `.text`, `.rodata`, `.data`, `.bss`, and custom sections.
8. Startup code, vector tables, and reset handlers.
9. Boot ROM, bootloaders, and application handoff.
10. Flash programming, erase cycles, wear, and endurance.
11. Memory protection, MPU, and memory isolation.
12. Cache architecture and cache coherency.
13. DMA memory access and alignment constraints.
14. Firmware image layout, integrity, and authenticity.
15. Memory optimization, debugging, and failure analysis.