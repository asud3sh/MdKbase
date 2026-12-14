# **Volume II — Embedded Systems Engineering**

COMPREHENSIVE ENGINEERING REFERENCE · CHAPTER 02 OF 24

# **Chapter 02 — Electrical and Electronic Engineering Foundations**

From electrical principles and circuit theory to semiconductor devices, power systems, signal integrity, and practical laboratory measurement.

## **Chapter objectives**

Electrical and electronic engineering provides the physical foundation on which embedded systems operate. A microcontroller, sensor, communication interface, motor driver, memory device, or power-management circuit ultimately depends on electrical phenomena.

This chapter develops the knowledge required to understand, design, analyze, measure, and troubleshoot electronic circuits used in embedded systems.

By the end, you should be able to:

1. Explain voltage, current, resistance, charge, energy, and power.
2. Apply Ohm's law and Kirchhoff's circuit laws.
3. Analyze series, parallel, and mixed circuits.
4. Understand capacitors, inductors, and transient behavior.
5. Distinguish analog and digital electrical signals.
6. Understand diodes, BJTs, MOSFETs, and switching circuits.
7. Design basic power-supply and voltage-regulation arrangements.
8. Understand grounding, noise, electromagnetic interference, and signal integrity.
9. Interpret basic circuit diagrams and electronic datasheets.
10. Use multimeters and oscilloscopes to investigate circuit behavior.

# **1. The physical foundations of electricity**

## **1.1 What is electricity?**

Electricity describes phenomena associated with electric charge and electric fields.

Matter consists of atoms containing:

- Protons: positively charged particles.
- Electrons: negatively charged particles.
- Neutrons: electrically neutral particles.

In conductive materials, some electrons can move relatively freely through the material's atomic structure.

An electric current is the organized movement of electric charge.

The fundamental unit of electric charge is the coulomb (C).

\\[ Q = n e \\]

Where:

- \\(Q\\): total electric charge.
- \\(n\\): number of elementary charges.
- \\(e\\): elementary charge, approximately \\(1.602 \times 10^{-19}\ C\\).

An embedded system does not manipulate individual electrons directly. It uses controlled electrical conditions to represent information, transfer energy, and operate physical devices.

## **1.2 Conductors, insulators, and semiconductors**

Materials behave differently depending on how easily electric charge moves through them.

| Material       | Electrical behavior            | Examples                            |
| -------------- | ------------------------------ | ----------------------------------- |
| Conductors     | Allow current to flow readily  | Copper, aluminum, silver            |
| Insulators     | Strongly resist current flow   | Glass, rubber, ceramic              |
| Semiconductors | Conductivity can be controlled | Silicon, germanium, silicon carbide |

[AARDING & NAAKT KOPER - 10010601 - Naakt Koper als aarding 50 mm² meerdradig](https://images.openai.com/static-rsc-4/L-UDYLqTdF8lCde1KeN9PNLIebpvceGnZhI_Pm3iKCuMYrtsk97Bykpfk7Uw4WUZhWniwsKh7Hpx-lsPDNkt2CRQcwBlt-MtWCLmRDku53ne855ikZ6i4k_vru3CYWo6t90H-fmSIjtWoDEokuw5-q-tDaM60gg2KvCinAWjCHI?purpose=inline)

[ELECTRICAL INSULATING RUBBER SHEET](https://images.openai.com/static-rsc-4/-xfr8pXTIizB5uKR3H3C_rFnEArKajTjCp_LdtmNzYqqh3Eh18EiPn0fQIuu6Y6Uf40ZCXpFnZ4kM2ztHTSAzPKethmPoT1h1qJZEVAcx6JB4QSWijpWOyVFJjWqFlb6w_c5BBE79c41-gO7bDRCsxjq9_A7piFfWQWAgV1gxwE?purpose=inline)

[Computerchips: Ultraviolette Erleuchtung](https://images.openai.com/static-rsc-4/wNw_Vw7Ub4deIbmpey1_X9Cp2z_A9lnzIeL7cNbtm4cNhIZf1nGwh8nsvegcJz_HSksx1CgSSbeRDEh9kFBiHYpn-LnnbY_ZTV9wT-ZuDx4hiSyfkoDKYEKhaGDZsMPtx8p_Fh7tzztWvznBkO-IjC0RtPy6bejSCnmAW_XyjrY?purpose=inline)

**Why semiconductors matter**

Semiconductors make modern computing possible because their electrical behavior can be manipulated through:

- Doping.
- Electric fields.
- Junction formation.
- Temperature.
- Light.
- Applied voltage.

These properties enable diodes, transistors, integrated circuits, processors, memory, and sensors.

## **1.3 Electric potential and voltage**

Voltage describes the difference in electric potential between two points.

It represents the amount of energy transferred per unit charge.

\\[ V = \frac{W}{Q} \\]

Where:

- \\(V\\): voltage in volts.
- \\(W\\): energy in joules.
- \\(Q\\): charge in coulombs.

One volt means one joule of energy per coulomb of charge.

\\[ 1V = 1\frac{J}{C} \\]

Voltage is always measured between two points.

For example:

- A 3.3 V microcontroller supply means its supply rail is 3.3 V relative to its reference ground.
- A GPIO output at logic HIGH may be approximately 3.3 V relative to ground.
- A battery marked 12 V provides a nominal potential difference, not necessarily a constant 12 V under all operating conditions.

**Important:** Voltage is not consumed by a component in the same sense that energy is consumed. A component experiences a voltage drop, while electrical energy is converted into heat, light, mechanical work, or another form.

## **1.4 Electric current**

Current describes the rate at which electric charge passes through a point.

\\[ I = \frac{dQ}{dt} \\]

For constant current:

\\[ I = \frac{Q}{t} \\]

The SI unit is the ampere (A).

\\[ 1A = 1\frac{C}{s} \\]

Common embedded-system current scales:

| Unit | Equivalent |
| ---- | ---------- |
| 1 A  | 1000 mA    |
| 1 mA | 1000 µA    |
| 1 µA | 1000 nA    |

Examples:

- A low-power sensor may consume microamperes in sleep mode.
- A microcontroller may consume milliamperes during active operation.
- A radio transmission may create substantially higher current peaks.
- A motor may draw hundreds of milliamperes or several amperes.

### **Conventional current and electron flow**

Conventional current is defined as flowing from positive potential toward negative potential through an external circuit.

Electron movement in metallic conductors is in the opposite direction.

Circuit diagrams and standard electrical engineering calculations generally use conventional current.

## **1.5 Resistance**

Resistance describes opposition to electric current.

\\[ R = \frac{V}{I} \\]

Its unit is the ohm (\\(\Omega\\)).

Resistance depends on:

- Material.
- Length.
- Cross-sectional area.
- Temperature.

For a uniform conductor:

\\[ R = \rho \frac{L}{A} \\]

Where:

- \\(\rho\\): resistivity.
- \\(L\\): conductor length.
- \\(A\\): cross-sectional area.

Longer conductors generally have greater resistance. Thicker conductors generally have lower resistance.

This matters when designing power distribution, motor connections, battery wiring, and PCB copper traces.

## **1.6 Electrical power and energy**

Electrical power describes the rate at which electrical energy is transferred.

\\[ P = VI \\]

For a resistive component, combining this with Ohm's law gives:

\\[ P = I^2R \\]

and

\\[ P = \frac{V^2}{R} \\]

The SI unit is the watt (W).

Electrical energy is:

\\[ E = Pt \\]

For a varying power consumption:

\\[ E = \int\_{t_0}^{t_1} P(t)\\,dt \\]

This relationship is particularly important in battery-powered embedded devices.

**Example: battery-powered sensor**

Suppose a device operates at 3.3 V and consumes 20 mA continuously.

\\[ P = 3.3 \times 0.020 = 0.066W \\]

Its power consumption is 66 mW.

If it operates for 24 hours:

\\[ E = 0.066 \times 24 = 1.584Wh \\]

This provides an initial estimate of its daily energy requirement.

Real battery-life calculations must also consider regulator efficiency, battery discharge characteristics, temperature, peak current, and sleep/active duty cycles.

# **2. Ohm's law and circuit analysis**

## **2.1 Ohm's law**

Ohm's law describes the relationship between voltage, current, and resistance for an ohmic component under specified operating conditions.

\\[ \boxed{V = IR} \\]

The equation can be rearranged:

\\[ I = \frac{V}{R} \\]

\\[ R = \frac{V}{I} \\]

**Example**

A 1 kΩ resistor is connected across a 5 V supply.

\\[ I = \frac{5}{1000} = 0.005A = 5mA \\]

Power dissipation:

\\[ P = VI = 5 \times 0.005 = 25mW \\]

The resistor must be selected with an adequate power rating and voltage rating.

## **2.2 Resistor power ratings**

Resistors are manufactured with different maximum power ratings, such as:

- 0.0625 W.
- 0.125 W.
- 0.25 W.
- 0.5 W.
- 1 W.
- Higher power ratings for specialized applications.

A resistor's nominal power rating is not a guarantee that it can safely dissipate that power under every condition. PCB temperature, ambient temperature, airflow, mounting, and manufacturer derating curves matter.

A useful engineering practice is to select a resistor with sufficient margin over its expected continuous dissipation.

## **2.3 Kirchhoff's Current Law (KCL)**

Kirchhoff's Current Law states that the algebraic sum of currents at a circuit node is zero.

\\[ \boxed{\sum I = 0} \\]

In other words:

\\[ \text{Current entering a node} = \text{Current leaving a node} \\]

ASCII representation:

```
             I1
             |
             v
             |
             o-------> I2
             |
             |
             v
             I3
```

For the node:

\\[ I_1 = I_2 + I_3 \\]

**Example**

A node receives 100 mA. Two branches leave the node. One branch carries 40 mA.

\\[ I_3 = 100 - 40 = 60mA \\]

KCL is foundational for analyzing:

- Power distribution.
- Current-sensing circuits.
- Parallel loads.
- Transistor networks.
- Sensor interfaces.

## **2.4 Kirchhoff's Voltage Law (KVL)**

Kirchhoff's Voltage Law states that the algebraic sum of voltage changes around a closed loop is zero.

\\[ \boxed{\sum V = 0} \\]

Consider a battery connected to two series resistors:

```
       R1 = 1 kΩ
  +----/\/\/\----+
  |              |
  |              |
  |             R2 = 2 kΩ
  |              |
  +---- 9 V -----+
```

Total resistance:

\\[ R_T = R_1 + R_2 = 3k\Omega \\]

Current:

\\[ I = \frac{9}{3000} = 3mA \\]

Voltage across \\(R_1\\):

\\[ V_1 = 0.003 \times 1000 = 3V \\]

Voltage across \\(R_2\\):

\\[ V_2 = 0.003 \times 2000 = 6V \\]

Verification:

\\[ 9 - 3 - 6 = 0 \\]

KVL is particularly useful for analyzing voltage dividers, power circuits, and multi-component networks.

# **3. Series and parallel circuits**

## **3.1 Series circuits**

Components are connected in series when the same current flows through each component.

```
       R1         R2         R3
  +---/\/\/\-----/\/\/\-----/\/\/\---+
  |                                  |
  |              Supply              |
  +----------------------------------+
```

Total resistance:

\\[ R_T = R_1 + R_2 + R_3 \\]

Properties:

- Same current through all components.
- Supply voltage is divided between components.
- Total resistance increases when additional series resistors are added.

Applications:

- Voltage dividers.
- Current-limiting resistors.
- Resistor networks.
- Battery cells connected in series.

## **3.2 Parallel circuits**

Components are connected in parallel when they share the same two electrical nodes.

```
          +------ R1 ------+
          |                |
  +-------+------ R2 ------+-------+
  |       |                |       |
  |       +------ R3 ------+       |
  |                                |
  +------------ Supply ------------+
```

Equivalent resistance:

\\[ \frac{1}{R_T} = \frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3} \\]

For two resistors:

\\[ R_T = \frac{R_1R_2}{R_1+R_2} \\]

Properties:

- Same voltage across every branch.
- Current divides among branches.
- Total resistance is smaller than the smallest branch resistance.

Applications:

- Power distribution.
- Multiple sensor connections.
- Parallel decoupling capacitors.
- Pull-up and pull-down networks.

## **3.3 Voltage divider**

A voltage divider produces a lower voltage from a higher voltage using series resistors.

```
       Vin
        |
       R1
        |
        +------ Vout
        |
       R2
        |
       GND
```

The output voltage, assuming negligible loading, is:

\\[ \boxed{ V\_{out} = V\_{in}\frac{R_2}{R_1+R_2} } \\]

**Example**

Given:

- Input: 12 V.
- \\(R_1 = 20k\Omega\\).
- \\(R_2 = 10k\Omega\\).

\\[ V\_{out} = 12 \times \frac{10}{20+10} \\]

\\[ V\_{out}=4V \\]

### **Important limitation: loading**

A voltage divider is not automatically a suitable power supply.

If a load is connected to its output, the effective lower resistance becomes:

\\[ R\_{effective} = R_2 \parallel R\_{load} \\]

The output voltage will consequently change.

For this reason, voltage dividers are often appropriate for sensing and signal conditioning, but not for powering demanding electronic devices.

# **4. Capacitors and inductors**

Capacitors and inductors are fundamental passive components. They store and release energy and strongly influence transient behavior, filtering, timing, and power conversion.

## **4.1 Capacitors**

[The Ultimate Guide to Capacitors in Electronics and Their Critical Role in Electronic Systems](https://images.openai.com/static-rsc-4/Vtbzk5UDUgQOlXSLEL8bZAh1oJb9R808rdS3ewiPucPyAVLqb4lnfJm4iAvhUs0VwuJyFEoHzvJoE2lENzaC8XeORvMqqHTlnemnIbyFzsN39HVDB6WQ6Ei7GkBu_99ZrZYbBB-tct-Jl8oyKEolHln2LniDGCaP2NwYReZyZsk?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/ultimate-guide-capacitors-electronics-critical-role-vnpxc?tl=en\&utm_source=chatgpt.com)

A capacitor stores electrical energy in an electric field.

It consists of two conductive electrodes separated by an insulating dielectric.

Capacitance is:

\\[ C = \frac{Q}{V} \\]

Unit: farad (F).

Common values include:

- pF: picofarad.
- nF: nanofarad.
- µF: microfarad.
- mF: millifarad.

The current-voltage relationship is:

\\[ \boxed{i(t)=C\frac{dv(t)}{dt}} \\]

This means a capacitor resists sudden changes in its voltage.

Stored energy:

\\[ \boxed{E=\frac{1}{2}CV^2} \\]

### **Capacitor types**

| Type           | Characteristics                         | Typical use                          |
| -------------- | --------------------------------------- | ------------------------------------ |
| Ceramic        | Compact, low ESR for suitable types     | Decoupling, filtering                |
| Electrolytic   | High capacitance, polarized             | Power-supply smoothing               |
| Tantalum       | High capacitance density, polarized     | Compact power circuits               |
| Film           | Stable, good electrical characteristics | Timing, filtering, power electronics |
| Supercapacitor | Very high capacitance                   | Short-term energy storage            |

### **Capacitor applications in embedded systems**

**1. Decoupling**

A decoupling capacitor provides a local reservoir of charge to help maintain stable supply voltage during transient current demand.

```
        VCC
         |
         +---------- MCU VDD
         |
        === 100 nF
         |
        GND
```

A small ceramic capacitor is commonly placed close to the relevant IC power pins, following the manufacturer's layout recommendations.

**2. Bulk capacitance**

Larger capacitors help reduce slower supply fluctuations and support load transients.

**3. Filtering**

Capacitors can suppress unwanted high-frequency components in a signal or supply network.

**4. Timing**

RC networks can create delays and determine the behavior of oscillators, reset circuits, and filters.

### **RC time constant**

For a resistor and capacitor:

\\[ \boxed{\tau=RC} \\]

The time constant describes the exponential charging and discharging behavior of an ideal first-order RC circuit.

Charging from zero toward supply voltage:

\\[ V_C(t)=V_S(1-e^{-t/RC}) \\]

Discharging from an initial voltage:

\\[ V_C(t)=V_0e^{-t/RC} \\]

After approximately:

- \\(1\tau\\): 63.2% charged.
- \\(2\tau\\): 86.5% charged.
- \\(3\tau\\): 95.0% charged.
- \\(5\tau\\): 99.3% charged.

**Example**

A 10 kΩ resistor and 100 µF capacitor:

\\[ \tau=10,000 \times 100 \times 10^{-6} \\]

\\[ \tau=1s \\]

The circuit takes approximately five seconds to reach near its final charging voltage.

## **4.2 Inductors**

[Understanding Iron Core Inductors - Principles, Design, Applications](https://images.openai.com/static-rsc-4/N1w7dib2lSyZVWFSOSx6wGj4Vb8q-D9VxAZPf57OWSkaH985x3REEjUZbhUytgFlbB6hzJTgqvffhneASNG29Hvl_vxRSZFxkbYL9_Ws5hp7h_MMZL80p5Pc83daYS7OdV8WggN9rS4DaY1vP4EwBXX0lL7-ZIQOvb4P2TA6-TQ?purpose=inline)

[velatron.com](https://velatron.com/understanding-iron-core-inductors/?utm_source=chatgpt.com)

An inductor stores energy in a magnetic field.

Its behavior is described by:

\\[ \boxed{v(t)=L\frac{di(t)}{dt}} \\]

Where:

- \\(L\\): inductance in henries.
- \\(di/dt\\): rate of current change.

An inductor resists sudden changes in current.

Stored energy:

\\[ \boxed{E=\frac{1}{2}LI^2} \\]

Applications:

- Switching voltage regulators.
- DC-DC converters.
- EMI filters.
- Motor-control circuits.
- Power conditioning.

## **4.3 Capacitors versus inductors**

| Property                  | Capacitor      | Inductor                   |
| ------------------------- | -------------- | -------------------------- |
| Stores energy             | Electric field | Magnetic field             |
| Main variable             | Voltage        | Current                    |
| Opposes sudden changes in | Voltage        | Current                    |
| DC steady state, ideal    | Open circuit   | Short circuit              |
| Unit                      | Farad          | Henry                      |
| Common application        | Decoupling     | Switching power conversion |

## **4.4 Frequency-dependent behavior**

For sinusoidal signals, ideal capacitive reactance is:

\\[ X_C=\frac{1}{2\pi fC} \\]

Ideal inductive reactance is:

\\[ X_L=2\pi fL \\]

As frequency increases:

- Capacitive reactance decreases.
- Inductive reactance increases.

This explains why capacitors and inductors are essential in filters and power-supply design.

# **5. Analog and digital electronics**

## **5.1 Analog signals**

An analog signal varies continuously over a range.

Examples:

- Temperature sensor voltage.
- Microphone output.
- Battery voltage.
- Pressure sensor output.
- Light sensor output.

```
Voltage
  |
  |       /----\
  |      /      \        /\
  |_____/        \______/  \____
  |
  +--------------------------------> Time
```

Analog circuits operate with continuously varying electrical quantities.

## **5.2 Digital signals**

Digital systems represent information using discrete logical states.

A common binary representation is:

- Logic 0.
- Logic 1.

```
Voltage

 HIGH  +------+        +--------+
       |      |        |        |
       |      |        |        |
 LOW --+      +--------+        +-----> Time
```

The actual voltage thresholds depend on the IC's electrical specifications.

For example, a 3.3 V logic device might recognize a sufficiently low voltage as LOW and a sufficiently high voltage as HIGH. The exact thresholds must be obtained from its datasheet.

**Important distinction:** Logic HIGH does not always mean exactly the supply voltage, and logic LOW does not always mean exactly 0 V.

## **5.3 Logic families and voltage compatibility**

Digital ICs may use different supply and logic-voltage standards.

Common voltage domains include:

- 1.2 V.
- 1.8 V.
- 2.5 V.
- 3.3 V.
- 5 V.

A 5 V output must not automatically be connected to a 3.3 V microcontroller input.

Potential consequences include:

- Excess input current.
- Electrical overstress.
- Permanent pin damage.
- Unreliable operation.

Always check:

- Absolute maximum ratings.
- Input HIGH threshold (\\(V\_{IH}\\)).
- Input LOW threshold (\\(V\_{IL}\\)).
- Output HIGH voltage (\\(V\_{OH}\\)).
- Output LOW voltage (\\(V\_{OL}\\)).
- Input leakage and injection-current limits.

## **5.4 Analog-to-digital conversion**

An ADC converts an analog voltage into a digital number.

[Analog to Digital Converter ADC - Block Diagram & Working](https://images.openai.com/static-rsc-4/gkj8FLQa-X7sxVa1q0GBHz-3pWNZg0iQYZh05nh5SMNdBwfMI_EyRMNXHmLFtWbOhJgTEDl8aPNyE6abqQX1pwqKihoVkyKUpRoAOE1xgi8W8ufwBqh9eSb2qDiX1UvuCjHUvpY4r8NDftiqQo6WCBMKC2vTyaErJ9fibQAA5VI?purpose=inline)

[hackatronic.com](https://www.hackatronic.com/analog-to-digital-converter-adc-block-diagram-working-types-applications/?utm_source=chatgpt.com)

The basic conversion process involves:

1. Sampling.
2. Quantization.
3. Digital encoding.

For an ideal N-bit ADC:

\\[ \text{Number of levels}=2^N \\]

For a unipolar ADC with reference voltage \\(V\_{ref}\\), the ideal quantization step is approximately:

\\[ \boxed{LSB=\frac{V\_{ref}}{2^N}} \\]

**Example: 12-bit ADC**

Given:

\\[ N=12,\qquad V\_{ref}=3.3V \\]

\\[ 2^{12}=4096 \\]

\\[ LSB=\frac{3.3}{4096} \approx 0.806mV \\]

A 12-bit ADC provides 4096 digital codes, commonly numbered 0 through 4095.

An approximate conversion formula is:

\\[ Code = \operatorname{round} \left( \frac{V\_{in}}{V\_{ref}}(2^N-1) \right) \\]

The exact conversion convention depends on the ADC architecture and datasheet.

### **ADC limitations**

Resolution is not the same as accuracy.

Real ADC behavior is influenced by:

- Reference-voltage accuracy.
- Noise.
- Offset error.
- Gain error.
- Integral nonlinearity.
- Differential nonlinearity.
- Sampling rate.
- Input impedance.
- Source settling time.
- Temperature drift.

## **5.5 Digital-to-analog conversion**

A DAC converts a digital code into an analog output.

Common architectures include:

- Resistor ladder DAC.
- Current-steering DAC.
- Sigma-delta DAC.
- PWM-based approximate DAC.

Applications include:

- Audio generation.
- Analog control outputs.
- Signal generation.
- Sensor excitation.
- Industrial control.

## **5.6 Pulse-width modulation (PWM)**

PWM controls average power by rapidly switching a digital output between HIGH and LOW.

[PWM Signals in Battery Charging Systems](https://images.openai.com/static-rsc-4/95F15Ve4ID8UY_juQFDp-0G2nYCj7kCAbTPpkAtKqk_W1jaSWv33MDBvEkSNydrwv55h7ypd5N-ZGJ7SCfTgvrtk3fHhh7FIc_kOlFV1ty56jFjTs5yjGMfv2y1283T9-6M3Sk4B0dC9LA7zmkKG47F0hNQKWi0nCZFZUuMQXeU?purpose=inline)

[feyree.com](https://www.feyree.com/blogs/news/pwm-signals-battery-charging-systems?utm_source=chatgpt.com)

Duty cycle:

\\[ D=\frac{T\_{ON}}{T} \\]

Expressed as a percentage:

\\[ D(\\%)=\frac{T\_{ON}}{T}\times100 \\]

For an ideal PWM signal switching between 0 V and \\(V\_{HIGH}\\):

\\[ V\_{average}=D V\_{HIGH} \\]

**Example**

A 3.3 V PWM output with 25% duty cycle:

\\[ V\_{average}=0.25 \times 3.3 \\]

\\[ V\_{average}=0.825V \\]

This average-voltage relationship is useful when PWM is filtered or drives suitable loads.

Applications:

- LED brightness.
- Motor speed control.
- Heater control.
- Fan control.
- Servo control.
- Switching power converters.

PWM frequency, load characteristics, filtering, and switching losses must also be considered.

# **6. Diodes and semiconductor switching devices**

## **6.1 Diodes**

[A Beginner’s Guide to the 10 Most Basic Electronics Components](https://images.openai.com/static-rsc-4/6uXeWff2wKiKFUWJLoOj1OfNj_N_-FUrYMFqUSWPkbVelyMiNQQnwXDguWULTnN1zIfTMBCwx0_a_C7Tvw1rZtE-of8nuWfQIJQhGIw87FFMUsKwC50dyGD2-jbstUDwmSAnpxhqPysHW7UTNsK3gswnVbEoM1G-XnFs0sIelNs?purpose=inline)

[jlcpcb.com](https://jlcpcb.com/blog/ten-most-basic-electronics-components?utm_source=chatgpt.com)

A diode is a semiconductor device that primarily permits current to flow in one direction.

It typically consists of a PN junction.

### **Forward bias**

When forward biased, a diode conducts once its junction is sufficiently forward biased.

Typical approximate forward-voltage values vary by device and current:

| Diode type | Typical behavior                           |
| ---------- | ------------------------------------------ |
| Silicon PN | Around 0.6–0.8 V                           |
| Schottky   | Often around 0.2–0.5 V                     |
| LED        | Depends strongly on color and construction |

These are approximate values, not guaranteed design specifications.

### **Reverse bias**

A reverse-biased diode normally blocks current, apart from leakage, until its breakdown region is reached.

### **Common diode types**

- Rectifier diode.
- Schottky diode.
- Zener diode.
- TVS diode.
- Light-emitting diode (LED).
- Photodiode.

### **Applications**

- Reverse-polarity protection.
- AC-to-DC rectification.
- Voltage clamping.
- Transient suppression.
- Flyback protection.
- Light emission.
- Optical sensing.

## **6.2 LEDs and current limiting**

An LED must generally be operated with controlled current.

A series resistor can limit current:

\\[ R=\frac{V\_{supply}-V_f}{I\_{LED}} \\]

Example:

- Supply voltage: 5 V.
- LED forward voltage: 2 V.
- Target current: 10 mA.

\\[ R=\frac{5-2}{0.010}=300\Omega \\]

A nearby standard value such as 330 Ω may be selected, followed by verification of the actual operating current and power dissipation.

## **6.3 Bipolar junction transistors (BJT)**

[BC549C transistor NPN 30V, 100mA; 500mW; TO92 | UralTone](https://images.openai.com/static-rsc-4/e6QwsgYzXo1mt6muLH-0v4a9BCEcUyJOhza23BomyFsJvAVOItKRyEcaNbQxV9A9MKPy5rqZqUuwj88lC8vDHVbF2run2jHn4jdsDwVCAgV84OrHUybBeyHhBFQ1LGx-Q3ECiiagf-4-3lunEtxstpIDuCkm_Jyn8-3Zk19p4mI?purpose=inline)

[en.uraltone.com](https://en.uraltone.com/bc549b-1.html?utm_source=chatgpt.com)

A BJT is a semiconductor device with three terminals:

- Base.
- Collector.
- Emitter.

Two common types:

- NPN.
- PNP.

A small base current can control a larger collector current under suitable operating conditions.

For a simplified forward-active model:

\\[ I_C \approx \beta I_B \\]

Where:

- \\(I_C\\): collector current.
- \\(I_B\\): base current.
- \\(\beta\\): current gain.

The current gain is not a fixed value across operating conditions, so practical transistor circuits must be designed with suitable margins.

### **BJT switching**

A BJT can be operated as a switch between:

- Cutoff: effectively OFF.
- Saturation: effectively ON.

Example: controlling a relay or small load from a microcontroller GPIO.

The GPIO should not drive a demanding load directly. A suitable transistor driver and protective circuit are required.

## **6.4 MOSFETs**

[IRF540N / IRF560N / IRF730 / IRF840 / IRFZ44N / IRF9640 / IRFZ44N IRF 540N IRF540 Power MOSFET P-/N-Channel TO-220 | Shopee Malaysia](https://images.openai.com/static-rsc-4/70N-hCTcc7A-fJ5Nu2DkaquqY1FDOpp728FnBXRFY6c2OzMyn28zLC99jn0KI2wizdI8AVilEO0udGqod5J4v-hpHfRCflqiOsJlL69Ec83SmkqAKcYIkUBHAlsMZdoy-cKA2ek14uaeVQhUkzQk0jrIg4tTNFrIcke53GgbvU8?purpose=inline)

[shopee.com.my](https://shopee.com.my/IRF540N-IRF560N-IRF730-IRF840-IRFZ44N-IRF9640-IRFZ44N-IRF-540N-IRF540-Power-MOSFET-P-N-Channel-TO-220-i.55645224.2310240594?utm_source=chatgpt.com)

A MOSFET is a voltage-controlled semiconductor device.

Its main terminals are:

- Gate.
- Drain.
- Source.

Common types:

- N-channel MOSFET.
- P-channel MOSFET.

MOSFETs are extensively used in embedded systems because they can switch substantial currents with relatively low steady-state gate current.

### **Important MOSFET parameters**

| Parameter         | Meaning                          |
| ----------------- | -------------------------------- |
| \\(V\_{DS}\\)     | Maximum drain-source voltage     |
| \\(V\_{GS}\\)     | Gate-source voltage              |
| \\(I_D\\)         | Drain current                    |
| \\(R\_{DS(on)}\\) | On-state drain-source resistance |
| \\(V\_{GS(th)}\\) | Gate threshold voltage           |
| \\(Q_g\\)         | Gate charge                      |
| \\(P_D\\)         | Power dissipation                |
| SOA               | Safe operating area              |

### **Gate threshold is not the operating-voltage specification**

A MOSFET's threshold voltage indicates the onset of channel conduction under specified test conditions. It does not mean the MOSFET is fully switched on.

For 3.3 V microcontrollers, select a MOSFET whose \\(R\_{DS(on)}\\) is specified at a suitable gate-source voltage.

### **MOSFET conduction losses**

When operating as a switch:

\\[ P\_{conduction}=I_D^2R\_{DS(on)} \\]

Example:

- Load current: 2 A.
- MOSFET on-resistance: 30 mΩ.

\\[ P=2^2 \times 0.03 \\]

\\[ P=0.12W \\]

Actual losses also include switching losses, gate-drive losses, and other parasitic effects.

## **6.5 Low-side and high-side switching**

**Low-side N-channel switching**

```
       +V
        |
       LOAD
        |
        +------ Drain
               |
             MOSFET
               |
             Source
               |
              GND

MCU GPIO -------- Gate
```

**High-side switching**

A high-side switch controls the connection between the positive supply and the load.

Depending on voltage, current, and control requirements, it may use:

- P-channel MOSFET.
- N-channel MOSFET with a gate driver.
- Integrated high-side switch IC.

### **Flyback protection for inductive loads**

Relays, solenoids, and motors store energy in their magnetic fields.

When their current is interrupted, they can generate a large voltage transient.

A flyback diode is commonly connected across a DC inductive load to provide a safe current path.

```
       +V
        |
        +------|<|------+
        |   Flyback     |
        |     diode     |
       RELAY             |
        |                |
        +----------------+
        |
     Switching device
        |
       GND
```

The diode orientation must ensure it is reverse-biased during normal energization and conducts when the inductive voltage reverses.

A simple diode is not suitable for every application: switching speed, relay release time, and transient energy may require a different suppression arrangement.

# **7. Power supplies and voltage regulation**

Power architecture is a central concern in embedded engineering. An otherwise correct microcontroller design can become unstable because of inadequate power delivery.

## **7.1 Power-supply architecture**

A typical embedded system may have a power path like this:

```
       Battery / DC Input
               |
               v
       Input Protection
               |
               v
        Power Management
               |
       +-------+--------+
       |                |
       v                v
    DC-DC             Charger
   Converter             |
       |                 v
       v               Battery
   Main Supply
       |
       +---------+-----------+
       |         |           |
       v         v           v
     MCU       Sensors     Radio
     3.3V      3.3V/5V     Supply
```

This is a conceptual architecture; actual power paths depend on the system.

## **7.2 Linear regulators**

A linear regulator maintains a relatively constant output voltage by controlling the voltage drop across an internal pass element.

For a simple linear regulator:

\\[ P\_{loss}=(V\_{in}-V\_{out})I\_{out} \\]

Efficiency, approximately:

\\[ \eta \approx \frac{V\_{out}}{V\_{in}} \\]

This approximation assumes the input and output currents are nearly equal and ignores quiescent current.

**Example**

A 12 V input is regulated to 5 V at 100 mA.

\\[ P\_{loss}=(12-5)\times0.1 \\]

\\[ P\_{loss}=0.7W \\]

Output power:

\\[ P\_{out}=5\times0.1=0.5W \\]

The regulator dissipates more power than the load receives. Thermal design is therefore essential.

### **LDO regulators**

Low-dropout regulators (LDOs) can maintain regulation with a relatively small input-output voltage difference.

Important specifications:

- Dropout voltage.
- Output-current capability.
- Quiescent current.
- Output noise.
- PSRR.
- Stability requirements.
- Required output capacitance and ESR.
- Thermal resistance.

## **7.3 Switching regulators**

Switching regulators control energy transfer using high-frequency switching devices and energy-storage components.

They can achieve substantially higher efficiency than linear regulators in many applications.

### **Buck converter**

A buck converter steps down voltage.

\\[ V\_{out}\approx D V\_{in} \\]

For an ideal converter operating in continuous conduction mode.

```
             Switch
 Vin ---------o/ o-----+------ Vout
                       |
                      L
                       |
                       +------ Load
                       |
                      C
                       |
                      GND
```

This is a conceptual simplified representation; practical buck circuits include a controlled switching stage, freewheel path or synchronous switch, feedback, and protection.

### **Boost converter**

A boost converter steps up voltage.

For an ideal continuous-conduction converter:

\\[ V\_{out}\approx\frac{V\_{in}}{1-D} \\]

### **Buck-boost converter**

A buck-boost converter can step voltage up or down, depending on its topology.

Applications include:

- Battery-powered systems.
- Wide-input voltage equipment.
- Portable devices.
- Industrial control modules.

## **7.4 Power-management considerations**

Embedded systems should consider:

- Startup sequencing.
- Brownout behavior.
- Reset behavior.
- Inrush current.
- Battery charging.
- Battery protection.
- Load transients.
- Sleep and wake-up power.
- Thermal performance.
- Supply ripple.
- Efficiency across operating conditions.

## **7.5 Brownout and undervoltage**

A brownout occurs when supply voltage falls below the level required for reliable operation.

Possible symptoms:

- MCU resets.
- Memory corruption.
- Peripheral malfunction.
- Radio disconnections.
- Unpredictable output behavior.

Many microcontrollers provide brownout detection or programmable reset thresholds.

A robust design should define what the system does when supply voltage becomes inadequate.

# **8. Grounding, noise, signal integrity, and EMC**

## **8.1 What is ground?**

Ground is the electrical reference point used by a circuit.

It may represent:

- Signal reference.
- Power return.
- Chassis connection.
- Protective earth.

These are not always the same electrical network.

A circuit's ground is not necessarily physically connected to Earth.

## **8.2 Common grounding problems**

Poor grounding can introduce:

- Ground loops.
- Voltage offsets.
- Noise coupling.
- Communication errors.
- ADC measurement errors.
- Reset instability.

For example, if a high-current motor shares a poorly designed return path with a sensitive analog sensor, motor current can produce voltage disturbances in the sensor's ground reference.

```
Poor shared return path:

 MCU / ADC ----+
               |
 Sensor -------+------ Long shared GND trace ------ GND
               |
 Motor Driver -+
               |
              GND
```

A better PCB design considers current-return paths, placement, impedance, and the separation of noisy and sensitive circuit regions.

## **8.3 Electrical noise**

Noise is unwanted electrical disturbance.

Sources include:

- Switching regulators.
- Motors.
- Relay switching.
- Digital clock edges.
- Radio transmitters.
- External electromagnetic fields.
- Power-line interference.
- Poor grounding and cabling.

Noise can be coupled through:

1. Conductive paths.
2. Capacitive coupling.
3. Inductive coupling.
4. Electromagnetic radiation.

## **8.4 Signal integrity**

Signal integrity concerns whether an electrical signal reaches its destination with sufficient quality to be interpreted correctly.

Important concepts include:

- Rise time and fall time.
- Overshoot and undershoot.
- Ringing.
- Crosstalk.
- Impedance mismatch.
- Reflections.
- Ground bounce.
- Timing margins.
- Transmission-line behavior.

A trace that works at a low clock frequency may fail at a higher clock frequency because fast edges contain significant high-frequency components.

## **8.5 Electromagnetic compatibility**

EMC is the ability of equipment to operate satisfactorily in its electromagnetic environment without causing unacceptable interference to other equipment.

Two important categories:

- EMI: electromagnetic interference generated or received by equipment.
- EMS: electromagnetic susceptibility or immunity to external disturbances.

Design approaches include:

- Proper PCB layout.
- Appropriate decoupling.
- Grounding and return-path design.
- Shielding.
- Filtering.
- Controlled edge rates where appropriate.
- Suitable connectors and cabling.
- Protection against ESD and surges.

## **8.6 ESD protection**

Electrostatic discharge can damage sensitive electronic devices.

Protection techniques include:

- TVS diodes.
- ESD protection ICs.
- Series impedance where appropriate.
- Proper PCB layout.
- Chassis and shielding strategies.
- Controlled handling and manufacturing procedures.

External interfaces such as USB, Ethernet, buttons, and exposed connectors often require particular attention.

# **9. Reading circuit diagrams and component datasheets**

## **9.1 Common schematic symbols**

[Set of electronic circuit symbols. Schematic circuit diagrams vector illustration](https://images.openai.com/static-rsc-4/hWUMiqtIEtWLb4Z2bv9IDoYQXiZC4tuWM1mypo7K2NRUOWcV0EiXAkIFasTUKWVbeL4vQaVvH5XuYVgG7zyIZ7x17VhsXUHgLnrikKW8T2hYyituxsr7LkJrI6GrV59XK_X2FA3UpW_7UNRLTb68dq5b8SBmY_NAQR1VbcFmN-Pc9ywHWOyiSHqABV-9xK2y?purpose=inline)

[전기 전자회로 기호표 Circuit Symbols](https://images.openai.com/static-rsc-4/QqHKFVRSFJ5QcTOjt5gNE8CBhVEvhfrVN0J4jZ1RWO9umgsru9vEDpVdwGN2uf-4qxSaw7WA3rEtwA0dms_Mq8zsvwCQT_SdFQWlxy2i4RqE72WEn-OaX-L5qox6kqryCyOFAgXK6Tgpq-UWTCFdOAVWtvTxZBDbk_S1zlsipnE?purpose=inline)

[Bot Verification](https://images.openai.com/static-rsc-4/B2HNLng17O9SIc1-OdOl_7b1Eo6jiWcKEaGV_Qzh-4lL8cHfFSb7ZKdL6EL4zhbbR897ee3TD1LzbncAXQ6DzgWuF8JZjeY4aJH7PBB3JQhu4v2WT7KKphrXyDEEmVpxiZo_OfsZpJlI4RSuA28M2HIR19-UZr2hkT_chiXA_Yw?purpose=inline)

8

Common symbols:

| Symbol / label | Component                 |
| -------------- | ------------------------- |
| R              | Resistor                  |
| C              | Capacitor                 |
| L              | Inductor                  |
| D              | Diode                     |
| LED            | Light-emitting diode      |
| Q              | Transistor                |
| U / IC         | Integrated circuit        |
| J / P          | Connector                 |
| SW             | Switch                    |
| F              | Fuse                      |
| GND            | Ground                    |
| VCC / VDD      | Positive supply reference |

Reference designators can differ between organizations and schematic conventions.

## **9.2 Understanding a datasheet**

A datasheet is the primary technical reference for a component.

A typical datasheet includes:

1. Device description.
2. Pin configuration.
3. Functional block diagram.
4. Absolute maximum ratings.
5. Recommended operating conditions.
6. Electrical characteristics.
7. Timing specifications.
8. Application circuits.
9. Thermal characteristics.
10. Package dimensions.
11. Ordering information.

### **Absolute maximum ratings**

These describe stress limits that must not be exceeded.

They are not recommended normal operating values.

For example, a device may have an absolute maximum supply voltage of 4 V but a recommended operating voltage of 3.0–3.6 V.

Operating continuously at the absolute maximum is not a sound design practice.

### **Electrical characteristics**

These specify behavior under stated test conditions.

Pay attention to:

- Minimum values.
- Typical values.
- Maximum values.
- Test conditions.
- Temperature ranges.

A typical value is not necessarily guaranteed across all devices.

### **Datasheet engineering checklist**

Before integrating a component, verify:

- Supply-voltage range.
- Pin voltage limits.
- Current limits.
- Input/output thresholds.
- Startup behavior.
- Timing requirements.
- Clock specifications.
- Power consumption.
- Thermal limits.
- Package and pin compatibility.
- Required external components.
- Layout recommendations.
- Environmental ratings.

## **9.3 Component selection example: choosing a resistor**

Suppose an LED is driven from a 3.3 V GPIO.

The design requirements are:

- Supply: 3.3 V.
- LED forward voltage: approximately 2.0 V.
- Target current: 5 mA.

\\[ R=\frac{3.3-2.0}{0.005}=260\Omega \\]

A standard resistor value of 270 Ω may be selected.

Expected current:

\\[ I=\frac{3.3-2.0}{270} \approx4.81mA \\]

Resistor power:

\\[ P=I^2R \\]

\\[ P\approx(0.00481)^2 \times270 \approx6.25mW \\]

The resistor's power rating is comfortably above this theoretical dissipation, but the GPIO's output-current and total-port limits must also be checked.

# **10. Practical electrical measurement**

Embedded engineers need to understand not only circuit theory but also how to observe real electrical behavior.

## **10.1 Digital multimeter**

[How to Use a Multimeter - SparkFun Learn](https://images.openai.com/static-rsc-4/NUJxElLfLg_fyx2XPpHTGkGB3FhD5w3mXIjVVnjcQEu30J1Pqq9-Q5DYCefOsPc43qdlzqYMOh4S6HwcvruZnKuo4BVzykqw0BDMpqYf_BopClitccLBn1LxQmukWcYVGJp7XDgpC4GLpd9lhbHaQgax_SpyR8qqU8rZYo1GFdM?purpose=inline)

[learn.sparkfun.com](https://learn.sparkfun.com/tutorials/how-to-use-a-multimeter/measuring-voltage?utm_source=chatgpt.com)

A digital multimeter (DMM) commonly measures:

- DC voltage.
- AC voltage.
- DC current.
- AC current.
- Resistance.
- Continuity.
- Diode forward voltage.

Some meters also support capacitance, frequency, temperature, and other measurements.

### **Measuring voltage**

A voltmeter is connected in parallel with the component or supply being measured.

```
       +V
        |
        +---------+
        |         |
       LOAD      DMM
        |       (V mode)
        |         |
       GND-------+
```

Voltage measurements should be made with the meter connected across the two measurement points.

### **Measuring current**

An ammeter is inserted in series with the current path.

```
       +V
        |
       DMM
     (A mode)
        |
       LOAD
        |
       GND
```

**Safety warning:** Never connect a meter configured for current measurement directly across a voltage source. This can create a short circuit and damage the meter, circuit, or equipment.

Check the meter's input jack, fuse, current range, and measurement category before use.

### **Measuring resistance**

Resistance should generally be measured on a de-energized circuit. Capacitors must be safely discharged before measurement.

In-circuit resistance readings may be affected by parallel paths and connected components.

## **10.2 Oscilloscope**

[PCB Testing 101: Important Methods and Metrics | Blog | Altium Designer](https://images.openai.com/static-rsc-4/fzqdy0kYfEhcyHRGklVna1eaeRGQgxw_xWzXvp3JChEtVAqQaPGSO7MRTgzwzHa4EELg1Y3E9lKKJq6BmV0JZyquVp0Dh6r1w0m0TKDLK1-EqR-pM9Ify9i6nUO7nU6x2Sd3rgByLXHesrYYdI12dVCO5edSJhkX_x72Y1AbPkI?purpose=inline)

[resources.altium.com](https://resources.altium.com/p/pcb-testing-101-important-methods-and-metrics?utm_source=chatgpt.com)

An oscilloscope displays electrical voltage as a function of time.

It helps investigate:

- Digital signals.
- PWM.
- Clock waveforms.
- Serial communication.
- Power-supply ripple.
- Startup behavior.
- Transients.
- Noise.
- Signal distortion.

### **Core controls**

| Control           | Purpose                                   |
| ----------------- | ----------------------------------------- |
| Volts/div         | Vertical voltage scale                    |
| Time/div          | Horizontal time scale                     |
| Trigger level     | Defines waveform trigger threshold        |
| Trigger mode      | Determines capture behavior               |
| Coupling          | AC or DC signal coupling                  |
| Probe attenuation | Accounts for probe scaling                |
| Bandwidth limit   | Limits high-frequency measurement content |

### **Probe considerations**

A standard passive oscilloscope probe may offer 1× and 10× settings.

A 10× probe usually provides lower input capacitance and less circuit loading than a 1× setting, although actual performance depends on the probe and oscilloscope.

Probe compensation and proper grounding are essential.

**Safety warning:** Standard bench oscilloscope ground clips are commonly connected to protective earth. Connecting them to a non-ground reference can create a short circuit. Use appropriate differential or isolated measurement equipment when necessary. Never defeat protective earth to work around this issue.

## **10.3 Measuring PWM with an oscilloscope**

For a PWM signal:

- Measure HIGH duration.
- Measure LOW duration.
- Calculate total period.
- Calculate frequency.
- Calculate duty cycle.

\\[ f=\frac{1}{T} \\]

\\[ D=\frac{T\_{ON}}{T}\times100 \\]

Example:

- Period: 1 ms.
- HIGH duration: 250 µs.

\\[ f=\frac{1}{0.001}=1000Hz \\]

\\[ D=\frac{250}{1000}\times100=25\\% \\]

## **10.4 Measuring supply ripple**

Supply ripple is the periodic or transient variation around the nominal supply voltage.

For an embedded board, excessive ripple may cause:

- ADC measurement errors.
- Radio instability.
- MCU resets.
- Peripheral malfunction.

Use a suitable probe configuration, short ground connection, appropriate bandwidth, and measurement setup recommended by the equipment manufacturer.

# **11. Practical laboratory exercises**

These exercises progress from basic circuit construction to embedded-system-oriented measurements.

## **Exercise 01 — Ohm's law verification**

**Objective:** Verify the relationship between voltage, current, and resistance.

Components:

- 5 V regulated supply.
- 1 kΩ resistor.
- Digital multimeter.
- Breadboard.
- Jumper wires.

Procedure:

1. Construct a simple resistor circuit.
2. Measure the supply voltage.
3. Measure the resistor voltage.
4. Measure current in series.
5. Calculate current using Ohm's law.
6. Compare calculated and measured results.
7. Calculate resistor power.

Expected theoretical result:

\\[ I=\frac{5}{1000}=5mA \\]

## **Exercise 02 — Series and parallel circuits**

**Objective:** Understand equivalent resistance and current distribution.

Components:

- 1 kΩ resistor.
- 2.2 kΩ resistor.
- 4.7 kΩ resistor.
- Multimeter.
- Breadboard.

Tasks:

1. Measure each resistor independently.
2. Construct a series arrangement.
3. Calculate and measure equivalent resistance.
4. Construct a parallel arrangement.
5. Compare calculated and measured values.
6. Explain measurement deviations.

## **Exercise 03 — RC charging and discharging**

**Objective:** Observe capacitor transient behavior.

Components:

- 10 kΩ resistor.
- 100 µF capacitor.
- 5 V supply.
- Oscilloscope or multimeter.

Tasks:

1. Construct an RC charging circuit.
2. Measure capacitor voltage over time.
3. Calculate its theoretical time constant.
4. Compare actual charging with the exponential model.
5. Discharge the capacitor through a suitable resistor.
6. Record the discharge curve.

Expected time constant:

\\[ \tau=10,000 \times 100\mu F=1s \\]

## **Exercise 04 — LED and transistor switching**

**Objective:** Control a load using a semiconductor switch.

Components:

- Microcontroller development board.
- LED.
- Current-limiting resistor.
- NPN transistor or suitable logic-level MOSFET.
- Flyback diode for a suitable inductive-load extension.

Tasks:

1. Drive an LED directly through a current-limiting resistor within GPIO specifications.
2. Drive a separate load using a transistor.
3. Compare the GPIO's load requirements.
4. Measure the switching waveform.
5. Observe switching behavior and temperature.

## **Exercise 05 — PWM and ADC measurement**

**Objective:** Explore the boundary between analog and digital electronics.

Components:

- Microcontroller with PWM and ADC.
- LED.
- Potentiometer.
- Oscilloscope.
- Suitable resistors.

Tasks:

1. Generate a 1 kHz PWM signal.
2. Change duty cycle from 10% to 90%.
3. Observe the waveform.
4. Measure average voltage using suitable filtering or measurement methods.
5. Read potentiometer voltage through the ADC.
6. Convert ADC codes into voltage.
7. Compare calculated and measured values.

## **Exercise 06 — Power-supply investigation**

**Objective:** Investigate supply stability and power consumption.

Tasks:

1. Measure a development board's input voltage.
2. Measure its regulated supply.
3. Observe startup voltage behavior.
4. Measure supply ripple.
5. Measure current during idle operation.
6. Measure current during active processing or radio transmission.
7. Investigate the effects of changing the load.

Use a supply with appropriate current limiting and verify all board input requirements first.

# **12. Engineering design principles and common mistakes**

| Common mistake                                     | Engineering consequence             | Better practice                                 |
| -------------------------------------------------- | ----------------------------------- | ----------------------------------------------- |
| Assuming GPIO pins can power any load              | Pin damage or unstable operation    | Check GPIO current and voltage limits           |
| Using voltage dividers as general power supplies   | Output voltage collapses under load | Use suitable regulators                         |
| Ignoring resistor power ratings                    | Overheating and failure             | Calculate power and apply derating              |
| Confusing MOSFET threshold with full enhancement   | Excessive conduction loss           | Verify \\(R\_{DS(on)}\\) at actual gate voltage |
| Ignoring inductive kickback                        | Transistor or IC damage             | Use suitable suppression                        |
| Using long capacitor connections                   | Poor high-frequency decoupling      | Place capacitors close to supply pins           |
| Sharing noisy return paths with sensitive circuits | Measurement errors and resets       | Design controlled current-return paths          |
| Ignoring absolute maximum ratings                  | Permanent component damage          | Stay within recommended operating limits        |
| Assuming nominal battery voltage is constant       | Brownouts and unreliable operation  | Analyze battery behavior under load             |
| Measuring resistance on a powered circuit          | Invalid readings or meter damage    | De-energize before resistance measurement       |

# **13. Engineering reference: essential equations**

| Concept                | Equation                                  |
| ---------------------- | ----------------------------------------- |
| Charge                 | \\(Q=It\\)                                |
| Voltage                | \\(V=W/Q\\)                               |
| Current                | \\(I=Q/t\\)                               |
| Ohm's law              | \\(V=IR\\)                                |
| Power                  | \\(P=VI\\)                                |
| Resistive power        | \\(P=I^2R\\)                              |
| Voltage-divider output | \\(V\_{out}=V\_{in}\frac{R_2}{R_1+R_2}\\) |
| Series resistance      | \\(R_T=\sum R_i\\)                        |
| Parallel resistance    | \\(1/R_T=\sum 1/R_i\\)                    |
| Capacitor charge       | \\(Q=CV\\)                                |
| Capacitor current      | \\(i=C\\,dv/dt\\)                         |
| Capacitor energy       | \\(E=\frac12 CV^2\\)                      |
| Inductor voltage       | \\(v=L\\,di/dt\\)                         |
| Inductor energy        | \\(E=\frac12 LI^2\\)                      |
| RC time constant       | \\(\tau=RC\\)                             |
| Capacitive reactance   | \\(X_C=1/(2\pi fC)\\)                     |
| Inductive reactance    | \\(X_L=2\pi fL\\)                         |
| PWM duty cycle         | \\(D=T\_{ON}/T\\)                         |
| PWM average voltage    | \\(V\_{avg}=DV\_{HIGH}\\)                 |
| ADC levels             | \\(2^N\\)                                 |
| Ideal buck output      | \\(V\_{out}=DV\_{in}\\)                   |
| Ideal boost output     | \\(V\_{out}=V\_{in}/(1-D)\\)              |
| Linear regulator loss  | \\(P\_{loss}=(V\_{in}-V\_{out})I\\)       |

# **14. Knowledge checkpoints**

Before moving to the next chapter, make sure you can answer these questions:

1. What is the difference between voltage, current, resistance, and power?
2. Why does current remain the same through series components?
3. Why does voltage remain the same across parallel branches?
4. What do KCL and KVL describe?
5. Why is a voltage divider not normally suitable as a power supply?
6. How do capacitors and inductors respond to sudden changes?
7. What does an RC time constant represent?
8. Why does an ADC's bit depth not directly establish its accuracy?
9. What is the difference between a BJT and a MOSFET?
10. Why is a MOSFET's threshold voltage insufficient for selecting a logic-level switching device?
11. Why do inductive loads require transient protection?
12. How does a buck converter differ from a linear regulator?
13. What is the difference between signal ground and protective earth?
14. Why can poor PCB return-path design cause communication errors?
15. Why should absolute maximum ratings not be treated as normal operating conditions?

# **15. Chapter assessment and applied project**

**Mini-project: Design an electronic interface for an embedded environmental monitoring node.**

The node should contain:

- A 3.3 V microcontroller.
- A temperature sensor.
- An analog light sensor.
- An indicator LED.
- A regulated power supply.
- A battery input.
- A power measurement point.

Expected engineering deliverables:

1. System power architecture.
2. Circuit schematic.
3. Component selection table.
4. Voltage and current calculations.
5. Resistor and capacitor sizing.
6. Power-budget calculation.
7. ADC resolution and measurement analysis.
8. Decoupling and grounding plan.
9. Datasheet verification.
10. Multimeter and oscilloscope test plan.

The objective is not merely to make the circuit work. It is to explain why each component is present, demonstrate that electrical limits are respected, and verify that the design behaves as expected.

## **Chapter 02 — Progress**

**Volume II — Embedded Systems Engineering**

2 / 24 completed

VOLUME COMPLETION

**8.3%**

2 completed · 22 remaining

**Completed chapters**

1. Foundations and Intellectual Principles of Embedded Systems Engineering
2. Electrical and Electronic Engineering Foundations

**Next — Chapter 03: Signals, Sensors, Actuators, and Data Acquisition**

The next chapter will cover:

1. Signal theory and physical measurement.
2. Continuous-time and discrete-time signals.
3. Signal amplitude, frequency, phase, bandwidth, and noise.
4. Sensor principles and classifications.
5. Temperature, pressure, humidity, light, motion, and position sensors.
6. Analog and digital sensor interfaces.
7. ADC sampling, quantization, and anti-aliasing.
8. Signal conditioning, amplification, and filtering.
9. Actuators: motors, solenoids, relays, valves, and piezoelectric devices.
10. Sensor calibration, accuracy, precision, uncertainty, and error analysis.
11. Data acquisition architectures and practical embedded measurement systems.