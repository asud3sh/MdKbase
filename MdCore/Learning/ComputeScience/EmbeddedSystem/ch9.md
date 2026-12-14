# **Volume II — Embedded Systems Engineering**

# **Chapter 09 — Firmware Architecture, Drivers, HALs, and Board Support Packages**

Stage II — Hardware and Low-Level Programming

**Chapter objective:** Understand how to organize embedded firmware into maintainable, reusable, testable, and hardware-aware software architectures. Learn how processor registers, peripheral access layers, hardware abstraction layers, device drivers, board support packages, system services, and application logic fit together.

# **1. Introduction to Firmware Architecture**

Embedded firmware is the software responsible for controlling, coordinating, and managing the hardware resources of an embedded device.

Unlike ordinary application software, firmware operates directly or indirectly on physical resources:

- CPU cores and processor registers.
- Flash, SRAM, EEPROM, and external memory.
- GPIO pins and alternate-function pins.
- Timers, counters, PWM channels, and watchdogs.
- ADCs and DACs.
- UART, SPI, I²C, CAN, USB, Ethernet, and other communication peripherals.
- Interrupt controllers and DMA engines.
- Sensors, actuators, displays, motors, and storage devices.
- Clock trees, reset controllers, and power-management units.

The firmware architecture determines how these resources are accessed, initialized, controlled, shared, and protected.

A poorly designed firmware system can work on a development board but become difficult to maintain when:

- A new microcontroller is introduced.
- A peripheral is replaced.
- A hardware revision changes pin assignments.
- Multiple application features need the same peripheral.
- An RTOS is introduced.
- Interrupt and DMA interactions become more complex.
- Hardware failures must be recovered from.
- The system needs automated testing.
- Firmware must support several product variants.

The central architectural challenge is to separate hardware-specific behavior from reusable system logic without introducing abstractions that hide important hardware constraints.

## **1.1 The firmware architecture problem**

Consider a temperature-monitoring device.

Its functionality might include:

1. Reading a temperature sensor.
2. Converting raw ADC values into physical units.
3. Filtering noisy measurements.
4. Detecting abnormal temperatures.
5. Updating a display.
6. Transmitting measurements over UART or wireless communication.
7. Recording historical measurements.
8. Managing power consumption.

A tightly coupled implementation might directly access registers throughout the application:

```
void application_loop(void)
{
    ADC1->CR |= ADC_CR_START;

    while (!(ADC1->SR & ADC_SR_EOC))
    {
        /* Wait for conversion */
    }

    uint16_t raw = ADC1->DR;

    float temperature = convert_temperature(raw);

    GPIOA->ODR |= LED_PIN;

    UART1->DR = (uint8_t)temperature;
}
```

This implementation has several architectural weaknesses:

- The application knows the ADC register layout.
- The application knows the GPIO register layout.
- The application knows the UART register layout.
- The application owns conversion timing.
- The application performs blocking hardware operations.
- Hardware changes propagate into application code.
- Unit testing becomes difficult.
- Error handling is missing.
- Resource ownership is unclear.

A better architecture introduces meaningful boundaries.

```
+--------------------------------------------+
|              Application Layer             |
|                                            |
|  Monitoring | Control | User Interface     |
+--------------------------------------------+
                     |
                     v
+--------------------------------------------+
|               Service Layer                |
|                                            |
|  Temperature Service | Alarm Service      |
|  Data Logger         | Communication       |
+--------------------------------------------+
                     |
                     v
+--------------------------------------------+
|              Driver Layer                  |
|                                            |
|  Temperature Driver | Display Driver       |
|  UART Driver        | Storage Driver       |
+--------------------------------------------+
                     |
                     v
+--------------------------------------------+
|          Hardware Abstraction Layer        |
|                                            |
|  ADC | GPIO | UART | SPI | I2C | Timer     |
+--------------------------------------------+
                     |
                     v
+--------------------------------------------+
|         Processor / Peripheral Access      |
|                                            |
|  Register Definitions | Interrupts | DMA   |
+--------------------------------------------+
                     |
                     v
+--------------------------------------------+
|                  Hardware                  |
+--------------------------------------------+
```

This structure is a conceptual model, not a mandatory universal layering scheme. Small bare-metal systems may combine layers, while complex products may introduce additional layers.

The goal is to establish understandable responsibilities and controlled dependencies.

# **2. Architectural Principles**

Firmware architecture benefits from several established software and systems-engineering principles.

## **2.1 Separation of concerns**

Each component should have a clearly defined responsibility.

For example:

| Component           | Primary responsibility                      |
| ------------------- | ------------------------------------------- |
| GPIO HAL            | Configure and operate GPIO hardware         |
| UART driver         | Manage UART transmission and reception      |
| Sensor driver       | Communicate with a particular sensor        |
| Temperature service | Convert and manage temperature measurements |
| Alarm service       | Evaluate alarm conditions                   |
| Application         | Coordinate product behavior                 |

A sensor driver should not decide whether the application should activate an alarm. It should expose sensor measurements and report communication or conversion errors.

Likewise, an application should not need to understand the bit layout of a peripheral control register.

## **2.2 High cohesion**

A module has high cohesion when its functions and data belong together.

A UART module might contain:

- UART initialization.
- Baud-rate configuration.
- Transmission.
- Reception.
- Error detection.
- Buffer management.
- Interrupt handling.
- DMA integration.

A UART module should not also contain unrelated temperature conversion or display-rendering logic.

## **2.3 Low coupling**

Modules should depend on as little implementation detail from other modules as practical.

For example, a logging service should depend on a storage interface rather than a particular flash chip.

```
          Logging Service
                 |
                 v
          Storage Interface
                 |
          +------+------+
          |             |
          v             v
      Internal       External
       Flash          SPI NOR
```

The storage implementation can change without rewriting the logging service, provided the interface contract remains valid.

## **2.4 Explicit dependencies**

Hardware dependencies should be visible.

A motor-control module might require:

- A PWM channel.
- A direction GPIO.
- A current-sensing ADC channel.
- A fault-input GPIO.
- A timer.

These requirements should be represented explicitly rather than accessed through undocumented global variables.

## **2.5 Predictability**

Embedded software often has timing and resource constraints.

An abstraction should not conceal:

- Blocking operations.
- Memory allocation.
- Interrupt behavior.
- Execution-time variation.
- Peripheral ownership.
- Buffer lifetime.
- DMA transfer duration.

A clean API is not necessarily a safe real-time API.

For example:

```
sensor_read_temperature(&temperature);
```

looks simple, but the call might:

- Execute an I²C transaction.
- Wait for a conversion.
- Block for several milliseconds.
- Acquire a mutex.
- Retry after communication failure.

The API contract should make these behaviors explicit.

## **2.6 Hardware awareness**

Abstraction must not erase important physical limitations.

A GPIO abstraction should still account for:

- Input versus output configuration.
- Pull-up and pull-down resistors.
- Drive strength.
- Voltage domains.
- Open-drain operation.
- Alternate functions.
- Electrical timing.
- Pin multiplexing conflicts.

Similarly, an ADC abstraction should expose relevant constraints such as resolution, reference voltage, sampling time, and conversion behavior.

# **3. Hardware and Software Partitioning**

Before designing firmware modules, engineers must decide which responsibilities belong in hardware and which belong in software.

This is hardware/software partitioning.

## **3.1 Hardware responsibilities**

Hardware should generally perform operations requiring:

- Precise timing.
- High-speed signal processing.
- Electrical interfacing.
- Deterministic peripheral behavior.
- High-throughput data movement.
- Specialized physical control.

Examples:

- UART serialization.
- SPI clock generation.
- ADC sampling.
- PWM waveform generation.
- Timer counting.
- DMA transfers.
- Hardware cryptographic operations.
- Watchdog monitoring.

## **3.2 Software responsibilities**

Software generally performs:

- Configuration.
- State management.
- Protocol interpretation.
- Business rules.
- Control algorithms.
- Error recovery.
- Data transformation.
- User interaction.
- System coordination.

## **3.3 Example: motor controller**

```
                 Application
                      |
                      v
                Motor Service
                      |
          +-----------+-----------+
          |                       |
          v                       v
    Motor Controller       Safety Monitor
          |                       |
          v                       v
       PWM HAL                GPIO HAL
          |                       |
          +-----------+-----------+
                      |
                      v
                  Hardware
                      |
          +-----------+-----------+
          |                       |
          v                       v
      PWM Timer              Fault Input
          |                       |
          v                       v
      Motor Driver          Protection Circuit
          |                       |
          +-----------+-----------+
                      |
                      v
                  DC Motor
```

The timer produces the PWM waveform. Software determines the requested duty cycle. Hardware protection circuitry should independently protect against critical electrical faults wherever the safety requirements demand it.

Software should not be the only protection mechanism when a hardware fault can cause immediate physical damage.

## **3.4 Partitioning trade-offs**

| Design choice                  | Advantage                              | Cost                                       |
| ------------------------------ | -------------------------------------- | ------------------------------------------ |
| Hardware peripheral            | Fast and deterministic                 | Less flexible                              |
| Software implementation        | Flexible and configurable              | CPU and timing overhead                    |
| DMA                            | Reduces CPU involvement                | More complex ownership and synchronization |
| Interrupt-driven operation     | Responsive and efficient               | More complex control flow                  |
| Polling                        | Simple and predictable in some systems | Can waste CPU time                         |
| Dedicated hardware accelerator | High performance                       | Device-specific and less portable          |

**Engineering principle:** Use hardware for operations it is designed to perform efficiently, while keeping policy and coordination in software.

# **4. Firmware Layering and Dependency Direction**

A layered architecture provides a useful starting point for firmware design.

However, the important question is not simply how many layers exist. It is how dependencies flow between them.

## **4.1 A practical layered architecture**

```
+--------------------------------------------------+
|                  Product Layer                   |
|                                                  |
|  Application | UI | Control | Product Features   |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
|                  Service Layer                   |
|                                                  |
|  Storage | Communication | Diagnostics | Safety |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
|              Device Driver Layer                 |
|                                                  |
|  Sensor | Display | Motor | Flash | Radio        |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
|              Peripheral HAL Layer                |
|                                                  |
|  GPIO | ADC | SPI | I2C | UART | Timer | PWM     |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
|             Processor Access Layer               |
|                                                  |
|  PAC | Registers | Interrupt Controller | DMA    |
+--------------------------------------------------+
                       |
                       v
+--------------------------------------------------+
|                     Hardware                     |
+--------------------------------------------------+
```

The layers are logical boundaries. They do not necessarily correspond to separate libraries, binaries, or directories.

## **4.2 The dependency inversion principle**

A high-level service should depend on an interface rather than directly depending on a particular low-level implementation.

For example, a data-logging service should not need to know whether data is stored in:

- Internal flash.
- External SPI NOR.
- FRAM.
- An SD card.
- An external storage controller.

A storage interface can define the required operations:

```
typedef struct
{
    int (*read)(
        uint32_t address,
        uint8_t *buffer,
        size_t length
    );

    int (*write)(
        uint32_t address,
        const uint8_t *buffer,
        size_t length
    );

    int (*erase)(
        uint32_t address,
        size_t length
    );

} storage_interface_t;
```

A particular implementation provides these functions.

```
               Logger Service
                      |
                      v
              Storage Interface
                      |
             +--------+--------+
             |                 |
             v                 v
        Internal Flash      SPI NOR
          Driver            Driver
```

This improves portability and testability.

For example, a unit test can provide an in-memory storage implementation without requiring actual flash hardware.

## **4.3 Avoiding over-abstraction**

Not every peripheral requires an elaborate object-oriented framework.

A small microcontroller may need only:

```
Application
    |
    v
Sensor Driver
    |
    v
I2C HAL
    |
    v
I2C Registers
```

Adding multiple interfaces and layers can increase complexity without providing meaningful benefits.

The correct architecture is the simplest architecture that satisfies the system's requirements for:

- Reliability.
- Reuse.
- Maintainability.
- Testability.
- Portability.
- Timing.
- Security.

# **5. Processor Access Layer: PAC, CMSIS, and Register Definitions**

The processor access layer provides the lowest-level software interface to hardware peripherals.

It is responsible for exposing processor and peripheral functionality in a controlled form.

## **5.1 Peripheral register access**

A memory-mapped peripheral exposes control and status registers through addresses in the processor's address space.

Conceptually:

```
Processor Address Space
+------------------------------+
| Flash                        |
+------------------------------+
| SRAM                         |
+------------------------------+
| GPIOA Registers              |
+------------------------------+
| GPIOB Registers              |
+------------------------------+
| UART Registers               |
+------------------------------+
| SPI Registers                |
+------------------------------+
| Timer Registers              |
+------------------------------+
| ADC Registers                |
+------------------------------+
```

A register definition maps a hardware register layout to a software representation.

Example in C:

```
#include <stdint.h>

typedef struct
{
    volatile uint32_t CR;
    volatile uint32_t SR;
    volatile uint32_t DR;
    volatile uint32_t BRR;

} uart_registers_t;

#define UART1_BASE_ADDRESS 0x40011000UL

#define UART1 \
    ((uart_registers_t *)UART1_BASE_ADDRESS)
```

This is illustrative. Actual addresses, register offsets, access widths, reserved fields, and register semantics must come from the specific microcontroller reference manual.

The `volatile` qualifier is important for memory-mapped I/O, but it does not provide mutual exclusion, atomicity, or general inter-thread synchronization.

## **5.2 CMSIS**

CMSIS, the Arm Cortex Microcontroller Software Interface Standard, provides standardized software interfaces for Arm Cortex-M processor-based systems.

It includes conventions and components such as:

- Core register definitions.
- Intrinsic functions.
- Interrupt naming and handling conventions.
- System control interfaces.
- Device-specific header conventions.
- Optional DSP and other software components.

CMSIS is particularly useful in Arm Cortex-M ecosystems.

It is not a universal abstraction for every microcontroller architecture.

## **5.3 PAC — Peripheral Access Crate**

In Rust embedded ecosystems, a Peripheral Access Crate (PAC) generally provides typed access to a microcontroller's peripheral registers.

For example, a PAC might expose:

```
let peripherals = device_pac::Peripherals::take().unwrap();

let gpioa = peripherals.GPIOA;
let uart1 = peripherals.USART1;
```

The exact API depends on the chip and PAC generator.

A PAC typically offers:

- Register definitions.
- Typed register fields.
- Access restrictions.
- Peripheral ownership patterns.
- Interrupt-related definitions.

PACs reduce errors associated with manually writing register addresses and bit positions.

However, a PAC does not automatically provide a complete driver for a sensor, display, or motor controller.

## **5.4 PAC versus HAL**

| Characteristic       | PAC                        | HAL                                 |
| -------------------- | -------------------------- | ----------------------------------- |
| Primary purpose      | Peripheral register access | Higher-level peripheral operation   |
| Abstraction level    | Low                        | Higher                              |
| Register visibility  | Usually explicit           | Often hidden                        |
| Portability          | Often device-specific      | Can provide cross-device interfaces |
| Timing control       | Fine-grained               | Depends on API                      |
| Learning curve       | Higher                     | Usually lower                       |
| Hardware flexibility | High                       | Depends on exposed features         |

A typical relationship is:

```
Application
    |
    v
Device Driver
    |
    v
HAL
    |
    v
PAC
    |
    v
Hardware Registers
```

Not every project uses both a PAC and a separate HAL. Some HALs wrap PAC functionality directly.

# **6. Hardware Abstraction Layer — HAL**

A Hardware Abstraction Layer provides a software interface for hardware operations.

Its purpose is to hide unnecessary register-level details while preserving the capabilities needed by higher-level software.

## **6.1 GPIO HAL example**

A conceptual GPIO interface might look like:

```
typedef enum
{
    GPIO_INPUT,
    GPIO_OUTPUT,
    GPIO_ALTERNATE,
    GPIO_ANALOG

} gpio_mode_t;

typedef enum
{
    GPIO_LOW,
    GPIO_HIGH

} gpio_state_t;

int gpio_configure(
    uint32_t pin,
    gpio_mode_t mode
);

int gpio_write(
    uint32_t pin,
    gpio_state_t state
);

int gpio_read(
    uint32_t pin,
    gpio_state_t *state
);
```

Application code can then use:

```
gpio_configure(LED_PIN, GPIO_OUTPUT);
gpio_write(LED_PIN, GPIO_HIGH);
```

The application no longer needs to understand the underlying output data register.

However, the HAL must still correctly handle:

- Pin numbering.
- Clock enablement.
- Pin multiplexing.
- Electrical configuration.
- Output speed.
- Pull resistors.
- Port ownership.

## **6.2 HAL design requirements**

A good HAL should provide:

1. Consistent naming and behavior.
2. Explicit initialization.
3. Clear ownership rules.
4. Defined error handling.
5. Appropriate timing semantics.
6. Minimal hidden side effects.
7. Hardware-specific escape hatches where necessary.
8. Testable interfaces.
9. Documentation of unsupported capabilities.

A HAL should not silently pretend that every MCU supports identical hardware behavior.

For example, two microcontrollers may expose GPIO output functionality, but differ in:

- Drive strength.
- Slew-rate configuration.
- Atomic set/reset registers.
- Pin multiplexing.
- Interrupt edge selection.
- Input filtering.

A portable interface may expose common behavior while retaining controlled access to device-specific functionality.

## **6.3 Synchronous versus asynchronous HAL interfaces**

A synchronous interface returns after completing the requested operation.

```
int spi_transfer(
    const uint8_t *tx,
    uint8_t *rx,
    size_t length
);
```

This may block until the transfer finishes.

An asynchronous interface starts an operation and returns before completion.

```
int spi_transfer_async(
    const uint8_t *tx,
    uint8_t *rx,
    size_t length,
    spi_callback_t callback
);
```

The second approach requires explicit management of:

- Buffer lifetime.
- Completion notification.
- Error reporting.
- Cancellation.
- Concurrent transfers.
- DMA ownership.
- Callback execution context.

An API should state whether callbacks execute in interrupt context or thread/task context.

This distinction becomes especially important when introducing an RTOS.

# **7. Device Drivers**

A device driver manages a particular hardware component or peripheral.

Drivers bridge the gap between generic hardware operations and device-specific behavior.

There are two common categories.

## **7.1 Peripheral drivers**

These manage integrated microcontroller peripherals:

- UART.
- SPI.
- I²C.
- ADC.
- DAC.
- Timer.
- PWM.
- USB.
- Ethernet MAC.
- CAN controller.

Some projects call these peripheral drivers; other architectures place their functionality directly inside the HAL.

## **7.2 External device drivers**

These manage components connected to the microcontroller:

- Temperature sensors.
- Accelerometers.
- Gyroscopes.
- Pressure sensors.
- Displays.
- Motor controllers.
- External flash.
- Real-time clocks.
- Radio transceivers.
- Secure elements.

An external sensor driver usually depends on a communication interface and provides device-specific functionality.

Example:

```
Temperature Application
           |
           v
Temperature Sensor Driver
           |
           v
         I2C HAL
           |
           v
      I2C Peripheral
           |
           v
    Temperature Sensor
```

## **7.3 Driver responsibilities**

A well-designed device driver typically manages:

- Device identification.
- Initialization.
- Configuration.
- Communication.
- Register interpretation.
- Measurement acquisition.
- Status reporting.
- Error detection.
- Recovery behavior.
- Device-specific timing.
- Device shutdown or low-power operation.

The driver should distinguish between communication failures and invalid measurements.

For example:

```
typedef enum
{
    SENSOR_OK,
    SENSOR_ERROR_TIMEOUT,
    SENSOR_ERROR_BUS,
    SENSOR_ERROR_ID,
    SENSOR_ERROR_CONFIGURATION,
    SENSOR_ERROR_DATA

} sensor_status_t;
```

Returning a generic failure value loses information that may be important for diagnostics and recovery.

## **7.4 Driver lifecycle**

A typical device driver lifecycle is:

```
       UNINITIALIZED
              |
              v
        INITIALIZING
              |
        +-----+-----+
        |           |
        v           v
      READY       ERROR
        |           |
        v           v
      ACTIVE     RECOVERY
        |           |
        v           |
       IDLE <-------+
        |
        v
      SLEEP
        |
        v
      ACTIVE
        |
        v
      SHUTDOWN
```

The exact state machine depends on the device.

For example, a sensor may require a startup delay after power is enabled. A radio module may require a reset sequence and firmware loading. A flash device may require completion polling after a write.

## **7.5 Example: temperature sensor driver**

Assume an I²C temperature sensor exposes:

- Device identification register.
- Configuration register.
- Temperature data register.

A conceptual C driver interface:

```
typedef struct
{
    uint8_t i2c_address;
    uint32_t timeout_ms;

} temperature_sensor_t;

sensor_status_t temperature_sensor_init(
    temperature_sensor_t *sensor
);

sensor_status_t temperature_sensor_read(
    temperature_sensor_t *sensor,
    float *temperature_celsius
);
```

The driver internally performs:

```
temperature_sensor_read()
          |
          v
Read temperature register over I2C
          |
          v
Check communication result
          |
          v
Decode register representation
          |
          v
Convert raw value to degrees Celsius
          |
          v
Validate result
          |
          v
Return measurement and status
```

A driver should not assume that a successful I²C transfer necessarily means a valid physical measurement.

It may need to check:

- Sensor data-ready status.
- Measurement range.
- Device error flags.
- Conversion state.
- Sensor calibration data.

## **7.6 Driver API design**

A useful driver API should describe its behavior precisely.

Consider two APIs:

```
int sensor_read(float *value);
```

```
sensor_status_t sensor_read(
    sensor_t *sensor,
    float *value,
    sensor_sample_info_t *metadata
);
```

The second may be more appropriate in a complex product because it can expose:

- Driver instance.
- Measurement status.
- Timestamp.
- Data-validity flags.
- Calibration state.

However, additional complexity is justified only when the application needs it.

# **8. Board Support Packages — BSP**

A Board Support Package provides the software configuration and initialization needed to operate a particular hardware board.

A BSP typically contains board-specific information and initialization routines.

Examples:

- Pin assignments.
- Clock configuration.
- Peripheral selection.
- External memory configuration.
- LED and button mappings.
- Sensor connections.
- Display configuration.
- Power-control pins.
- Board revision information.
- Startup initialization.

## **8.1 Why BSPs exist**

The same microcontroller can be used on many boards.

For example:

```
             STM32 MCU Family
                    |
          +---------+---------+
          |                   |
          v                   v
      Board A              Board B
          |                   |
          v                   v
   Different LED Pins   Different LED Pins
   Different UART       Different UART
   Different Sensors    Different Sensors
   Different Clock      Different Clock
```

The MCU peripheral architecture may be similar, but the physical board configuration is different.

A BSP captures those differences.

## **8.2 BSP versus HAL versus driver**

| Component     | Main concern                   | Example                           |
| ------------- | ------------------------------ | --------------------------------- |
| PAC           | Register-level access          | ADC register definitions          |
| HAL           | Generic peripheral operation   | Read ADC channel                  |
| Device driver | Particular device behavior     | Read pressure sensor              |
| BSP           | Particular board configuration | Pressure sensor connected to I²C2 |
| Service       | Reusable system functionality  | Environmental monitoring          |
| Application   | Product behavior               | Display temperature and pressure  |

These boundaries are conceptual. Actual embedded ecosystems sometimes combine BSP and driver code.

## **8.3 Example BSP organization**

```
bsp/
|
+-- board/
|   |
|   +-- board_config.h
|   +-- board_init.c
|   +-- board_pins.c
|   +-- board_clock.c
|   +-- board_power.c
|   |
|   +-- revision_a/
|   |   +-- board_revision.h
|   |
|   +-- revision_b/
|       +-- board_revision.h
|
+-- peripherals/
|   |
|   +-- uart_config.c
|   +-- spi_config.c
|   +-- i2c_config.c
|   +-- adc_config.c
|
+-- devices/
    |
    +-- temperature_sensor_config.c
    +-- display_config.c
```

This is an example, not a universal directory convention.

## **8.4 BSP initialization**

A BSP initialization routine may perform:

1. Enable required power domains.
2. Configure the system clock.
3. Initialize pin multiplexing.
4. Configure GPIO defaults.
5. Initialize communication peripherals.
6. Configure external memory.
7. Initialize board-connected devices.
8. Set up LEDs and buttons.
9. Initialize board-specific power controls.

The ordering matters.

For example, an external sensor cannot communicate over I²C until its power rail, GPIO configuration, peripheral clock, and I²C controller have been initialized.

## **8.5 Board revisions**

Production boards often change during their lifetime.

Revision B may use:

- A different sensor.
- A different display.
- A changed GPIO assignment.
- A revised power circuit.
- A different oscillator.
- An additional peripheral.

Avoid scattering board-revision checks throughout application code.

Prefer explicit configuration:

```
#if BOARD_REVISION == BOARD_REV_A
    #define SENSOR_I2C_ADDRESS 0x48
    #define SENSOR_I2C_INSTANCE I2C1
#elif BOARD_REVISION == BOARD_REV_B
    #define SENSOR_I2C_ADDRESS 0x49
    #define SENSOR_I2C_INSTANCE I2C2
#else
    #error "Unsupported board revision"
#endif
```

For larger systems, use generated configuration or structured board descriptions instead of extensive preprocessor conditionals.

# **9. Peripheral Ownership and Resource Management**

Peripheral ownership is one of the most important concerns in embedded firmware.

A peripheral is a limited hardware resource. It may have:

- One hardware instance.
- A limited number of channels.
- Shared pins.
- Shared clocks.
- Shared interrupts.
- Shared DMA resources.

Two unrelated modules must not independently configure the same resource without an explicit coordination mechanism.

## **9.1 The shared peripheral problem**

Suppose two modules use UART1.

```
       Logging Service
              |
              v
            UART1
              ^
              |
      Communication Service
```

Potential conflicts include:

- Different baud rates.
- Competing transmissions.
- Buffer corruption.
- Unexpected configuration changes.
- Concurrent access from tasks and interrupts.

A better design centralizes ownership.

```
      Logging Service
             |
             v
       UART Service
             |
             v
           UART1
             ^
             |
     Communication Service
```

The UART service coordinates access and provides an agreed interface.

Alternatively, a single owner can manage the UART and distribute received messages to other modules.

## **9.2 Resource ownership in Rust**

Rust can express many resource ownership rules through its type system.

A conceptual peripheral ownership pattern:

```
struct Uart {
    // Owned hardware resources.
}

impl Uart {
    fn write(&mut self, data: &[u8]) {
        // Transmit data.
    }
}
```

A mutable borrow ensures that ordinary safe Rust code cannot simultaneously obtain multiple mutable references to the same UART object.

This does not eliminate all concurrency problems:

- Interrupt handlers may share hardware state.
- DMA may continue accessing buffers.
- Unsafe code may bypass ordinary borrowing guarantees.
- Hardware itself may modify registers asynchronously.

The type system helps establish ownership, but the driver must still correctly model hardware behavior.

## **9.3 Resource allocation table**

A project should maintain an explicit resource allocation table.

| Resource       | Owner               | Purpose                | Sharing policy     |
| -------------- | ------------------- | ---------------------- | ------------------ |
| UART1          | Debug service       | Diagnostic output      | Centralized        |
| UART2          | Modem driver        | Cellular communication | Exclusive          |
| SPI1           | Storage service     | External flash         | Serialized         |
| I²C1           | Sensor service      | Environmental sensors  | Shared bus manager |
| TIM1           | Motor controller    | PWM generation         | Exclusive          |
| ADC1           | Measurement service | Analog measurements    | Managed channels   |
| DMA1 Channel 2 | UART driver         | RX transfers           | Exclusive          |

This table should be derived from the actual microcontroller and board design.

## **9.4 Pin ownership**

Peripheral ownership also includes GPIO pins.

A pin may be configured for:

- GPIO input.
- GPIO output.
- UART transmit.
- UART receive.
- SPI clock.
- SPI data.
- Timer output.
- ADC input.

The same physical pin cannot generally perform all these functions simultaneously.

Pin allocation should be managed centrally.

# **10. Clock, Power, Pin, and Reset Management**

These hardware-management concerns should be treated as foundational services, not scattered implementation details.

## **10.1 Clock management**

Microcontrollers often contain multiple clock sources and derived clock domains.

```
                Clock Sources
                /     |      \
               /      |       \
          Internal   External  Low-Speed
          Oscillator Crystal   Oscillator
               \      |       /
                \     |      /
                Clock Control
                      |
             +--------+--------+
             |        |        |
             v        v        v
            CPU      AHB      APB
             |        |        |
             v        v        v
          Core Bus  DMA Bus  Peripheral Bus
```

Actual clock trees differ by processor family.

Clock configuration determines:

- CPU frequency.
- Peripheral frequencies.
- Timer behavior.
- UART baud-rate calculations.
- ADC timing.
- USB clock accuracy.
- Low-power operation.

A peripheral driver should not assume a fixed clock frequency unless the architecture explicitly guarantees it.

## **10.2 Clock dependencies**

For example, UART baud rate is derived from a peripheral clock.

A simplified relationship is:

\\[ Baud \approx \frac{f\_{peripheral}}{Divider} \\]

The actual divider formula varies by MCU.

If the clock configuration changes, UART configuration may become invalid.

A robust architecture therefore provides a consistent clock-management mechanism.

## **10.3 Power management**

Power management involves:

- Enabling and disabling peripheral clocks.
- Controlling external power rails.
- Entering sleep modes.
- Entering deep-sleep modes.
- Managing wake-up sources.
- Preserving state across sleep.
- Coordinating peripheral shutdown.

A peripheral should not be disabled while another subsystem is still using it.

A power-management service can coordinate resource transitions.

```
            Application
                 |
                 v
          Power Manager
                 |
       +---------+---------+
       |         |         |
       v         v         v
     UART      Sensor    Display
     Power     Power      Power
       |         |         |
       +---------+---------+
                 |
                 v
          MCU Power Control
```

## **10.4 Pin management**

Pin management includes:

- GPIO mode.
- Alternate function.
- Pull configuration.
- Output type.
- Drive strength.
- Slew rate.
- Analog configuration.
- Interrupt configuration.

A pin manager or BSP configuration should prevent accidental conflicts.

## **10.5 Reset management**

A robust device may distinguish:

- Power-on reset.
- External reset.
- Software reset.
- Watchdog reset.
- Brownout reset.
- Fault-related reset.

Reset-cause information is useful for diagnostics.

For example, a watchdog reset might indicate:

- A deadlocked task.
- A blocked peripheral operation.
- An unhandled state transition.
- A system scheduling failure.

Preserving reset-cause information can help diagnose field failures.

# **11. Communication Driver Architecture**

Communication peripherals deserve careful architectural treatment because they often involve timing, buffers, interrupts, DMA, and multiple software consumers.

## **11.1 UART driver architecture**

```
              Application
                   |
                   v
             UART Service
                   |
          +--------+--------+
          |                 |
          v                 v
     TX Management      RX Management
          |                 |
          v                 v
      TX Buffer          RX Buffer
          |                 |
          v                 v
      UART Driver <---- Interrupts
          |
          v
       UART HAL
          |
          v
      UART Hardware
```

The driver should define:

- Baud rate.
- Data bits.
- Parity.
- Stop bits.
- Flow control.
- Buffer capacity.
- Timeout behavior.
- Error reporting.
- Interrupt behavior.
- DMA behavior.

## **11.2 SPI driver architecture**

SPI supports communication with peripherals such as:

- Flash memory.
- Displays.
- Sensors.
- ADCs.
- DACs.
- Radio transceivers.

The architecture must account for:

- Clock polarity.
- Clock phase.
- Clock frequency.
- Chip-select control.
- Transfer length.
- Full-duplex behavior.
- Device-specific timing.
- Multiple devices sharing a bus.

A bus manager may coordinate multiple SPI devices.

```
             SPI Bus Manager
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Flash     Display   Sensor
        Driver    Driver    Driver
          |         |         |
          +---------+---------+
                    |
                    v
                  SPI1
                    |
                    v
                SPI Hardware
```

Each device may require different SPI settings. The bus manager must safely switch configurations and chip-select states.

## **11.3 I²C driver architecture**

I²C allows multiple addressed devices to share a bus.

The driver must manage:

- Device addressing.
- Start and stop conditions.
- Acknowledgment.
- Clock stretching.
- Bus speed.
- Transaction timeouts.
- Bus errors.
- Recovery procedures.

A device driver should not assume the bus will always be available.

A bus recovery strategy may involve checking line states and performing a documented recovery sequence supported by the hardware and attached devices.

## **11.4 CAN driver architecture**

CAN-based systems require special attention to:

- Message identifiers.
- Arbitration.
- Bit timing.
- Filters.
- Error counters.
- Bus-off states.
- Recovery.
- Message priorities.

A CAN driver should distinguish between a hardware controller's state and the application protocol's state.

## **11.5 Communication abstraction boundaries**

A communication bus interface should generally represent the operations needed by device drivers.

For example:

```
typedef struct
{
    int (*write)(
        uint8_t address,
        const uint8_t *data,
        size_t length
    );

    int (*read)(
        uint8_t address,
        uint8_t *data,
        size_t length
    );

} i2c_interface_t;
```

This is a simplified interface. Real implementations may require combined write-read transactions, register addressing, asynchronous completion, timeout controls, and bus-instance identification.

# **12. Sensor, Actuator, and Storage Drivers**

Device drivers should be designed around the behavior of the physical device rather than merely exposing its registers.

## **12.1 Sensor drivers**

Sensor drivers should account for:

- Device initialization.
- Measurement modes.
- Sampling frequency.
- Conversion delay.
- Calibration.
- Data representation.
- Measurement validity.
- Fault detection.
- Power modes.

A sensor reading should ideally include context.

```
typedef struct
{
    float value;
    uint32_t timestamp_ms;
    uint8_t valid;
    uint8_t sensor_status;

} sensor_measurement_t;
```

This allows higher-level services to distinguish between a fresh valid reading and stale or invalid data.

## **12.2 Actuator drivers**

Actuator drivers manage physical outputs.

Examples include:

- Motors.
- Relays.
- Solenoids.
- LEDs.
- Heaters.
- Pumps.
- Valves.

They should provide explicit safety behavior.

A motor driver might expose:

```
motor_status_t motor_set_speed(
    motor_t *motor,
    int16_t requested_speed
);

motor_status_t motor_stop(
    motor_t *motor
);
```

The driver may enforce:

- Allowed speed range.
- Direction constraints.
- Acceleration limits.
- Fault shutdown.
- Safe startup state.
- Emergency stop behavior.

However, critical safety protections should not rely exclusively on software if the hardware design requires independent protection.

## **12.3 Storage drivers**

Storage drivers need to handle different physical properties.

| Storage type   | Important considerations                     |
| -------------- | -------------------------------------------- |
| Internal flash | Erase sectors, write restrictions, endurance |
| EEPROM         | Write endurance, page boundaries             |
| SPI NOR        | Erase-before-write, sector organization      |
| FRAM           | Fast writes, endurance characteristics       |
| SD card        | Filesystem, variable latency, removal        |
| NAND flash     | Bad blocks, ECC, wear management             |

A generic storage interface should not imply that all storage devices have identical erase and write semantics.

For example, an internal flash device may require sector erasure before programming, while FRAM generally supports different write behavior.

# **13. Configuration Management and Device Trees**

Configuration determines how reusable firmware components are instantiated for a specific product.

Configuration includes:

- MCU selection.
- Board revision.
- Clock frequency.
- Pin assignments.
- Peripheral instances.
- DMA channels.
- Interrupt priorities.
- Sensor addresses.
- Communication parameters.
- Feature selection.
- Memory layout.

## **13.1 Compile-time configuration**

Compile-time configuration is fixed during compilation.

C example:

```
#define BOARD_HAS_DISPLAY       1
#define BOARD_HAS_ETHERNET      0

#define SENSOR_I2C_BUS          I2C1
#define SENSOR_I2C_ADDRESS      0x48
```

Advantages:

- No runtime configuration overhead.
- Easy optimization.
- Simple feature exclusion.

Disadvantages:

- Recompilation required.
- Configuration variants can become difficult to manage.
- Excessive preprocessor use reduces readability.

## **13.2 Runtime configuration**

Runtime configuration allows settings to change without rebuilding the firmware.

Examples:

- Sampling interval.
- Communication endpoint.
- Sensor thresholds.
- Operational modes.
- Logging configuration.

Runtime configuration requires validation and persistence rules.

A configuration system should define:

- Defaults.
- Versioning.
- Validation.
- Integrity checks.
- Migration behavior.
- Recovery from invalid configuration.

## **13.3 Device tree**

Device tree is a hardware-description mechanism widely used in Linux-based systems and some embedded ecosystems.

It describes hardware topology and relationships.

A simplified conceptual example:

```
soc {
    uart1 {
        status = "okay";
        current-speed = 115200;
    };

    i2c1 {
        status = "okay";

        temperature_sensor {
            compatible = "vendor,temp-sensor";
            reg = <0x48>;
        };
    };
};
```

This is illustrative syntax rather than a complete device-tree source file.

Device tree can describe:

- Peripheral availability.
- Register regions.
- Interrupts.
- Clocks.
- GPIO connections.
- Bus relationships.
- Attached devices.

It separates hardware description from much of the driver implementation.

## **13.4 Device tree versus BSP**

| Device tree                                | BSP                                                |
| ------------------------------------------ | -------------------------------------------------- |
| Describes hardware topology and properties | Provides board-specific support and initialization |
| Often declarative                          | May contain code and configuration                 |
| Common in embedded Linux                   | Common in bare-metal and RTOS systems too          |
| Can describe device relationships          | Can implement startup and board services           |

A BSP may use device-tree data, but the two concepts are not identical.

# **14. Driver Testing and Hardware Simulation**

Drivers interact with physical hardware, but they should not be designed so that every test requires a physical board.

A good architecture makes it possible to test important logic independently.

## **14.1 Testing layers**

```
                 Test Strategy
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
   Unit Tests     Integration     Hardware-in-
                      Tests        the-Loop
       |              |              |
       v              v              v
  Host Computer   Target System   Physical Board
```

### **Unit testing**

Test isolated logic such as:

- Sensor value conversion.
- Register decoding.
- Checksum calculation.
- State transitions.
- Configuration validation.
- Error handling.

### **Integration testing**

Test the interaction between:

- Driver and HAL.
- Multiple drivers.
- Service and storage.
- Communication stack and hardware.
- Power manager and peripherals.

### **Hardware-in-the-loop testing**

Test actual firmware against real or simulated hardware inputs and outputs.

This is particularly important for:

- Timing.
- Interrupt behavior.
- DMA.
- Electrical interfaces.
- Power sequencing.
- Real sensor behavior.

## **14.2 Mocking a hardware interface**

Consider a sensor driver that depends on an I²C interface.

A test can provide a mock implementation that returns predetermined register values.

```
            Sensor Driver
                  |
                  v
            I2C Interface
                  |
          +-------+-------+
          |               |
          v               v
      Real I2C         Mock I2C
      Hardware         Test Backend
```

This allows tests to simulate:

- Correct device identification.
- Invalid device identification.
- Communication timeouts.
- Corrupted measurement data.
- Bus failures.
- Unexpected register values.

## **14.3 Fault injection**

Production-quality drivers should be tested under failure conditions.

Examples:

- Device not connected.
- Device removed during operation.
- I²C bus stuck.
- UART framing error.
- SPI timeout.
- DMA transfer failure.
- Sensor returns invalid data.
- External power rail fails.
- Peripheral initialization fails.

The objective is not simply to prove that the driver works under ideal conditions. It is to verify that failures are detected, reported, and handled safely.

## **14.4 Testability as an architectural requirement**

If a driver cannot be tested without its exact hardware, its architecture may have excessive coupling.

Testability should be considered when defining interfaces, not added after the implementation is complete.

# **15. C and Rust Architectural Approaches**

C and Rust can implement similar firmware architectures, but they express boundaries differently.

## **15.1 C architecture**

C commonly uses:

- Header files for interfaces.
- Source files for implementations.
- Structures for driver instances.
- Function pointers for abstraction.
- Explicit initialization functions.
- Static allocation.
- Linker configuration.
- Build-time feature selection.

Example:

```
temperature/
|
+-- temperature.h
+-- temperature.c
+-- temperature_config.h
+-- temperature_test.c
```

The public header exposes the interface, while the source file contains implementation details.

C gives engineers significant control, but many ownership and lifetime constraints must be enforced through design, code review, static analysis, and testing.

## **15.2 Rust architecture**

Rust commonly uses:

- Crates for reusable components.
- Modules for organization.
- Traits for interfaces.
- Ownership and borrowing for resource management.
- Generics for static abstraction.
- Lifetimes for borrowed-resource relationships.
- Feature flags for optional hardware support.
- PAC and HAL crates for microcontroller access.

Conceptual structure:

```
firmware/
|
+-- src/
|   |
|   +-- main.rs
|   |
|   +-- application/
|   |   +-- mod.rs
|   |
|   +-- services/
|   |   +-- storage.rs
|   |   +-- monitoring.rs
|   |
|   +-- drivers/
|   |   +-- sensor.rs
|   |   +-- display.rs
|   |
|   +-- board/
|       +-- mod.rs
|
+-- Cargo.toml
```

## **15.3 Rust traits for hardware interfaces**

A simplified interface might be:

```
trait TemperatureSensor {
    type Error;

    fn read_celsius(
        &mut self
    ) -> Result<f32, Self::Error>;
}
```

A driver can implement this interface.

Higher-level code can use the trait without needing to know the exact sensor implementation.

However, embedded Rust has important design trade-offs:

- Static dispatch through generics can avoid runtime dispatch overhead.
- Trait objects can provide runtime polymorphism but may introduce dynamic dispatch.
- Ownership can prevent many accidental resource-sharing errors.
- Unsafe code is still required at low-level hardware boundaries.
- Hardware timing and interrupt behavior still require careful engineering.

## **15.4 C versus Rust**

| Concern               | C                                       | Rust                                                     |
| --------------------- | --------------------------------------- | -------------------------------------------------------- |
| Register access       | Direct pointer and register definitions | PAC and unsafe register access                           |
| Interface abstraction | Function pointers and structs           | Traits and generics                                      |
| Resource ownership    | Manual conventions                      | Ownership and borrowing                                  |
| Memory safety         | Programmer responsibility               | Strong compile-time guarantees in safe code              |
| Interrupt sharing     | Volatile, atomics, critical sections    | Atomics, critical sections, synchronization abstractions |
| Build system          | Make, CMake, vendor IDEs                | Cargo                                                    |
| FFI                   | Native interoperability                 | Explicit `extern` boundaries                             |
| Portability           | Depends on disciplined interfaces       | Strong type-system support for abstraction               |

Neither language eliminates the need for sound firmware architecture.

# **16. Production Firmware Architecture**

A production firmware architecture must account for the full device lifecycle, not only normal application operation.

## **16.1 Startup sequence**

A simplified startup sequence:

```
              Power Applied
                    |
                    v
             Reset Controller
                    |
                    v
             CPU Reset Handler
                    |
                    v
             Initialize Stack
                    |
                    v
          Initialize Memory / Data
                    |
                    v
           Configure System Clock
                    |
                    v
              Initialize BSP
                    |
                    v
           Initialize Core Services
                    |
                    v
          Initialize Device Drivers
                    |
                    v
          Initialize Application
                    |
                    v
             Start Main Loop
                    |
                    v
             Normal Operation
```

The exact order depends on the MCU startup implementation, runtime, bootloader, and application architecture.

## **16.2 Error handling strategy**

Errors should be classified.

| Error class         | Example                     | Typical response                       |
| ------------------- | --------------------------- | -------------------------------------- |
| Recoverable         | Temporary bus timeout       | Retry or recover bus                   |
| Device fault        | Sensor not responding       | Mark unavailable, report               |
| Configuration error | Invalid clock setting       | Prevent normal startup                 |
| Resource error      | DMA unavailable             | Reject operation or use fallback       |
| Critical fault      | Unsafe actuator condition   | Enter safe state                       |
| System fault        | Memory corruption suspected | Controlled reset or fail-safe response |

Avoid silently ignoring hardware initialization failures.

For example, if the primary safety sensor fails to initialize, the application should not proceed as though the system were fully operational.

## **16.3 Watchdog integration**

A watchdog should be serviced based on system health, not merely because a loop is running.

A production architecture might require confirmation that:

- Critical tasks are progressing.
- Communication services are not permanently blocked.
- Safety monitoring is active.
- Required sensors are functioning.
- System state remains valid.

The watchdog strategy should be designed around system-level failure detection.

## **16.4 Logging and diagnostics**

Useful diagnostic records may include:

- Reset reason.
- Firmware version.
- Hardware revision.
- Driver initialization status.
- Peripheral errors.
- Communication failures.
- Sensor faults.
- Watchdog events.
- Configuration validation errors.

Diagnostics should avoid exposing secrets, credentials, cryptographic keys, or sensitive user information.

## **16.5 Versioning and compatibility**

Production firmware should identify:

- Firmware version.
- Hardware revision.
- Bootloader version.
- Configuration version.
- Driver compatibility.
- Protocol version.

A firmware update should not assume that every hardware board in the field has identical peripheral wiring or capabilities.

# **17. Integrated Reference Architecture**

Consider a connected environmental monitoring device with:

- An MCU.
- Temperature and humidity sensors.
- An external flash chip.
- An LCD.
- A wireless communication module.
- A battery-management subsystem.
- A watchdog.

A suitable architecture might look like this:

```
+------------------------------------------------------+
|                  APPLICATION LAYER                   |
|                                                      |
| Monitoring | Alarm | Display Control | Data Upload   |
+------------------------------------------------------+
                          |
                          v
+------------------------------------------------------+
|                    SERVICE LAYER                     |
|                                                      |
| Sensor Service | Storage Service | Network Service   |
| Power Manager  | Diagnostics     | Configuration     |
+------------------------------------------------------+
                          |
                          v
+------------------------------------------------------+
|                    DEVICE DRIVERS                    |
|                                                      |
| Temperature | Humidity | Flash | LCD | Wireless      |
+------------------------------------------------------+
                          |
                          v
+------------------------------------------------------+
|                    PERIPHERAL HAL                    |
|                                                      |
| I2C | SPI | UART | GPIO | ADC | Timer | DMA          |
+------------------------------------------------------+
                          |
                          v
+------------------------------------------------------+
|                 PROCESSOR ACCESS LAYER               |
|                                                      |
| PAC | Register Access | Interrupts | Clock Control   |
+------------------------------------------------------+
                          |
                          v
+------------------------------------------------------+
|                         BSP                          |
|                                                      |
| Pin Map | Clock Tree | Board Revision | Power Rails  |
| Peripheral Mapping | Startup Configuration           |
+------------------------------------------------------+
                          |
                          v
+------------------------------------------------------+
|                       HARDWARE                       |
|                                                      |
| MCU | Sensors | Flash | LCD | Radio | Battery         |
+------------------------------------------------------+
```

The BSP is shown as a supporting configuration layer rather than a strictly linear dependency. In a real system, BSP configuration can be consumed by several layers.

## **17.1 Example data flow**

```
Temperature Sensor
        |
        v
     I2C HAL
        |
        v
 Temperature Driver
        |
        v
  Sensor Service
        |
        +--------------------+
        |                    |
        v                    v
  Alarm Service        Data Logger
        |                    |
        v                    v
   Application          Storage Service
        |                    |
        v                    v
   LCD Driver            Flash Driver
        |                    |
        v                    v
      LCD               External Flash
```

## **17.2 Example control flow**

```
Application Startup
        |
        v
Initialize BSP
        |
        v
Initialize I2C / SPI / UART
        |
        v
Initialize Sensors
        |
        v
Validate Sensor Identity
        |
        v
Initialize Storage
        |
        v
Initialize Display
        |
        v
Initialize Wireless Module
        |
        v
Validate System State
        |
        v
Enter Monitoring Operation
```

A production system should distinguish required components from optional components. For example, a display failure may permit limited operation, while failure of a critical safety sensor may require a safe shutdown.

# **18. Repository and Project Organization**

A maintainable repository should reflect architectural responsibilities.

One possible organization:

```
embedded-device/
|
+-- app/
|   +-- main.c
|   +-- application.c
|   +-- application.h
|
+-- bsp/
|   +-- board_init.c
|   +-- board_config.h
|   +-- board_pins.h
|
+-- drivers/
|   +-- temperature/
|   +-- humidity/
|   +-- display/
|   +-- external_flash/
|   +-- wireless/
|
+-- hal/
|   +-- gpio/
|   +-- uart/
|   +-- spi/
|   +-- i2c/
|   +-- adc/
|   +-- timer/
|
+-- services/
|   +-- monitoring/
|   +-- storage/
|   +-- communication/
|   +-- diagnostics/
|   +-- power/
|
+-- platform/
|   +-- startup/
|   +-- clock/
|   +-- interrupt/
|   +-- memory/
|
+-- config/
|   +-- board_config.h
|   +-- firmware_config.h
|
+-- tests/
|   +-- unit/
|   +-- integration/
|   +-- hardware/
|
+-- docs/
|   +-- architecture.md
|   +-- hardware_resources.md
|   +-- driver_interfaces.md
|   +-- initialization_sequence.md
|
+-- linker/
+-- scripts/
+-- CMakeLists.txt
+-- README.md
```

A Rust project can organize the same conceptual boundaries through crates and modules.

## **18.1 Architecture documentation**

Every substantial firmware project should document:

1. Hardware architecture.
2. Software architecture.
3. Peripheral allocation.
4. Pin mapping.
5. Clock configuration.
6. Initialization sequence.
7. Driver interfaces.
8. Interrupt ownership.
9. DMA allocation.
10. Error and recovery behavior.
11. Memory layout.
12. Hardware revision compatibility.

These documents are engineering artifacts, not optional administrative work.

# **19. Common Architectural Mistakes**

| Mistake                                       | Consequence                    | Better approach                        |
| --------------------------------------------- | ------------------------------ | -------------------------------------- |
| Register access throughout application code   | Tight hardware coupling        | Centralize low-level access            |
| Drivers directly controlling product behavior | Mixed responsibilities         | Separate drivers and services          |
| Unclear peripheral ownership                  | Resource conflicts             | Define explicit ownership              |
| Hardcoded pin mappings                        | Difficult board migration      | Centralize in BSP                      |
| Hidden blocking operations                    | Unpredictable timing           | Document execution semantics           |
| Global mutable hardware state                 | Concurrency problems           | Use controlled ownership               |
| Generic error codes                           | Difficult diagnosis            | Define meaningful error categories     |
| No initialization dependency plan             | Intermittent startup failures  | Specify startup order                  |
| No driver-level tests                         | Hardware-dependent debugging   | Introduce mock interfaces              |
| Excessive abstraction                         | Complexity without benefit     | Use requirement-driven boundaries      |
| Ignoring hardware revisions                   | Product compatibility failures | Version BSP and configuration          |
| Treating volatile as synchronization          | Race conditions                | Use proper synchronization             |
| Ignoring DMA buffer ownership                 | Data corruption                | Define transfer lifetime and ownership |

# **20. Practical Engineering Exercises**

The following exercises build a complete understanding of firmware architecture.

## **Exercise 1 — Design a GPIO HAL**

Create a GPIO abstraction supporting:

- Input.
- Output.
- Pull-up.
- Pull-down.
- Alternate function.
- Output state.
- Input state.
- Error reporting.

Document which properties are portable and which are MCU-specific.

## **Exercise 2 — Implement an I²C sensor driver**

Create a driver for a simulated temperature sensor.

Required features:

- Device identification.
- Initialization.
- Register reads.
- Register writes.
- Temperature decoding.
- Timeout handling.
- Invalid-data detection.

Use a mock I²C backend for unit testing.

## **Exercise 3 — Create a BSP**

Design two board variants using the same MCU.

Board A:

- Sensor connected to I²C1.
- Display connected to SPI1.
- Debug output on UART1.

Board B:

- Sensor connected to I²C2.
- Display connected to SPI2.
- Debug output on UART2.

The application should use the same logical sensor and display interfaces for both variants.

## **Exercise 4 — Peripheral ownership analysis**

Create a resource allocation table for a device containing:

- Two UARTs.
- Two SPI controllers.
- Three I²C buses.
- Two ADCs.
- Four timers.
- Multiple DMA channels.

Identify conflicts and define sharing policies.

## **Exercise 5 — Driver fault injection**

Test the sensor driver against:

- Missing device.
- Invalid device ID.
- Bus timeout.
- Invalid measurement.
- Interrupted transaction.
- Recovery after temporary failure.

Record the expected driver state after each failure.

## **Exercise 6 — C and Rust architecture comparison**

Implement the same simplified sensor abstraction in C and Rust.

Compare:

- Ownership.
- Error propagation.
- Initialization.
- Mockability.
- Resource sharing.
- Memory allocation.
- Compile-time guarantees.

## **Exercise 7 — Complete device architecture**

Design a monitoring device with:

- MCU.
- Sensors.
- Display.
- External storage.
- Wireless communication.
- Power management.

Produce:

1. Hardware block diagram.
2. Software layer diagram.
3. Peripheral ownership table.
4. Startup sequence.
5. Driver API specifications.
6. Fault-handling strategy.
7. Test plan.

# **21. Chapter 09 Engineering Checklist**

Use this checklist when reviewing an embedded firmware architecture.

### **Architecture**

- Hardware and application responsibilities are separated.
- Module boundaries are documented.
- Dependencies flow through intentional interfaces.
- High-level services avoid unnecessary register-level access.
- Abstraction complexity is justified.

### **PAC, HAL, and drivers**

- Register definitions match the hardware reference manual.
- Peripheral access is centralized.
- HAL behavior and limitations are documented.
- Drivers have explicit initialization and shutdown behavior.
- Driver errors are distinguishable.
- Blocking and asynchronous behavior are documented.

### **BSP and hardware configuration**

- Board initialization is centralized.
- Pin assignments are documented.
- Clock configuration is documented.
- Board revisions are supported explicitly.
- Power and reset behavior are defined.
- Peripheral allocation conflicts are checked.

### **Ownership and concurrency**

- Every peripheral has a defined owner.
- Shared resources have a coordination strategy.
- DMA buffer ownership is explicit.
- Interrupt and task interactions are documented.
- Shared state uses appropriate synchronization.

### **Testing and production**

- Driver logic can be tested independently.
- Hardware failures are tested.
- Startup failures are handled.
- Reset causes are recorded where appropriate.
- Firmware and hardware versions are identifiable.
- Diagnostic information is available without exposing secrets.

# **22. Key Terminology**

| Term                  | Meaning                                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------------------------- |
| Firmware architecture | Organization of software controlling embedded hardware                                                  |
| PAC                   | Peripheral Access Crate; typed peripheral register access in Rust                                       |
| HAL                   | Hardware Abstraction Layer                                                                              |
| BSP                   | Board Support Package                                                                                   |
| Device driver         | Software controlling a particular peripheral or external device                                         |
| Register map          | Description of hardware registers and their fields                                                      |
| MMIO                  | Memory-Mapped Input/Output                                                                              |
| CMSIS                 | Arm Cortex Microcontroller Software Interface Standard                                                  |
| Device tree           | Declarative description of hardware topology and configuration                                          |
| Peripheral ownership  | Designation of the software component responsible for a hardware resource                               |
| Pin multiplexing      | Selection of a pin's hardware function                                                                  |
| DMA                   | Direct Memory Access                                                                                    |
| HIL                   | Hardware-in-the-Loop testing                                                                            |
| Dependency inversion  | Design principle in which high-level logic depends on abstractions rather than concrete implementations |
| Fault injection       | Deliberately introducing failures to test system behavior                                               |

# **23. Further Study and Technical References**

The following are useful primary resources for deepening the subject:

1. [Arm CMSIS documentation](https://arm-software.github.io/CMSIS_6/latest/?utm_source=chatgpt.com) — Cortex-M software interfaces and supporting components.
2. [The Embedded Rust Book](https://docs.rust-embedded.org/book/?utm_source=chatgpt.com) — Embedded Rust architecture and development.
3. [embedded-hal documentation](https://docs.rs/embedded-hal/latest/embedded_hal/?utm_source=chatgpt.com) — Portable hardware abstraction interfaces in Rust.
4. [embedded-hal-async documentation](https://docs.rs/embedded-hal-async/latest/embedded_hal_async/?utm_source=chatgpt.com) — Asynchronous embedded hardware interfaces.
5. [Linux device tree documentation](https://www.kernel.org/doc/html/latest/devicetree/?utm_source=chatgpt.com) — Device-tree concepts and hardware descriptions.
6. [Linux driver API documentation](https://www.kernel.org/doc/html/latest/driver-api/?utm_source=chatgpt.com) — Driver architecture and operating-system integration.
7. [FreeRTOS documentation](https://www.freertos.org/Documentation/RTOS_book.html?utm_source=chatgpt.com) — RTOS integration and peripheral-driver considerations.

# **24. Chapter Summary**

Firmware architecture establishes the boundaries between hardware and software. It determines how peripherals are accessed, how devices are controlled, how board-specific details are represented, and how higher-level application behavior remains independent of low-level hardware implementation.

The key distinctions are:

- **PAC:** exposes processor and peripheral registers.
- **HAL:** provides reusable interfaces for peripheral operations.
- **Device driver:** implements the behavior of a particular device.
- **BSP:** captures board-specific configuration and initialization.
- **Service layer:** coordinates reusable system-level functionality.
- **Application layer:** implements product behavior.

A robust architecture also requires explicit resource ownership, well-defined initialization order, clock and power management, error handling, hardware-aware abstractions, and testable interfaces.

The most important architectural lesson is that abstraction should improve control over complexity without hiding the physical realities of embedded hardware.

## **Volume II — Progress**

**Embedded Systems Engineering**

Chapter completed

# **9 / 24**

chapters completed

**37.5%**

9 completed

15 remaining

**Completed chapters**

1. Foundations and Intellectual Principles of Embedded Systems Engineering
2. Electrical and Electronic Engineering Foundations
3. Signals, Sensors, Actuators, and Data Acquisition
4. Digital Logic, Computer Architecture, and Processor Design
5. Microcontrollers, SoCs, Buses, and Peripheral Architectures
6. Memory Systems, Boot Processes, and Hardware Initialization
7. Embedded C and Low-Level Systems Programming
8. Embedded Rust, Memory Safety, and Hardware Abstraction
9. Firmware Architecture, Drivers, HALs, and Board Support Packages

## **Next — Chapter 10: Interrupts, Concurrency, and Real-Time Fundamentals**

The next chapter will cover:

1. Interrupt theory and processor exception models.
2. Interrupt vectors, priorities, nesting, and preemption.
3. ISR design and execution constraints.
4. Polling, interrupts, and event-driven architectures.
5. Concurrency and shared-state hazards.
6. Race conditions, atomicity, and critical sections.
7. Mutexes, semaphores, queues, and synchronization.
8. DMA and interrupt coordination.
9. Real-time systems and deadline-driven execution.
10. Latency, jitter, WCET, and response-time analysis.
11. Priority inversion and scheduling concerns.
12. Bare-metal concurrency patterns in C and Rust.
13. Timing measurement, tracing, and real-time debugging.