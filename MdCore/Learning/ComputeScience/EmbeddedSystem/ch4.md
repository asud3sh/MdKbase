# **Volume II — Embedded Systems Engineering**

COMPREHENSIVE ENGINEERING REFERENCE · CHAPTER 04 OF 24

# **Chapter 04 — Digital Logic, Computer Architecture, and Processor Design**

From Boolean algebra and digital circuits to CPU architecture, instruction execution, memory hierarchy, processor microarchitecture, and the hardware foundations of embedded computing.

## **Chapter objectives**

Digital logic and computer architecture explain how electronic circuits represent information, perform calculations, store state, and execute instructions.

Every embedded processor ultimately operates through digital circuits implementing logical operations and sequential state transitions.

This chapter builds the connection between:

- Mathematical logic.
- Binary number systems.
- Digital electronics.
- Combinational and sequential circuits.
- Registers and finite-state machines.
- Processor architecture.
- Instruction execution.
- Memory systems.
- Microarchitecture.
- Embedded processor design.

By the end, you should understand how a processor executes machine instructions at the hardware level and how these foundations influence firmware performance, memory usage, timing, and reliability.

# **1. Foundations of digital logic**

## **1.1 What is digital logic?**

Digital logic is the engineering discipline concerned with circuits that process information represented using discrete values.

The most common representation is binary:

\\[ \boxed{0,\\;1} \\]

A binary digit is called a bit.

Digital systems use combinations of bits to represent:

- Numbers.
- Instructions.
- Addresses.
- Characters.
- Sensor readings.
- Control signals.
- System states.
- Communication messages.

A digital circuit uses physical electrical states to represent logical values.

For example:

| Logical value | Possible electrical interpretation |
| ------------- | ---------------------------------- |
| 0             | LOW voltage                        |
| 1             | HIGH voltage                       |

The exact voltage ranges depend on the electrical technology and logic family.

For a hypothetical 3.3 V logic system:

- LOW might be recognized below a specified input-low threshold.
- HIGH might be recognized above a specified input-high threshold.

The region between those thresholds may be undefined.

Therefore, digital logic does not mean that physical voltages are perfectly limited to exactly zero and the supply voltage.

## **1.2 Why binary?**

Binary representation is particularly suitable for electronic systems because it allows circuits to distinguish between two logical states.

Advantages include:

- Relatively straightforward implementation.
- Good noise tolerance when voltage margins are respected.
- Natural representation of switching devices.
- Convenient logical operations.
- Efficient storage and processing.
- Compatibility with Boolean algebra.

A transistor can be controlled to operate as a switching element, helping implement binary logic.

## **1.3 Bit, nibble, byte, and word**

| Unit        | Size                   |
| ----------- | ---------------------- |
| Bit         | 1 bit                  |
| Nibble      | 4 bits                 |
| Byte        | 8 bits                 |
| Half-word   | Commonly 16 bits       |
| Word        | Architecture-dependent |
| Double word | Commonly 32 bits       |
| Quad word   | Commonly 64 bits       |

The term *word* is architecture-dependent. A processor with a 32-bit natural register width may be described as a 32-bit processor, while another may use 64-bit general-purpose registers.

A byte is conventionally eight bits in modern computing.

# **2. Number systems and binary arithmetic**

A processor must represent numbers, addresses, instructions, and data.

The major number systems used in digital computing are:

- Binary.
- Decimal.
- Octal.
- Hexadecimal.

## **2.1 Decimal number system**

Decimal uses ten symbols:

\\[ 0,1,2,3,4,5,6,7,8,9 \\]

It is a positional number system with base 10.

For example:

\\[ 472=4(10^2)+7(10^1)+2(10^0) \\]

## **2.2 Binary number system**

Binary uses two symbols:

\\[ 0,\\;1 \\]

Its base is 2.

For example:

\\[ 1011_2 \\]

Expanding by positional weights:

\\[ 1(2^3)+0(2^2)+1(2^1)+1(2^0) \\]

\\[ =8+0+2+1 \\]

\\[ \boxed{1011_2=11\_{10}} \\]

### **Binary place values**

| Position | 7   | 6  | 5  | 4  | 3 | 2 | 1 | 0 |
| -------- | --- | -- | -- | -- | - | - | - | - |
| Weight   | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

## **2.3 Decimal to binary conversion**

Repeatedly divide the decimal number by two and record the remainders.

Example: convert 45 to binary.

| Division | Quotient | Remainder |
| -------- | -------- | --------- |
| 45 / 2   | 22       | 1         |
| 22 / 2   | 11       | 0         |
| 11 / 2   | 5        | 1         |
| 5 / 2    | 2        | 1         |
| 2 / 2    | 1        | 0         |
| 1 / 2    | 0        | 1         |

Read the remainders from bottom to top:

\\[ \boxed{45\_{10}=101101_2} \\]

## **2.4 Hexadecimal number system**

Hexadecimal uses sixteen symbols:

\\[ 0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F \\]

Where:

| Hex | Decimal |
| --- | ------- |
| A   | 10      |
| B   | 11      |
| C   | 12      |
| D   | 13      |
| E   | 14      |
| F   | 15      |

One hexadecimal digit represents four binary bits.

| Binary | Hex |
| ------ | --- |
| 0000   | 0   |
| 0001   | 1   |
| 0010   | 2   |
| 0011   | 3   |
| 0100   | 4   |
| 0101   | 5   |
| 0110   | 6   |
| 0111   | 7   |
| 1000   | 8   |
| 1001   | 9   |
| 1010   | A   |
| 1011   | B   |
| 1100   | C   |
| 1101   | D   |
| 1110   | E   |
| 1111   | F   |

Example:

\\[ 11010110_2 \\]

Group into four-bit blocks:

\\[ 1101\quad0110 \\]

Convert:

\\[ \boxed{D6\_{16}} \\]

Hexadecimal is widely used in embedded engineering because it provides a compact representation of binary values.

Examples:

```
0x00    Zero
0x0F    Fifteen
0x10    Sixteen
0xFF    255
0x100   256
0xFFFF  65535
```

Common applications:

- Memory addresses.
- Register values.
- Bit masks.
- Machine instructions.
- Debugger output.
- Firmware dumps.
- Hardware configuration.

## **2.5 Octal number system**

Octal uses eight symbols:

\\[ 0,1,2,3,4,5,6,7 \\]

Each octal digit represents three binary bits.

For example:

\\[ 111101_2=75_8 \\]

Octal is less common in modern embedded development than hexadecimal, but it remains useful in some historical and specialized contexts.

# **3. Binary arithmetic**

## **3.1 Binary addition**

Binary addition follows four fundamental rules:

| Operation | Result |
| --------- | ------ |
| 0 + 0     | 0      |
| 0 + 1     | 1      |
| 1 + 0     | 1      |
| 1 + 1     | 10     |

The last operation produces a carry.

Example:

```
      1011
    + 0110
    ------
     10001
```

Therefore:

\\[ 11+6=17 \\]

## **3.2 Binary subtraction**

Fundamental rules:

| Operation | Result          |
| --------- | --------------- |
| 0 − 0     | 0               |
| 1 − 0     | 1               |
| 1 − 1     | 0               |
| 0 − 1     | Borrow required |

Example:

```
      1101
    - 0101
    ------
      1000
```

\\[ 13-5=8 \\]

## **3.3 Binary multiplication**

Binary multiplication uses the same principle as decimal multiplication.

```
       101
     x 011
     -----
       101
      1010
     00000
     -----
      1111
```

\\[ 5\times3=15 \\]

## **3.4 Binary division**

Binary division follows the same long-division principle as decimal division.

In processor hardware, division may be implemented through iterative algorithms, specialized arithmetic units, or software routines.

Not every small microcontroller has a hardware division unit.

# **4. Signed and unsigned integer representation**

An embedded system must represent both non-negative and negative numbers.

## **4.1 Unsigned integers**

An unsigned N-bit integer represents:

\\[ 0 \leq x \leq 2^N-1 \\]

For 8 bits:

\\[ 0\leq x\leq255 \\]

For 16 bits:

\\[ 0\leq x\leq65535 \\]

For 32 bits:

\\[ 0\leq x\leq4294967295 \\]

## **4.2 Signed integers**

A common representation is two's complement.

An N-bit two's-complement integer has the range:

\\[ \boxed{-2^{N-1}\leq x\leq2^{N-1}-1} \\]

For 8 bits:

\\[ -128\leq x\leq127 \\]

The most significant bit has negative weight.

For an 8-bit number:

\\[ b_7b_6b_5b_4b_3b_2b_1b_0 \\]

Its value is:

\\[ -128b_7+64b_6+32b_5+16b_4+ 8b_3+4b_2+2b_1+b_0 \\]

## **4.3 Two's-complement negative values**

To obtain the negative representation:

1. Invert all bits.
2. Add one.

Example: represent -5 in 8 bits.

Positive five:

```
00000101
```

Invert:

```
11111010
```

Add one:

```
11111011
```

Therefore:

\\[ \boxed{-5=11111011_2} \\]

## **4.4 Why two's complement?**

Advantages:

- Addition and subtraction share similar hardware.
- Only one representation of zero.
- Efficient arithmetic.
- Straightforward sign extension.
- Natural binary overflow behavior.

## **4.5 Overflow**

Overflow occurs when the result of an arithmetic operation cannot be represented within the available bit width.

Example using unsigned 8-bit arithmetic:

\\[ 255+1=256 \\]

But the maximum representable value is 255.

The stored result wraps modulo 256:

\\[ 256\bmod256=0 \\]

In binary:

```
11111111
       +1
--------
00000000
```

For signed two's-complement arithmetic, overflow has different interpretation.

Example:

\\[ 127+1 \\]

The 8-bit result is:

```
01111111
       +1
--------
10000000
```

This bit pattern represents -128, not +128.

### **Embedded programming implications**

Integer overflow can affect:

- Sensor calculations.
- Buffer sizes.
- Array indexing.
- Timing calculations.
- Financial calculations.
- Communication packet lengths.
- Motor-control algorithms.

C and C++ have language-specific rules around signed overflow, while unsigned arithmetic is defined modulo \\(2^N\\). Rust provides checked, wrapping, overflowing, and saturating arithmetic operations.

A developer must understand the target language's semantics rather than assuming all integer overflow behaves identically.

# **5. Fixed-point and floating-point representation**

## **5.1 Fixed-point arithmetic**

Fixed-point representation stores numbers as integers with an implied scaling factor.

For example, represent a temperature of 23.75°C using a scale factor of 100:

\\[ StoredValue=23.75\times100=2375 \\]

The actual value is recovered through:

\\[ Temperature=\frac{2375}{100}=23.75 \\]

Advantages:

- Predictable execution.
- Often efficient on small MCUs.
- No need for hardware floating-point support.
- Useful for deterministic control algorithms.

Limitations:

- Scaling must be managed carefully.
- Intermediate overflow is possible.
- Precision depends on selected scaling.
- Division and multiplication may require careful handling.

## **5.2 Q-format representation**

A fixed-point number may be represented using a Q-format.

For example, Q15 commonly refers to a signed 16-bit representation with 15 fractional bits:

\\[ x=\frac{stored}{2^{15}} \\]

The representable range is approximately:

\\[ -1\leq x<1 \\]

Q-format naming conventions can vary, so the integer and fractional bit counts should always be specified explicitly.

## **5.3 Floating-point representation**

Floating-point numbers represent values using:

- Sign.
- Exponent.
- Significand (fraction).

A simplified representation:

\\[ x=(-1)^s\times m\times2^e \\]

IEEE 754 defines widely used binary floating-point formats.

| Format   | Total bits | Approximate precision        |
| -------- | ---------- | ---------------------------- |
| Binary16 | 16         | 11 significant binary digits |
| Binary32 | 32         | 24 significant binary digits |
| Binary64 | 64         | 53 significant binary digits |

The precision includes the implicit leading significand bit for normalized binary32 and binary64 numbers.

### **Floating-point limitations**

Floating-point arithmetic can introduce:

- Rounding error.
- Loss of precision.
- Overflow.
- Underflow.
- Non-finite values such as NaN and infinity.

For example, many decimal fractions cannot be represented exactly in binary floating-point.

Therefore:

\\[ 0.1+0.2 \\]

May not produce an exactly represented 0.3.

## **5.4 Fixed-point versus floating-point**

| Factor               | Fixed-point              | Floating-point                            |
| -------------------- | ------------------------ | ----------------------------------------- |
| Hardware requirement | Basic integer arithmetic | FPU helpful                               |
| Dynamic range        | Limited by scaling       | Generally larger                          |
| Precision            | Explicitly controlled    | Relative precision                        |
| Determinism          | Often easier to bound    | Depends on implementation                 |
| Complexity           | Scaling management       | Numerical analysis                        |
| Typical application  | Small MCU control        | Signal processing, scientific computation |

The best choice depends on processor capabilities, timing requirements, accuracy requirements, and engineering constraints.

# **6. Boolean algebra**

Boolean algebra is the mathematical foundation of digital logic.

It operates on binary variables.

A Boolean variable can take one of two values:

\\[ A\in\\{0,1\\} \\]

Boolean algebra provides operations used to design and simplify digital circuits.

## **6.1 Fundamental operations**

Three basic operations are:

- AND.
- OR.
- NOT.

### **AND operation**

\\[ Y=A\cdot B \\]

Output is 1 only when both inputs are 1.

| A | B | Y |
| - | - | - |
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

### **OR operation**

\\[ Y=A+B \\]

Output is 1 when at least one input is 1.

| A | B | Y |
| - | - | - |
| 0 | 0 | 0 |
| 0 | 1 | 1 |
| 1 | 0 | 1 |
| 1 | 1 | 1 |

### **NOT operation**

\\[ Y=\overline A \\]

| A | Y |
| - | - |
| 0 | 1 |
| 1 | 0 |

## **6.2 Derived logic operations**

### **NAND**

\\[ Y=\overline{A\cdot B} \\]

### **NOR**

\\[ Y=\overline{A+B} \\]

### **XOR**

\\[ Y=A\oplus B \\]

XOR outputs 1 when the inputs differ.

| A | B | XOR |
| - | - | --- |
| 0 | 0 | 0   |
| 0 | 1 | 1   |
| 1 | 0 | 1   |
| 1 | 1 | 0   |

### **XNOR**

\\[ Y=\overline{A\oplus B} \\]

XNOR outputs 1 when the inputs are equal.

## **6.3 Logic gate symbols and behavior**

[What Is a Logic Gate? Types, Truth Tables, Symbols and Applications - Aetrix](https://images.openai.com/static-rsc-4/FGg1P30mUavqJgflmqqwylbbpXTcOL-gUvjJpJLnWsscE2iSfoVxTYkPzAgStwxWVqRuWaeVXkhIfM-nFcIJt1-qxViEmd3sKmNhA4uoNlb9NEnIXjRENeOdvOcQVtVhq1wqbAcmvOf5hy3gl3Ebqg6hLVx6qZyDLO3rSqd8HUQ?purpose=inline)

[aetrixelec.com](https://www.aetrixelec.com/postdetail/what-is-a-logic-gate-types-truth-tables-symbols-and-applications?utm_source=chatgpt.com)

| Gate | Function                 | Common application             |
| ---- | ------------------------ | ------------------------------ |
| AND  | All conditions required  | Enable logic                   |
| OR   | Any condition sufficient | Alarm aggregation              |
| NOT  | Inverts a signal         | Active-low control             |
| NAND | Inverted AND             | Universal logic implementation |
| NOR  | Inverted OR              | Universal logic implementation |
| XOR  | Difference detection     | Adders, parity                 |
| XNOR | Equality detection       | Comparators                    |

## **6.4 Universal gates**

NAND and NOR are called universal gates because any Boolean function can be implemented using only NAND gates or only NOR gates.

For example, using NAND:

NOT:

\\[ \overline A=A\ NAND\ A \\]

AND:

\\[ A\cdot B=(A\ NAND\ B)\ NAND\ (A\ NAND\ B) \\]

OR:

\\[ A+B=(A\ NAND\ A)\ NAND\ (B\ NAND\ B) \\]

This property is important in logic synthesis and hardware implementation.

# **7. Boolean algebra laws and simplification**

Digital circuits can be simplified by applying Boolean identities.

## **7.1 Identity laws**

\\[ A+0=A \\]

\\[ A\cdot1=A \\]

## **7.2 Null laws**

\\[ A+1=1 \\]

\\[ A\cdot0=0 \\]

## **7.3 Idempotent laws**

\\[ A+A=A \\]

\\[ A\cdot A=A \\]

## **7.4 Complement laws**

\\[ A+\overline A=1 \\]

\\[ A\cdot\overline A=0 \\]

## **7.5 Double negation**

\\[ \overline{\overline A}=A \\]

## **7.6 Commutative laws**

\\[ A+B=B+A \\]

\\[ AB=BA \\]

## **7.7 Associative laws**

\\[ (A+B)+C=A+(B+C) \\]

\\[ (AB)C=A(BC) \\]

## **7.8 Distributive laws**

\\[ A(B+C)=AB+AC \\]

\\[ A+BC=(A+B)(A+C) \\]

## **7.9 Absorption laws**

\\[ A+AB=A \\]

\\[ A(A+B)=A \\]

## **7.10 De Morgan's laws**

Two especially important identities:

\\[ \boxed{\overline{A+B}=\overline A\cdot\overline B} \\]

\\[ \boxed{\overline{AB}=\overline A+\overline B} \\]

These laws allow a circuit to be transformed into equivalent forms.

## **7.11 Why logic simplification matters**

Simplifying a Boolean expression can reduce:

- Number of gates.
- Propagation delay.
- Power consumption.
- Circuit area.
- Wiring complexity.
- Design cost.

For example:

\\[ F=A+AB \\]

Using absorption:

\\[ \boxed{F=A} \\]

The entire circuit can be replaced by a direct connection.

# **8. Combinational logic circuits**

A combinational circuit is a digital circuit whose outputs depend only on its current inputs.

It does not retain an internal history of previous input values.

Mathematically:

\\[ Y=f(X) \\]

## **8.1 General architecture**

```
      Input Signals
            |
            v
     +--------------+
     | Combinational|
     |    Logic     |
     +--------------+
            |
            v
      Output Signals
```

Examples:

- Adders.
- Subtractors.
- Multiplexers.
- Demultiplexers.
- Encoders.
- Decoders.
- Comparators.
- Logic units.

## **8.2 Half adder**

A half adder adds two one-bit inputs.

Inputs:

- A.
- B.

Outputs:

- Sum.
- Carry.

Equations:

\\[ Sum=A\oplus B \\]

\\[ Carry=A\cdot B \\]

Truth table:

| A | B | Sum | Carry |
| - | - | --- | ----- |
| 0 | 0 | 0   | 0     |
| 0 | 1 | 1   | 0     |
| 1 | 0 | 1   | 0     |
| 1 | 1 | 0   | 1     |

## **8.3 Full adder**

A full adder adds three one-bit values:

- A.
- B.
- Carry-in.

Outputs:

- Sum.
- Carry-out.

Equations:

\\[ Sum=A\oplus B\oplus C\_{in} \\]

\\[ C\_{out}=AB+AC\_{in}+BC\_{in} \\]

A full adder can be constructed from two half adders and an OR gate.

## **8.4 Multi-bit adders**

Multiple full adders can be connected to create an N-bit adder.

```
 A0 B0       A1 B1       A2 B2       A3 B3
  |  |        |  |        |  |        |  |
  v  v        v  v        v  v        v  v
+------+     +------+     +------+     +------+
| FA 0 |---->| FA 1 |---->| FA 2 |---->| FA 3 |
+------+     +------+     +------+     +------+
   |            |            |            |
  S0           S1           S2           S3
```

The carry propagates from one stage to the next.

This is called a ripple-carry adder.

Its main disadvantage is propagation delay, because each stage may need to wait for the previous carry.

## **8.5 Carry-lookahead adders**

Carry-lookahead designs calculate carry information using generate and propagate terms.

For bit \\(i\\):

\\[ G_i=A_iB_i \\]

\\[ P_i=A_i\oplus B_i \\]

Then:

\\[ C\_{i+1}=G_i+P_iC_i \\]

By calculating multiple carries more directly, a carry-lookahead structure can reduce delay compared with a simple ripple-carry adder, at the cost of additional logic.

## **8.6 Multiplexer**

A multiplexer selects one of several input signals and routes it to an output.

A 2-to-1 multiplexer has:

- Data inputs A and B.
- Select input S.
- Output Y.

\\[ Y=\overline SA+SB \\]

```
       A ----+
             |
             v
          +------+
          | MUX  |------ Y
          +------+
             ^
             |
       B ----+
             |
             S
```

Applications:

- Selecting data sources.
- Sharing processing hardware.
- Register input selection.
- ADC channel selection.
- Bus routing.

## **8.7 Demultiplexer**

A demultiplexer routes one input to one of several outputs according to a selection signal.

It is commonly used in:

- Address decoding.
- Device selection.
- Control signal distribution.

## **8.8 Decoder**

A decoder converts an encoded input into a set of output signals.

A 2-to-4 decoder has two inputs and four outputs.

| A | B | Y0 | Y1 | Y2 | Y3 |
| - | - | -- | -- | -- | -- |
| 0 | 0 | 1  | 0  | 0  | 0  |
| 0 | 1 | 0  | 1  | 0  | 0  |
| 1 | 0 | 0  | 0  | 1  | 0  |
| 1 | 1 | 0  | 0  | 0  | 1  |

Applications:

- Memory address decoding.
- Peripheral selection.
- Instruction decoding.
- Display control.

## **8.9 Encoder**

An encoder performs the reverse conceptual transformation: it converts one active input among multiple inputs into a binary representation.

Priority encoders resolve cases where multiple inputs are active.

Applications:

- Interrupt prioritization.
- Keypad encoding.
- Input selection.

## **8.10 Comparators**

A digital comparator determines relationships between binary values.

For two inputs A and B, common outputs are:

- A greater than B.
- A equal to B.
- A less than B.

Applications:

- Threshold detection.
- Address matching.
- Control logic.
- Arithmetic units.

# **9. Sequential logic circuits**

Unlike combinational circuits, sequential circuits depend on both current inputs and stored state.

Their behavior can be represented as:

\\[ State\_{next}=f(State\_{current},Input) \\]

Outputs may depend on the current state, inputs, or both.

Sequential logic is fundamental to memory, counters, registers, and processors.

## **9.1 Latches**

A latch is a level-sensitive storage element.

Its output can respond to input changes while its enable condition is active.

A basic SR latch has:

- Set input.
- Reset input.
- Q output.
- Complementary output.

The exact invalid input combination depends on whether the latch uses NAND or NOR implementation.

## **9.2 Flip-flops**

A flip-flop is an edge-triggered storage element.

It updates its stored value at a specified clock edge.

Common types:

- D flip-flop.
- JK flip-flop.
- T flip-flop.
- SR flip-flop.

### **D flip-flop**

A D flip-flop captures the value at D on the active clock edge.

```
           +---------+
D -------->| D       |
CLK ------>| CLK   Q |------ Q
           |         |
           +---------+
```

Conceptually:

\\[ Q\_{next}=D \\]

At the active clock edge.

## **9.3 Clock signals**

A clock is a periodic timing reference used to coordinate sequential circuit operation.

```
CLK: __|‾‾|__|‾‾|__|‾‾|__|‾‾|__
```

Important clock parameters:

- Frequency.
- Period.
- Duty cycle.
- Jitter.
- Skew.
- Rise time.
- Fall time.

Clock period:

\\[ T=\frac{1}{f} \\]

For a 100 MHz clock:

\\[ T=\frac{1}{100\times10^6} \\]

\\[ T=10ns \\]

## **9.4 Registers**

A register is a group of flip-flops used to store a multi-bit value.

An 8-bit register stores eight bits.

```
        8-bit Register
    +--------------------+
D0->|                    |->Q0
D1->|                    |->Q1
D2->|                    |->Q2
D3->|                    |->Q3
D4->|                    |->Q4
D5->|                    |->Q5
D6->|                    |->Q6
D7->|                    |->Q7
    +--------------------+
```

Registers are used throughout a processor to hold:

- Operands.
- Addresses.
- Instruction information.
- Intermediate calculations.
- Control information.
- System state.

## **9.5 Counters**

A counter is a sequential circuit that changes its stored value according to a clock or event.

Types:

- Up counter.
- Down counter.
- Up/down counter.
- Ring counter.
- Johnson counter.
- Modulo-N counter.

Applications:

- Timers.
- Event counting.
- Frequency division.
- PWM generation.
- Digital clocks.
- Communication timing.

## **9.6 Shift registers**

A shift register moves stored bits in a specified direction.

Operations include:

- Shift left.
- Shift right.
- Serial input.
- Parallel input.
- Serial output.
- Parallel output.

Applications:

- Serial-to-parallel conversion.
- Parallel-to-serial conversion.
- Data buffering.
- Communication interfaces.
- Digital delay lines.

# **10. Finite-state machines**

A finite-state machine (FSM) is a mathematical model of a system with a finite number of states and defined transitions.

An FSM is widely used in embedded firmware and digital hardware.

## **10.1 FSM components**

A finite-state machine has:

- States.
- Inputs.
- Outputs.
- Transition rules.
- Initial state.

Example: a simple traffic-light controller.

```
       +---------+
       |  GREEN  |
       +---------+
            |
         Timeout
            |
            v
       +---------+
       | YELLOW  |
       +---------+
            |
         Timeout
            |
            v
       +---------+
       |   RED   |
       +---------+
            |
         Timeout
            |
            +------> GREEN
```

## **10.2 Moore machine**

In a Moore machine, output depends only on the current state.

\\[ Output=g(State) \\]

## **10.3 Mealy machine**

In a Mealy machine, output depends on the current state and current input.

\\[ Output=g(State,Input) \\]

### **Comparison**

| Property              | Moore                        | Mealy                           |
| --------------------- | ---------------------------- | ------------------------------- |
| Output dependency     | State                        | State and input                 |
| Output timing         | Typically changes with state | Can change with input           |
| State requirements    | Sometimes more states        | Sometimes fewer states          |
| Glitch considerations | Often simpler                | Requires careful input handling |

## **10.4 FSM implementation in firmware**

A simple embedded state machine can be represented as:

```
typedef enum {
    STATE_IDLE,
    STATE_MEASURING,
    STATE_PROCESSING,
    STATE_TRANSMITTING,
    STATE_ERROR
} system_state_t;

static system_state_t state = STATE_IDLE;

void system_update(void)
{
    switch (state) {
        case STATE_IDLE:
            if (measurement_requested()) {
                state = STATE_MEASURING;
            }
            break;

        case STATE_MEASURING:
            if (measurement_complete()) {
                state = STATE_PROCESSING;
            }
            break;

        case STATE_PROCESSING:
            if (processing_complete()) {
                state = STATE_TRANSMITTING;
            }
            break;

        case STATE_TRANSMITTING:
            if (transmission_complete()) {
                state = STATE_IDLE;
            }
            break;

        case STATE_ERROR:
            handle_error();
            break;
    }
}
```

This is a simplified conceptual implementation. Real firmware must consider timeouts, event ownership, concurrency, error recovery, and safe transitions.

## **10.5 Why FSMs matter in embedded systems**

FSMs help manage:

- Peripheral drivers.
- Communication protocols.
- Motor-control sequences.
- Bootloaders.
- Power-management states.
- User interfaces.
- Device provisioning.
- Fault recovery.

A well-designed FSM makes behavior explicit and easier to test.

# **11. Timing and synchronization in digital circuits**

Digital circuits do not respond instantaneously.

Physical propagation delays affect when signals become valid.

## **11.1 Propagation delay**

Propagation delay is the time required for a change at a circuit input to affect its output.

Different gates and circuit paths have different delays.

In a combinational path, the total delay depends on the sequence of logic elements and their electrical loading.

## **11.2 Setup time**

Setup time is the minimum duration that input data must remain stable before the active clock edge.

## **11.3 Hold time**

Hold time is the minimum duration that input data must remain stable after the active clock edge.

```
                Clock Edge
                    |
                    v
Data: ------- stable region --------
          <----->|<----->
          Setup   Hold
```

If setup or hold requirements are violated, a flip-flop may enter metastability.

## **11.4 Metastability**

Metastability occurs when a storage element receives a transition near its sampling event and temporarily enters an uncertain electrical state.

The output may take longer than normal to resolve to a valid logic level.

Metastability is particularly relevant when transferring signals between unrelated clock domains.

## **11.5 Clock-domain crossing**

Clock-domain crossing (CDC) occurs when data or control signals move between circuits operating under different clock domains.

Common approaches include:

- Two-flip-flop synchronizers for suitable single-bit control signals.
- Handshake protocols.
- Asynchronous FIFOs.
- Gray-coded pointers.
- Properly constrained CDC logic.

A two-flip-flop synchronizer reduces the probability that metastability propagates into downstream logic, but it does not eliminate the physical phenomenon.

For multi-bit data, independently synchronizing each bit is generally insufficient because different bits may be captured inconsistently.

## **11.6 Clock jitter and skew**

Clock jitter is variation in clock timing over time.

Clock skew is the difference in arrival time of a clock signal at different circuit locations.

Both affect timing margins.

## **11.7 Maximum operating frequency**

A synchronous circuit's maximum clock frequency is constrained by the longest relevant register-to-register path.

A simplified timing condition is:

\\[ T\_{clk}\geq T\_{clk\\\_to\\\_Q} + T\_{comb} + T\_{setup} + T\_{skew} \\]

Where:

- \\(T\_{clk\\\_to\\\_Q}\\): register clock-to-output delay.
- \\(T\_{comb}\\): combinational logic delay.
- \\(T\_{setup}\\): destination setup time.
- \\(T\_{skew}\\): effective clock-skew contribution under the chosen timing convention.

Therefore:

\\[ f\_{max}\leq\frac{1}{T\_{minimum}} \\]

This relationship is fundamental to digital timing analysis.

# **12. Digital logic families and transistor-level foundations**

Digital logic circuits are implemented using semiconductor devices.

## **12.1 CMOS logic**

CMOS stands for Complementary Metal-Oxide-Semiconductor.

It uses complementary PMOS and NMOS transistors.

CMOS technology is widely used in:

- Microcontrollers.
- Microprocessors.
- SRAM.
- Digital logic.
- Application processors.
- SoCs.

Advantages:

- Low static power in ideal steady-state conditions.
- High integration density.
- Broad operating-voltage options across different processes.
- Suitable for complex digital systems.

Real CMOS systems still consume power due to leakage, switching, clock networks, and internal capacitances.

## **12.2 CMOS inverter**

A CMOS inverter uses:

- PMOS transistor connected toward the supply.
- NMOS transistor connected toward ground.

```
           VDD
            |
          PMOS
            |
Input ------+------ Output
            |
          NMOS
            |
           GND
```

When input is LOW:

- PMOS conducts.
- NMOS is off.
- Output is HIGH.

When input is HIGH:

- PMOS is off.
- NMOS conducts.
- Output is LOW.

## **12.3 Dynamic power consumption**

A simplified CMOS dynamic power model is:

\\[ \boxed{P\_{dynamic}=\alpha C V^2 f} \\]

Where:

- \\(\alpha\\): switching activity factor.
- \\(C\\): effective capacitance.
- \\(V\\): supply voltage.
- \\(f\\): switching frequency.

This equation explains why reducing voltage can significantly reduce dynamic power.

If voltage is reduced by half while other factors remain unchanged:

\\[ P\_{new}=0.25P\_{old} \\]

This is an idealized comparison. Actual systems also include leakage and other power components.

## **12.4 Leakage power**

Transistors consume some power even when not actively switching.

Leakage depends on:

- Semiconductor process.
- Supply voltage.
- Temperature.
- Device architecture.
- Operating state.

Leakage becomes particularly important in modern high-density chips and battery-powered devices.

## **12.5 TTL and CMOS logic families**

TTL (Transistor-Transistor Logic) is a historical and still relevant logic family in some hardware contexts.

CMOS has become dominant for many modern digital systems.

Important interface considerations:

- Input thresholds.
- Output drive strength.
- Supply voltage.
- Noise margins.
- Rise and fall times.
- Fan-out.
- Compatibility between logic families.

Never assume that two digital devices are electrically compatible simply because both use binary signaling.

# **13. Processor architecture fundamentals**

A processor is a digital system designed to execute instructions.

It typically contains:

- Control unit.
- Arithmetic Logic Unit.
- Register file.
- Instruction decoder.
- Program counter.
- Internal buses.
- Memory interface.
- Interrupt and exception logic.

## **13.1 General processor architecture**

```
                +-------------------------+
                |       PROCESSOR         |
                |                         |
                |   +-----------------+   |
                |   |  Control Unit   |   |
                |   +-----------------+   |
                |            |            |
                |   +-----------------+   |
                |   | Instruction     |   |
                |   | Decoder         |   |
                |   +-----------------+   |
                |            |            |
                |   +-----------------+   |
                |   | Register File   |   |
                |   +-----------------+   |
                |            |            |
                |   +-----------------+   |
                |   | ALU             |   |
                |   +-----------------+   |
                |            |            |
                |   +-----------------+   |
                |   | Internal Bus    |   |
                |   +-----------------+   |
                +-------------+-----------+
                              |
                              v
                         Memory System
```

## **13.2 Arithmetic Logic Unit**

The ALU performs arithmetic and logical operations.

Typical operations:

- Addition.
- Subtraction.
- AND.
- OR.
- XOR.
- NOT.
- Comparison.
- Shift.
- Rotate.

The ALU may update condition flags such as:

- Zero.
- Negative.
- Carry.
- Overflow.

The exact flag set depends on the processor architecture.

## **13.3 Control unit**

The control unit coordinates instruction execution.

It manages:

- Instruction decoding.
- Operand selection.
- Register operations.
- ALU control.
- Memory access.
- Branch decisions.
- Exception handling.

## **13.4 Register file**

The register file provides fast storage directly accessible to the processor.

Common register categories:

- General-purpose registers.
- Stack pointer.
- Link register.
- Program counter.
- Status register.
- Control registers.
- Floating-point registers.

Registers are much faster to access than external memory.

## **13.5 Program counter**

The Program Counter (PC) holds the address associated with the next instruction to execute, subject to architecture-specific details.

During normal sequential execution, the PC advances through instruction addresses.

Branches and exceptions may change the execution address.

## **13.6 Instruction register**

An instruction register or equivalent internal pipeline storage holds the instruction being processed.

In modern pipelined CPUs, instruction information may be distributed across several internal stages rather than stored in one simple architectural register.

# **14. The instruction execution cycle**

A processor executes machine instructions through a sequence of operations.

A simplified model is:

1. Fetch.
2. Decode.
3. Execute.
4. Memory access.
5. Write-back.

```
       +---------+
       |  FETCH  |
       +---------+
            |
            v
       +---------+
       | DECODE  |
       +---------+
            |
            v
       +---------+
       | EXECUTE |
       +---------+
            |
            v
       +---------+
       | MEMORY  |
       +---------+
            |
            v
       +---------+
       | WRITEBACK|
       +---------+
            |
            v
       Next Instruction
```

## **14.1 Fetch**

The processor obtains an instruction from memory or an instruction cache.

## **14.2 Decode**

The instruction decoder identifies:

- Operation type.
- Source registers.
- Destination register.
- Immediate values.
- Addressing mode.
- Control flow behavior.

## **14.3 Execute**

The ALU or another execution unit performs the required operation.

## **14.4 Memory access**

Load and store instructions access the memory system.

Some instructions do not require a data-memory operation.

## **14.5 Write-back**

The processor stores the result in a register or another destination.

## **14.6 Example: adding two values**

Consider a conceptual instruction:

```
ADD R3, R1, R2
```

Meaning:

\\[ R3=R1+R2 \\]

Suppose:

\\[ R1=10 \\]

\\[ R2=20 \\]

After execution:

\\[ R3=30 \\]

The hardware must:

1. Fetch the instruction.
2. Decode the operation and register fields.
3. Read R1 and R2.
4. Perform addition in the ALU.
5. Write the result to R3.
6. Update appropriate status flags if required.

Actual instruction syntax and execution behavior depend on the processor ISA.

# **15. Instruction Set Architecture**

Instruction Set Architecture (ISA) defines the programmer-visible interface between software and the processor.

It specifies:

- Machine instructions.
- Register architecture.
- Data types.
- Addressing modes.
- Memory-access behavior.
- Exception model.
- Privilege architecture.
- Instruction encoding.
- Memory ordering rules.

An ISA is different from microarchitecture.

## **15.1 ISA versus microarchitecture**

| ISA                                   | Microarchitecture                       |
| ------------------------------------- | --------------------------------------- |
| Defines the instruction interface     | Defines internal implementation         |
| Visible to software and compilers     | Mostly hidden from application software |
| Defines registers and instructions    | Defines pipelines and execution units   |
| Defines architectural behavior        | Implements that behavior                |
| Can be shared by different processors | Can vary significantly                  |

Two processors can implement the same ISA but have different performance, power consumption, and internal design.

## **15.2 RISC architecture**

RISC means Reduced Instruction Set Computer.

Typical characteristics:

- Relatively regular instruction formats.
- Load/store memory architecture.
- Register-oriented computation.
- Simpler decoding in many implementations.
- Compiler-friendly instruction design.

Examples of RISC ISA families include:

- ARM.
- RISC-V.
- MIPS.
- SPARC.

## **15.3 CISC architecture**

CISC means Complex Instruction Set Computer.

Traditional characteristics include:

- Rich instruction sets.
- Multiple addressing modes.
- More complex instruction decoding.
- Variable-length instruction formats in some architectures.
- Instructions capable of performing multiple conceptual operations.

x86 is a prominent CISC ISA family.

Modern x86 processors commonly decode complex architectural instructions into simpler internal operations called micro-operations.

## **15.4 RISC versus CISC**

| Characteristic     | RISC                            | CISC                                  |
| ------------------ | ------------------------------- | ------------------------------------- |
| Instruction design | Often more regular              | Often more complex                    |
| Encoding           | Often fixed or regular          | May be variable length                |
| Memory operations  | Commonly load/store             | May allow richer memory operands      |
| Decoder complexity | Often simpler                   | Often more complex                    |
| Compiler role      | Important                       | Important                             |
| Implementation     | Can be simple or highly complex | Can be highly optimized and pipelined |

The distinction is not a universal performance ranking. Modern processor implementations blur many historical differences.

# **16. Addressing modes and instruction formats**

Addressing modes determine how an instruction identifies its operands.

Common addressing modes include:

### **Immediate addressing**

The value is embedded in the instruction.

```
MOV R0, #10
```

Conceptually:

\\[ R0=10 \\]

### **Register addressing**

The operand is stored in a register.

```
ADD R0, R1, R2
```

### **Direct addressing**

The instruction identifies a memory location directly or through an encoded address.

### **Indirect addressing**

A register or memory location contains the address of the operand.

### **Register-offset addressing**

An address is calculated using a base register and an offset.

```
LDR R0, [R1, #4]
```

Conceptually, load data from address:

\\[ R1+4 \\]

Actual instruction syntax depends on the ISA.

### **PC-relative addressing**

An address is calculated relative to the program counter.

This is common in branches and position-independent code.

## **16.1 Instruction encoding**

A machine instruction is represented as bits.

A simplified instruction format might contain:

```
+----------+----------+----------+------------+
| Opcode   | Dest Reg | Src Reg  | Immediate  |
+----------+----------+----------+------------+
```

The fields identify the operation and operands.

Real architectures have their own instruction formats, encoding rules, and extension mechanisms.

# **17. Memory architecture and hierarchy**

Memory systems provide storage for instructions, data, and system state.

Processors use a hierarchy because different memory technologies offer different combinations of speed, capacity, cost, and persistence.

## **17.1 Memory hierarchy**

```
              FASTEST
                 |
                 v
          +-------------+
          | Registers   |
          +-------------+
                 |
          +-------------+
          | L1 Cache    |
          +-------------+
                 |
          +-------------+
          | L2 Cache    |
          +-------------+
                 |
          +-------------+
          | L3 Cache    |
          +-------------+
                 |
          +-------------+
          | Main RAM    |
          +-------------+
                 |
          +-------------+
          | Flash / SSD |
          +-------------+
                 |
                 v
              SLOWEST
```

Not every microcontroller or processor has every level.

Many small MCUs have no cache, while more capable application processors commonly use multi-level caches.

## **17.2 Registers**

Registers are the fastest storage resources directly available to the CPU.

They have limited capacity and are used for immediate computation.

## **17.3 SRAM**

Static Random Access Memory (SRAM) stores data using bistable circuit structures.

Characteristics:

- Volatile.
- Fast.
- No refresh required in normal operation.
- Higher area per bit than DRAM in typical implementations.

Embedded applications commonly use SRAM for:

- Stack.
- Heap.
- Global variables.
- Buffers.
- Runtime state.

## **17.4 DRAM**

Dynamic Random Access Memory stores information using capacitor-based cells.

Characteristics:

- Volatile.
- Requires periodic refresh.
- High density.
- Common in application processors and larger systems.

Many small microcontrollers do not require external DRAM.

## **17.5 Flash memory**

Flash is non-volatile memory.

It retains data when power is removed.

Common uses:

- Firmware storage.
- Bootloaders.
- Configuration.
- Persistent application data.
- Filesystems.

Important characteristics:

- Erase-before-write behavior.
- Finite program/erase endurance.
- Erase granularity.
- Programming granularity.
- Retention characteristics.
- Write and erase latency.

## **17.6 ROM and mask ROM**

Read-Only Memory historically refers to memory intended for fixed or rarely changed contents.

Mask ROM is programmed during manufacturing.

It is still relevant in some specialized hardware designs.

## **17.7 EEPROM**

Electrically Erasable Programmable Read-Only Memory allows non-volatile data updates.

Applications:

- Device configuration.
- Calibration values.
- Small persistent state.
- Identification data.

Some microcontrollers emulate EEPROM using flash.

## **17.8 Memory comparison**

| Memory    | Volatile? | Typical use           | Important characteristic              |
| --------- | --------- | --------------------- | ------------------------------------- |
| Registers | Yes       | CPU operands          | Very fast                             |
| SRAM      | Yes       | Runtime data          | Fast, no refresh                      |
| DRAM      | Yes       | Main memory           | Requires refresh                      |
| Flash     | No        | Firmware and storage  | Erase/program constraints             |
| EEPROM    | No        | Persistent small data | Byte or page-oriented behavior varies |
| ROM       | No        | Fixed contents        | Not normally rewritten                |

# **18. Address spaces and memory mapping**

## **18.1 Address space**

An address space defines the set of addresses that a processor or software component can access under a particular execution model.

A 32-bit address representation has:

\\[ 2^{32} \\]

possible address values.

This corresponds to 4 GiB of byte-addressable address space when every address identifies one byte.

A 64-bit address representation theoretically has:

\\[ 2^{64} \\]

possible address values, although actual processors commonly implement fewer physical address bits.

## **18.2 Memory-mapped I/O**

Many microcontrollers expose hardware peripherals through memory addresses.

This is called Memory-Mapped I/O (MMIO).

A peripheral register can be accessed using an address just like memory.

Example:

```
0x40000000   Peripheral region
0x40001000   GPIO registers
0x40002000   UART registers
0x40003000   Timer registers
```

These are illustrative addresses, not a real device memory map.

A simplified memory map:

```
+---------------------------+
| Flash                     |
| Firmware                  |
| Vector Table              |
+---------------------------+
| SRAM                      |
| Stack / Heap / Data       |
+---------------------------+
| Peripheral Registers      |
| GPIO / UART / SPI / I2C   |
+---------------------------+
| System Control Space      |
| Interrupt / Clock Control |
+---------------------------+
```

## **18.3 Why MMIO matters**

Firmware uses MMIO to:

- Configure GPIO.
- Start ADC conversions.
- Control timers.
- Configure communication interfaces.
- Enable interrupts.
- Access DMA controllers.

The processor's memory access instructions become the mechanism for controlling hardware.

## **18.4 Volatile access**

In C, `volatile` is commonly used for memory-mapped hardware registers because the value can change outside ordinary program execution.

Example:

```
#define GPIO_STATUS (*(volatile unsigned int *)0x40001000u)

unsigned int status = GPIO_STATUS;
```

This is illustrative only. Real hardware code should use the vendor's device headers and the exact register definition, width, access permissions, and memory ordering requirements.

Important distinction:

`volatile` does not provide:

- Atomicity.
- Mutual exclusion.
- General thread synchronization.
- Cache coherency.
- Complete memory-ordering guarantees.

Those concerns require appropriate language and architecture mechanisms.

# **19. Cache memory and locality**

Cache memory stores copies of recently or frequently accessed information closer to the processor.

The purpose is to reduce average memory-access latency.

## **19.1 Temporal locality**

If data is accessed recently, it may be accessed again soon.

Example:

A loop repeatedly uses the same variable.

## **19.2 Spatial locality**

If a memory location is accessed, nearby memory locations may also be accessed soon.

Example:

Sequentially iterating through an array.

## **19.3 Cache hit and miss**

- Cache hit: required data is available in the cache.
- Cache miss: required data must be obtained from a lower level of memory.

Average Memory Access Time (AMAT) can be approximated as:

\\[ AMAT=HitTime+MissRate\times MissPenalty \\]

For multiple cache levels, the calculation becomes more complex.

## **19.4 Cache organization**

Common cache organizations:

- Direct-mapped.
- Fully associative.
- Set-associative.

### **Direct-mapped cache**

Each memory block maps to exactly one cache location.

### **Fully associative cache**

A memory block may be placed in any cache line.

### **Set-associative cache**

A memory block maps to one set but can occupy any available way within that set.

## **19.5 Cache coherency and embedded systems**

Some embedded processors use caches that interact with DMA.

A common problem occurs when:

1. The CPU modifies data in its cache.
2. DMA accesses RAM directly.
3. DMA sees stale RAM contents rather than the latest cached data.

The reverse can also occur when DMA writes RAM but the CPU continues reading stale cached data.

Solutions depend on the processor and memory architecture:

- Cache clean operations.
- Cache invalidate operations.
- Non-cacheable memory regions.
- Coherent interconnects.
- Correct buffer alignment.
- Appropriate memory barriers.

This topic is especially important in high-performance embedded systems and embedded Linux.

# **20. Bus architectures and interconnection systems**

A processor communicates with memory and peripherals through interconnection structures.

## **20.1 Basic bus components**

A traditional bus may contain:

- Address lines.
- Data lines.
- Control lines.

```
                 CPU
                  |
       +----------+----------+
       |          |          |
       v          v          v
    Address     Data       Control
      Bus        Bus         Bus
       |          |          |
       +----------+----------+
                  |
           System Interconnect
                  |
       +----------+----------+
       |          |          |
       v          v          v
     RAM       Flash      Peripherals
```

## **20.2 Address bus**

Identifies the location involved in a memory or peripheral operation.

## **20.3 Data bus**

Carries the information being transferred.

## **20.4 Control bus**

Carries signals that coordinate transactions.

Examples:

- Read.
- Write.
- Enable.
- Ready.
- Interrupt.
- Bus request.
- Bus grant.

## **20.5 Parallel versus serial communication**

Parallel communication transfers multiple bits simultaneously using multiple signal lines.

Serial communication transfers bits sequentially over fewer lines.

Parallel buses may offer high throughput but create routing, synchronization, and signal-integrity challenges as speeds increase.

Serial interconnects are common in modern systems because they can provide high performance with fewer external signal lines.

## **20.6 AMBA architecture**

AMBA (Advanced Microcontroller Bus Architecture) is an important family of on-chip interconnect specifications associated with Arm-based SoC design.

Common interfaces include:

- APB: Advanced Peripheral Bus.
- AHB: Advanced High-performance Bus.
- AXI: Advanced eXtensible Interface.
- ACE: AXI Coherency Extensions in relevant systems.

### **APB**

APB is commonly used for simpler, lower-bandwidth peripheral connections.

Examples:

- UART registers.
- GPIO configuration.
- Timer control registers.

### **AHB**

AHB supports higher-performance transfers and is used in various embedded interconnect designs.

### **AXI**

AXI is a more advanced interface supporting high-performance and pipelined communication.

It is commonly used in sophisticated SoCs, FPGA systems, and accelerator architectures.

# **21. Processor microarchitecture**

Microarchitecture describes how a processor internally implements its ISA.

Two processors implementing the same ISA may differ substantially in:

- Pipeline depth.
- Execution units.
- Branch prediction.
- Cache architecture.
- Issue width.
- Out-of-order execution.
- Power management.
- Memory subsystem.

## **21.1 Single-cycle processor**

A simplified single-cycle processor completes each instruction in one clock cycle.

Advantages:

- Conceptually simple.
- Straightforward control model.

Limitations:

- Clock period must accommodate the longest instruction path.
- Poor resource utilization.
- Limited performance potential.

## **21.2 Multi-cycle processor**

A multi-cycle processor executes an instruction over several clock cycles.

Different instruction types may use different numbers of cycles.

Advantages:

- Hardware resources can be reused.
- Shorter clock period may be possible.
- Better hardware efficiency than a basic single-cycle implementation.

## **21.3 Pipelining**

Pipelining divides instruction execution into stages so multiple instructions can be processed concurrently at different stages.

```
Cycle:      1       2       3       4       5

Instr 1:   Fetch   Decode  Execute  Memory  Writeback
Instr 2:           Fetch   Decode   Execute Memory
Instr 3:                   Fetch    Decode  Execute
Instr 4:                            Fetch   Decode
```

A common illustrative five-stage pipeline is:

1. IF — Instruction Fetch.
2. ID — Instruction Decode.
3. EX — Execute.
4. MEM — Memory Access.
5. WB — Write Back.

Pipelining improves throughput, but does not necessarily reduce the latency of one individual instruction.

## **21.4 Pipeline hazards**

A pipeline hazard prevents an instruction from executing in its intended cycle.

Three major types:

### **Structural hazards**

Two operations need the same hardware resource at the same time.

### **Data hazards**

An instruction depends on the result of an earlier instruction.

Example:

```
ADD R1, R2, R3
SUB R4, R1, R5
```

The second instruction depends on the first instruction's result.

### **Control hazards**

The processor cannot immediately determine the next instruction address because of a branch or control-flow change.

## **21.5 Hazard handling**

Common techniques:

- Pipeline stalls.
- Data forwarding.
- Register renaming.
- Branch prediction.
- Speculative execution.
- Instruction scheduling.
- Out-of-order execution.

These mechanisms are more common in sophisticated application processors than in simple microcontrollers.

## **21.6 Branch prediction**

Branch prediction estimates which direction a conditional branch will take.

Correct prediction helps maintain pipeline utilization.

Incorrect prediction can require discarding speculative work and restarting execution from the correct path.

## **21.7 Out-of-order execution**

An out-of-order processor may execute instructions when their operands and execution resources are available, rather than strictly in program order.

The processor preserves architectural correctness through mechanisms such as:

- Register renaming.
- Reorder buffers.
- Reservation stations.
- In-order retirement.

This can improve performance by exploiting instruction-level parallelism.

# **22. Processor performance engineering**

## **22.1 Clock frequency**

Clock frequency indicates the number of clock cycles per second.

\\[ f=\frac{1}{T} \\]

A higher frequency does not necessarily mean higher overall application performance.

Performance also depends on:

- Instructions per cycle.
- Memory latency.
- Pipeline behavior.
- Cache efficiency.
- Branch behavior.
- Compiler optimization.
- Workload characteristics.

## **22.2 Instructions per cycle**

IPC measures the average number of instructions completed per clock cycle.

\\[ IPC=\frac{Instructions}{Cycles} \\]

## **22.3 CPU execution time**

A useful performance equation is:

\\[ \boxed{ CPU\ Time= Instruction\ Count \times CPI \times Clock\ Cycle\ Time } \\]

Where:

\\[ CPI=\frac{Cycles}{Instructions} \\]

Since:

\\[ Clock\ Cycle\ Time=\frac{1}{Clock\ Frequency} \\]

We can write:

\\[ CPU\ Time= \frac{Instruction\ Count\times CPI} {Clock\ Frequency} \\]

This equation explains why processor performance depends on more than frequency alone.

## **22.4 Example**

Suppose:

- Instruction count = 10 million.
- Average CPI = 2.
- Clock frequency = 100 MHz.

Then:

\\[ CPU\ Time= \frac{10,000,000\times2}{100,000,000} \\]

\\[ \boxed{CPU\ Time=0.2s} \\]

This assumes the stated instruction count and CPI represent the complete execution workload.

## **22.5 Amdahl's law**

Amdahl's law describes the maximum benefit from accelerating only part of a workload.

\\[ Speedup= \frac{1} {(1-P)+\frac{P}{S}} \\]

Where:

- \\(P\\): fraction of execution time improved.
- \\(S\\): speedup of that fraction.

If 80% of execution time is accelerated by a factor of 4:

\\[ Speedup= \frac{1}{0.2+\frac{0.8}{4}} \\]

\\[ =\frac{1}{0.4} \\]

\\[ \boxed{2.5} \\]

Even a large improvement in one part of a system may produce a limited total improvement.

## **22.6 Embedded performance metrics**

Embedded performance engineering often considers:

- Interrupt latency.
- Worst-case execution time.
- Memory access latency.
- Context-switch time.
- DMA throughput.
- Power per operation.
- Code size.
- RAM consumption.
- Startup time.
- Real-time deadline compliance.

Average execution time alone is often insufficient for real-time systems.

# **23. Processor architectures used in embedded systems**

## **23.1 Microcontroller architecture**

A microcontroller commonly integrates:

- CPU core.
- SRAM.
- Flash.
- GPIO.
- Timers.
- ADC.
- Communication peripherals.
- Interrupt controller.
- Clock circuitry.

```
+--------------------------------------+
|            MICROCONTROLLER           |
|                                      |
|  +-------------+                     |
|  | CPU Core    |                     |
|  +-------------+                     |
|                                      |
|  +-------------+  +----------------+ |
|  | Flash       |  | SRAM           | |
|  +-------------+  +----------------+ |
|                                      |
|  +-------------+  +----------------+ |
|  | GPIO        |  | Timers         | |
|  +-------------+  +----------------+ |
|                                      |
|  +-------------+  +----------------+ |
|  | ADC / DAC   |  | UART / SPI /   | |
|  |             |  | I2C / CAN      | |
|  +-------------+  +----------------+ |
|                                      |
|  +-------------+                     |
|  | DMA / NVIC  |                     |
|  +-------------+                     |
+--------------------------------------+
```

## **23.2 Microprocessor architecture**

A microprocessor commonly contains the CPU core and relies on external or separate components for some system resources.

Depending on the device, it may require:

- External DRAM.
- External flash.
- Power-management IC.
- External peripheral controllers.

Modern microprocessors may also integrate many functions that were historically external.

## **23.3 System-on-Chip**

An SoC integrates multiple processing and system components into a single chip.

Possible components:

- CPU cores.
- GPU.
- DSP.
- Neural processing unit.
- Memory controllers.
- Peripheral controllers.
- Security engines.
- Multimedia engines.
- High-speed interconnects.

## **23.4 DSP architecture**

Digital Signal Processors are designed to accelerate signal-processing workloads.

Common characteristics:

- Efficient multiply-accumulate operations.
- Specialized addressing modes.
- Circular buffers.
- Saturating arithmetic.
- SIMD operations.
- Specialized memory structures.

Applications:

- Audio processing.
- Communications.
- Motor control.
- Radar.
- Sensor fusion.

## **23.5 GPU architecture**

A GPU is designed to perform many operations in parallel.

Applications include:

- Graphics.
- Image processing.
- Scientific computation.
- Machine learning.
- Parallel workloads.

Embedded GPUs are used in advanced vision and robotics systems.

## **23.6 NPU architecture**

A Neural Processing Unit is specialized for machine-learning workloads.

Common operations include:

- Matrix multiplication.
- Convolution.
- Vector operations.
- Quantized neural-network execution.

Applications:

- Object detection.
- Image classification.
- Speech processing.
- Embedded AI.

# **24. Interrupt architecture and exception handling**

Interrupts allow a processor to respond to events that require attention.

Examples:

- Timer expiration.
- UART data reception.
- GPIO input change.
- ADC conversion completion.
- DMA transfer completion.
- Hardware fault.

## **24.1 Interrupt request flow**

```
        Hardware Event
              |
              v
       Interrupt Request
              |
              v
       Interrupt Controller
              |
              v
       CPU Interrupt Entry
              |
              v
       Save Required State
              |
              v
       Execute ISR
              |
              v
       Restore State
              |
              v
       Resume Execution
```

## **24.2 Interrupt Service Routine**

An Interrupt Service Routine (ISR) handles an interrupt.

Good ISR design principles:

- Keep execution short.
- Avoid unnecessary blocking.
- Avoid lengthy calculations.
- Avoid uncontrolled dynamic allocation.
- Protect shared data appropriately.
- Acknowledge or clear the interrupt source correctly.
- Defer longer processing to a task or main loop when possible.

## **24.3 Interrupt priority**

Processors and interrupt controllers often support prioritized interrupts.

Higher-priority events may preempt lower-priority execution, depending on configuration and architecture.

Interrupt priority design must consider:

- Criticality.
- Latency requirements.
- Nesting.
- Stack consumption.
- Shared resources.
- Maximum blocking time.

## **24.4 Exceptions versus interrupts**

An interrupt is generally associated with an external or peripheral event.

An exception is generally associated with an event arising during processor execution, such as:

- Undefined instruction.
- Memory access fault.
- Arithmetic exception, where supported.
- Privilege violation.
- System call.

Terminology differs across architectures, and some architectures classify interrupts within their broader exception model.

# **25. ARM, RISC-V, and embedded processor ecosystems**

These architectures are particularly important in modern embedded development.

## **25.1 Arm architecture**

Arm develops processor architectures and related intellectual property used by many semiconductor vendors.

Important concepts:

- Arm instruction set architectures.
- Cortex-M.
- Cortex-R.
- Cortex-A.
- TrustZone.
- Memory protection.
- Interrupt architecture.
- Debug architecture.

### **Cortex-M**

Designed for microcontroller and deeply embedded applications.

Typical applications:

- Industrial controllers.
- IoT devices.
- Consumer electronics.
- Sensors.
- Motor-control systems.

### **Cortex-R**

Designed for real-time and safety-oriented applications.

Typical domains include:

- Automotive.
- Industrial control.
- Storage controllers.

### **Cortex-A**

Designed for application-processing environments.

Typical applications:

- Embedded Linux.
- Android-based devices.
- Multimedia systems.
- Edge computing.

## **25.2 RISC-V**

RISC-V is an open-standard instruction set architecture.

It supports extensibility through defined base instruction sets and extensions.

Common concepts include:

- RV32.
- RV64.
- Integer extensions.
- Multiplication and division extensions.
- Atomic operations.
- Floating-point extensions.
- Compressed instructions.
- Privileged architecture.

The open ISA model allows a broader ecosystem of processor implementations and research.

## **25.3 ARM versus RISC-V**

| Dimension          | Arm                                     | RISC-V                              |
| ------------------ | --------------------------------------- | ----------------------------------- |
| Architecture model | Proprietary ISA ecosystem               | Open-standard ISA                   |
| Ecosystem maturity | Extensive commercial ecosystem          | Growing rapidly                     |
| Processor options  | Broad vendor ecosystem                  | Broadening implementation ecosystem |
| Extensions         | Architecture-defined extensions         | Standard and custom extensions      |
| Embedded usage     | Very widespread                         | Increasing adoption                 |
| Customization      | Depends on licensing and implementation | Flexible implementation model       |

This is an architectural comparison, not a judgment that one ecosystem is universally superior.

## **25.4 Other embedded architectures**

Other relevant processor families include:

- AVR.
- PIC.
- MSP430.
- Xtensa.
- MIPS.
- Power Architecture.
- SuperH.
- ARC.
- OpenRISC.

Their relevance depends on the device, application, vendor ecosystem, and product lifecycle.

# **26. Hardware description languages and digital design**

Digital logic can be described at the hardware level using specialized languages.

These are different from conventional software programming languages.

## **26.1 Verilog**

Verilog is a hardware description language used to describe digital circuits.

Example:

```
module half_adder (
    input  wire a,
    input  wire b,
    output wire sum,
    output wire carry
);

assign sum   = a ^ b;
assign carry = a & b;

endmodule
```

This describes hardware behavior, rather than a conventional sequence of software instructions.

## **26.2 SystemVerilog**

SystemVerilog extends Verilog with additional capabilities for:

- Design.
- Verification.
- Assertions.
- Testbenches.
- Object-oriented verification methodologies.

## **26.3 VHDL**

VHDL is another hardware description language widely used in digital hardware design.

It supports:

- Behavioral descriptions.
- Structural descriptions.
- RTL descriptions.
- Simulation.
- Synthesis.

## **26.4 RTL design**

Register Transfer Level (RTL) describes how data moves between registers and what operations are performed on that data during clocked cycles.

Example conceptual operation:

\\[ R3\leftarrow R1+R2 \\]

An RTL design describes the registers, combinational logic, and control signals required to implement this operation.

## **26.5 FPGA and ASIC**

### **FPGA**

A Field-Programmable Gate Array is a reconfigurable digital hardware device.

It contains programmable logic resources and interconnections.

Applications:

- Hardware prototyping.
- Signal processing.
- Custom controllers.
- Hardware acceleration.
- Interface bridging.

### **ASIC**

An Application-Specific Integrated Circuit is designed for a particular application or product class.

Advantages:

- High integration.
- Potentially lower unit cost at sufficient production volume.
- Potentially high performance and energy efficiency.

Limitations:

- High development cost.
- Long development cycles.
- Limited post-manufacturing flexibility.

## **26.6 CPU versus FPGA versus ASIC**

| Property        | CPU                    | FPGA                    | ASIC                           |
| --------------- | ---------------------- | ----------------------- | ------------------------------ |
| Execution model | Instruction execution  | Configurable hardware   | Fixed hardware                 |
| Flexibility     | Software programmable  | Hardware reconfigurable | Limited after fabrication      |
| Development     | Firmware/software      | HDL and hardware design | Full chip design               |
| Parallelism     | Architecture-dependent | Highly configurable     | Application-specific           |
| Unit economics  | Depends on chip        | Depends on device       | Often attractive at volume     |
| Typical role    | General computation    | Custom hardware         | Specialized production silicon |

# **27. Security foundations at the processor level**

Digital logic and processor architecture also form the foundation of hardware security.

## **27.1 Privilege levels**

Processors may implement multiple privilege levels.

These separate:

- Application code.
- Operating-system kernel.
- Hypervisor.
- Secure execution environments.
- Machine-mode firmware.

The number and meaning of privilege levels depend on the architecture.

## **27.2 Memory protection**

Memory protection mechanisms restrict access to selected memory regions.

Examples:

- MPU: Memory Protection Unit.
- MMU: Memory Management Unit.
- Page tables.
- Privilege-based access controls.
- Execute-never permissions.

An MPU commonly provides region-based access protection.

An MMU supports virtual memory translation and more sophisticated memory-management capabilities.

## **27.3 Secure execution**

Hardware security architectures may provide:

- Secure boot support.
- Protected key storage.
- Hardware cryptographic acceleration.
- Trusted execution environments.
- Secure debug controls.
- Device identity mechanisms.

These mechanisms are relevant to embedded devices, secure terminals, industrial controllers, and connected devices.

## **27.4 Side-channel considerations**

Physical behavior can reveal information about internal computation.

Potential channels include:

- Power consumption.
- Electromagnetic emissions.
- Timing.
- Cache behavior.
- Fault response.

Sensitive systems may require hardware and software countermeasures.

# **28. Practical processor architecture example**

Consider a microcontroller controlling a motor using encoder feedback.

## **28.1 Hardware structure**

```
              +----------------------+
              |     Microcontroller  |
              |                      |
              |  +----------------+  |
Encoder A --->|  | Timer / Counter|  |
Encoder B --->|  +----------------+  |
              |          |           |
              |          v           |
              |  +----------------+  |
              |  | CPU Core       |  |
              |  +----------------+  |
              |          |           |
              |          v           |
              |  +----------------+  |
              |  | Control Logic  |  |
              |  +----------------+  |
              |          |           |
              |          v           |
              |  +----------------+  |
PWM Output <--|  | Timer / PWM    |  |
              |  +----------------+  |
              +----------------------+
                         |
                         v
                    Motor Driver
                         |
                         v
                       Motor
```

## **28.2 Data path**

1. Encoder pulses arrive at GPIO or timer input pins.
2. Hardware timer counts pulses.
3. CPU reads the counter.
4. Firmware estimates motor speed.
5. Control algorithm calculates the required correction.
6. PWM peripheral updates the output.
7. Motor driver changes motor power.
8. Encoder feedback continues.

## **28.3 Why hardware peripherals matter**

Without hardware timers, firmware might need to count pulses manually using interrupts.

That approach can create substantial CPU overhead and timing uncertainty at high pulse rates.

Hardware counters and capture peripherals allow the processor to delegate timing-sensitive operations to dedicated circuits.

This is a central principle of embedded engineering:

**Use hardware peripherals for precise, repetitive, timing-sensitive operations, and use firmware for configuration, coordination, and higher-level decisions.**

# **29. Engineering exercises and practical laboratories**

## **Exercise 01 — Number systems and binary arithmetic**

Tasks:

1. Convert 173 decimal into binary.
2. Convert 11010110 binary into hexadecimal.
3. Represent -42 in 8-bit two's complement.
4. Calculate the range of a signed 16-bit integer.
5. Explain unsigned overflow.
6. Explain signed overflow.
7. Compare fixed-point and floating-point representation.

## **Exercise 02 — Boolean algebra**

Tasks:

1. Construct truth tables for all fundamental gates.
2. Prove De Morgan's laws using truth tables.
3. Simplify:

\\[ F=A+AB \\]

4\. Simplify:

\\[ F=AB+A\overline B \\]

5. Implement a Boolean expression using only NAND gates.
6. Design a circuit that detects equality between two one-bit inputs.

## **Exercise 03 — Combinational circuit design**

Tasks:

1. Design a half adder.
2. Design a full adder.
3. Construct a four-bit ripple-carry adder.
4. Design a 4-to-1 multiplexer.
5. Design a 2-to-4 decoder.
6. Build a magnitude comparator.

## **Exercise 04 — Sequential circuit design**

Tasks:

1. Explain the behavior of a D flip-flop.
2. Construct a four-bit register.
3. Design a modulo-10 counter.
4. Design a shift register.
5. Explain setup and hold time.
6. Demonstrate how an FSM changes state.

## **Exercise 05 — FSM design**

Design an embedded device with these states:

- OFF.
- INITIALIZING.
- IDLE.
- MEASURING.
- PROCESSING.
- TRANSMITTING.
- ERROR.

Requirements:

- Define valid transitions.
- Define timeout behavior.
- Define recovery behavior.
- Define output actions.
- Prevent invalid state transitions.

## **Exercise 06 — CPU execution simulation**

Create a simple conceptual processor simulator with:

- Four general-purpose registers.
- A program counter.
- An instruction decoder.
- An ALU.
- A small memory array.

Support instructions such as:

```
LOAD R0, 10
LOAD R1, 20
ADD  R2, R0, R1
SUB  R3, R2, R0
HALT
```

Expected results:

\\[ R0=10 \\]

\\[ R1=20 \\]

\\[ R2=30 \\]

\\[ R3=20 \\]

This exercise connects binary instructions, registers, instruction decoding, and arithmetic execution.

## **Exercise 07 — Memory and MMIO investigation**

Using a development board:

1. Inspect its processor reference manual.
2. Find the memory map.
3. Identify Flash and SRAM regions.
4. Locate GPIO peripheral registers.
5. Examine how a GPIO pin is configured.
6. Compare direct register access with vendor HAL functions.
7. Inspect the compiled assembly.
8. Investigate how a peripheral register changes when firmware executes.

Only use documented register addresses and supported access methods for the target device.

## **Exercise 08 — Digital hardware description**

Using Verilog or VHDL:

1. Implement a logic gate module.
2. Implement a half adder.
3. Implement a full adder.
4. Implement a four-bit counter.
5. Implement a simple FSM.
6. Write a testbench.
7. Simulate the design.
8. Inspect waveforms.
9. Synthesize the design for an FPGA.

# **30. Important engineering tools and references**

| Tool or resource  | Purpose                                          |
| ----------------- | ------------------------------------------------ |
| Digital           | Interactive digital logic simulation             |
| Logisim Evolution | Logic circuit construction                       |
| GTKWave           | Digital waveform inspection                      |
| Icarus Verilog    | Verilog simulation                               |
| Verilator         | Verilog/SystemVerilog compilation and simulation |
| Yosys             | Open-source synthesis                            |
| GHDL              | VHDL simulation                                  |
| KiCad             | Schematic and PCB design                         |
| QEMU              | Processor and system emulation                   |
| GDB               | Debugging                                        |
| Compiler Explorer | Inspecting generated assembly                    |
| GNU Binutils      | Assembly and binary inspection                   |
| objdump           | Disassembly and binary analysis                  |
| Renode            | Embedded system simulation                       |
| gem5              | Computer architecture simulation                 |

### **Important documentation sources**

- [Arm Developer Documentation](https://developer.arm.com/documentation?utm_source=chatgpt.com)
- [RISC-V Documentation](https://docs.riscv.org/?utm_source=chatgpt.com)
- [Nand2Tetris — From Logic Gates to a Computer](https://www.nand2tetris.org/?utm_source=chatgpt.com)
- [Intel Architecture Resources](https://www.intel.com/content/www/us/en/developer/topic-technology/architecture/overview.html?utm_source=chatgpt.com)
- [AMD Adaptive SoCs and FPGAs](https://www.amd.com/en/products/adaptive-socs-and-fpgas.html?utm_source=chatgpt.com)
- [ASIC World — Digital Design Resources](https://www.asic-world.com/?utm_source=chatgpt.com)

# **31. Chapter knowledge checkpoints**

You should now be able to explain:

1. Why digital systems use binary representation.
2. How binary, decimal, hexadecimal, and octal differ.
3. How two's-complement representation works.
4. Why signed and unsigned integer ranges differ.
5. What overflow means in digital arithmetic.
6. How fixed-point and floating-point numbers are represented.
7. How Boolean algebra models digital circuits.
8. Why NAND and NOR are universal gates.
9. How half adders and full adders work.
10. What multiplexers, decoders, and comparators do.
11. How latches differ from flip-flops.
12. How registers and counters operate.
13. How finite-state machines represent control behavior.
14. What setup time and hold time mean.
15. What metastability is.
16. How clock-domain crossings are handled.
17. How an ALU and control unit cooperate.
18. What the instruction execution cycle does.
19. How ISA differs from microarchitecture.
20. What RISC and CISC mean.
21. How memory hierarchy improves processor performance.
22. What memory-mapped I/O is.
23. Why cache coherency matters in DMA-based systems.
24. How pipelining improves throughput.
25. What pipeline hazards are.
26. How CPU performance relates to CPI and clock frequency.
27. How ARM and RISC-V fit into embedded computing.
28. How FPGA and ASIC designs differ from CPU-based systems.
29. Why interrupts and exception handling are fundamental.
30. How digital logic connects directly to embedded firmware.

## **Chapter 04 — Progress**

**Volume II — Embedded Systems Engineering**

4 / 24 completed

VOLUME COMPLETION

**16.67%**

4 completed · 20 remaining

**Completed chapters**

1. Foundations and Intellectual Principles of Embedded Systems Engineering
2. Electrical and Electronic Engineering Foundations
3. Signals, Sensors, Actuators, and Data Acquisition
4. Digital Logic, Computer Architecture, and Processor Design

**Next — Chapter 05: Microcontrollers, SoCs, Buses, and Peripheral Architectures**

The next chapter will explore:

1. Microcontroller architecture and internal organization.
2. MCU versus MPU versus SoC.
3. CPU cores and processor families.
4. Clock trees, oscillators, PLLs, and clock configuration.
5. Reset architecture and startup sequencing.
6. GPIO architecture and electrical configuration.
7. Timers, counters, input capture, output compare, and PWM.
8. ADC, DAC, comparators, and analog peripherals.
9. UART, SPI, I²C, CAN, USB, and Ethernet controllers.
10. DMA controllers and peripheral data movement.
11. Interrupt controllers and peripheral interrupt architecture.
12. On-chip buses and interconnects.
13. Peripheral register maps and MMIO.
14. Reference manuals, datasheets, errata, and hardware abstraction.
15. Practical MCU selection and architecture analysis.