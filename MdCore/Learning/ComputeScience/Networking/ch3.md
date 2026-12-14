# **Volume IV — Networking Engineering**

## **Chapter 03 — Signals, Encoding, Bandwidth, and Transmission Media**



Chapter 03

Volume IV

Physical Layer · Signal Engineering · Transmission Systems



# **1. Introduction**

Chapter 02 established the mathematical and physical foundations of communication: frequency, wavelength, amplitude, phase, noise, SNR, Fourier analysis, and channel capacity.

This chapter moves from those foundations into practical transmission engineering.

A computer does not transmit abstract binary values directly through a cable or through the air. It must transform digital information into physical signals that a receiver can recognize.

For example, consider a binary sequence:

```
101100101011
```

A communication system must determine:

- How each bit is represented physically.
- Whether a bit is represented by a voltage level or a transition.
- How the receiver identifies bit boundaries.
- How the receiver distinguishes adjacent symbols.
- How the signal behaves within the available bandwidth.
- How the physical channel affects the signal.
- How the receiver reconstructs the original bit sequence.

These are the concerns of signal encoding and physical-layer engineering.

This chapter covers the engineering methods used to transform information into electrical, optical, and electromagnetic signals.

# **2. The Transmission Architecture**

A digital communication system can be divided into several functional stages.

```
                 TRANSMITTER

+-----------------------------+
| Application / Source Data   |
+--------------+--------------+
               |
               v
+-----------------------------+
| Framing and Serialization   |
+--------------+--------------+
               |
               v
+-----------------------------+
| Line Coding / Scrambling    |
+--------------+--------------+
               |
               v
+-----------------------------+
| Symbol Mapping / Modulation |
+--------------+--------------+
               |
               v
+-----------------------------+
| Transmit Signal Processing  |
+--------------+--------------+
               |
               v
+-----------------------------+
| Physical Transmitter        |
+--------------+--------------+
               |
               v
       COMMUNICATION CHANNEL
               |
               v
                 RECEIVER

+-----------------------------+
| Physical Receiver           |
+--------------+--------------+
               |
               v
+-----------------------------+
| Signal Conditioning         |
+--------------+--------------+
               |
               v
+-----------------------------+
| Synchronization / Detection |
+--------------+--------------+
               |
               v
+-----------------------------+
| Demodulation / Decoding     |
+--------------+--------------+
               |
               v
+-----------------------------+
| Frame Reconstruction        |
+--------------+--------------+
               |
               v
+-----------------------------+
| Recovered Data              |
+-----------------------------+
```

Not every system uses every stage in exactly this arrangement. Some functions are combined, moved into integrated circuits, or performed using digital signal processors.

Nevertheless, this architecture provides a useful conceptual model.

## **2.1 Bits, symbols, and waveforms**

Three concepts must be distinguished.

**Bit:** A binary information unit with a value of 0 or 1.

**Symbol:** A member of a defined set of transmission states. A symbol may represent one or multiple bits.

**Waveform:** The physical or mathematical signal used to represent the transmitted symbols.

Example:

```
Information bits:
1 0 1 1 0 0 1 0

Symbol mapping:
S1 S0 S1 S1 S0 S0 S1 S0

Physical waveform:
____      ________
    |____|        |____ ...
```

The exact waveform depends on the encoding and modulation scheme.

## **2.2 Bit rate and symbol rate**

Bit rate measures information bits transmitted per second.

\\[ R_b=\frac{\text{Number of transmitted bits}}{\text{Time}} \\]

Symbol rate measures symbols transmitted per second.

\\[ R_s=\frac{\text{Number of transmitted symbols}}{\text{Time}} \\]

If every symbol represents \\(k\\) bits:

\\[ R_b=kR_s \\]

For an \\(M\\)-ary modulation scheme with equally likely symbol states:

\\[ k=\log_2(M) \\]

Therefore:

\\[ R_b=R_s\log_2(M) \\]

Example:

A system uses 64 distinct symbols.

\\[ \log_2(64)=6 \\]

At 2 million symbols per second:

\\[ R_b=2\times10^6\times6 \\]

\\[ \boxed{R_b=12\text{ Mbps}} \\]

This is the uncoded bit rate represented by the symbols. Actual useful throughput is reduced by coding, framing, synchronization, and protocol overhead.

# **3. Line Coding**

Line coding converts a binary sequence into a signal suitable for transmission over a physical medium.

It determines how binary values correspond to signal levels or transitions.

Line coding is particularly important in baseband communication systems.

## **3.1 Why line coding is necessary**

A simple digital representation might use:

- High voltage for 1.
- Low voltage for 0.

However, this approach can introduce problems.

Consider:

```
00000000000000000000
```

If the signal remains at a constant voltage for a long period, the receiver may struggle to maintain timing synchronization.

Other problems include:

- DC components.
- Baseline wander.
- Clock recovery difficulties.
- Signal bandwidth requirements.
- Noise sensitivity.
- Long sequences without transitions.

A good line code attempts to address some or all of these problems.

Important design properties include:

1. Synchronization capability.
2. Bandwidth efficiency.
3. DC balance.
4. Error detection properties.
5. Implementation complexity.
6. Signal robustness.

## **3.2 Non-Return-to-Zero (NRZ)**

NRZ is a family of line-coding methods in which the signal does not necessarily return to a neutral reference level between consecutive bits.

Two important variants are:

- NRZ-Level.
- NRZ-Inverted.

### **NRZ-Level**

In a simple polar NRZ-L representation:

- Bit 1 corresponds to positive voltage.
- Bit 0 corresponds to negative voltage.

Example:

```
Bits:    1    0    1    1    0    0    1

Level:   +    -    +    +    -    -    +
```

Illustrative waveform:

```
 +V      ┌───┐   ┌───────┐       ┌───┐
         │   │   │       │       │   │
  0 ─────┘   └───┘       └───────┘   └──
        1   0   1   1   0   0   1
```

Advantages:

- Simple implementation.
- Low transition overhead for some patterns.
- Straightforward encoding.

Disadvantages:

- Long runs of identical bits create synchronization challenges.
- DC content may be present.
- Receiver clock recovery may be difficult.

### **NRZ-Inverted (NRZI)**

NRZI represents information through transitions rather than directly through voltage levels.

One convention is:

- Bit 1 causes a transition.
- Bit 0 causes no transition.

The opposite convention is also possible.

Example using the first convention:

```
Bits:       1    0    1    1    0    0    1

Transition: T    -    T    T    -    -    T
```

NRZI can be useful when combined with bit stuffing or other techniques that ensure adequate transitions.

It is important not to confuse NRZI with NRZ-L: the same bit sequence can produce different waveforms.

## **3.3 Return-to-Zero (RZ)**

In RZ coding, the signal returns to a reference level during each bit interval.

Conceptually:

```
Bit 1:  HIGH -> ZERO
Bit 0:  LOW  -> ZERO
```

Advantages:

- More transitions may help synchronization.
- Bit boundaries can be easier to identify in some implementations.

Disadvantages:

- Typically requires more bandwidth than comparable NRZ signaling.
- Increased transitions may increase implementation complexity.

## **3.4 Manchester encoding**

Manchester encoding represents each bit using a transition in the middle of the bit period.

A common convention is:

- 0: high-to-low transition.
- 1: low-to-high transition.

Some systems use the opposite convention, so the specific standard must be consulted.

Illustrative representation:

```
Bit 0:  HIGH | LOW
Bit 1:  LOW  | HIGH
```

For example:

```
Bits:        1       0       1       1       0

Manchester:  L-H     H-L     L-H     L-H     H-L
```

Advantages:

- Regular transitions support clock recovery.
- No long constant-level sequence under the standard encoding.
- Self-clocking behavior.

Disadvantages:

- More transitions than basic NRZ.
- Higher signaling bandwidth requirements.

Traditional 10 Mbps Ethernet, specified by IEEE 802.3 10BASE-T, uses Manchester encoding.

## **3.5 Differential Manchester encoding**

Differential Manchester encoding always includes a mid-bit transition for clock synchronization.

The presence or absence of a transition at the beginning of a bit interval represents the data value.

One common convention is:

- 0: transition at the beginning.
- 1: no transition at the beginning.

Advantages:

- Clock synchronization.
- Differential interpretation makes the code less sensitive to absolute signal polarity.
- Useful for systems where transition detection is more reliable than absolute voltage interpretation.

The convention must be specified because different implementations may define the bit mapping differently.

## **3.6 Line coding comparison**

| Scheme                  | Data representation              | Synchronization                | Main trade-off                |
| ----------------------- | -------------------------------- | ------------------------------ | ----------------------------- |
| NRZ-L                   | Signal level                     | Can be difficult for long runs | Simple, potentially DC-rich   |
| NRZI                    | Signal transitions               | Depends on transition density  | Useful with additional coding |
| RZ                      | Pulse returns to reference       | Often improved                 | Higher bandwidth              |
| Manchester              | Mid-bit transition               | Strong                         | Higher bandwidth              |
| Differential Manchester | Mid-bit and boundary transitions | Strong                         | More complex decoding         |

# **4. Block Coding**

Block coding transforms groups of input bits into longer codewords.

The additional bits introduce structure that can improve synchronization, provide limited error detection, or constrain the transmitted patterns.

## **4.1 Basic block-coding model**

Suppose an input contains \\(m\\) bits.

A block encoder transforms them into \\(n\\) bits:

\\[ mB\rightarrow nB \\]

The coding rate is:

\\[ R_c=\frac{m}{n} \\]

For a 4B/5B scheme:

\\[ R_c=\frac{4}{5}=0.8 \\]

Therefore, 80% of the encoded bitstream consists of original data bits.

The remaining 20% is coding overhead.

## **4.2 4B/5B encoding**

4B/5B maps every 4-bit input group to a 5-bit output codeword.

Examples from the standard 4B/5B code table include:

| Input | Output |
| ----- | ------ |
| 0000  | 11110  |
| 0001  | 01001  |
| 0010  | 10100  |
| 0011  | 10101  |
| 0100  | 01010  |
| 0101  | 01011  |
| 0110  | 01110  |
| 0111  | 01111  |

The encoder selects codewords designed to avoid excessively long runs without transitions when used with the appropriate downstream line code.

Some codewords are reserved for control and special functions.

4B/5B was used in technologies such as 100BASE-X Ethernet and FDDI.

## **4.3 8B/10B encoding**

8B/10B transforms 8-bit input groups into 10-bit code groups.

Its goals include:

- DC balance.
- Bounded run length.
- Clock recovery.
- Control-character representation.
- Error detection of certain invalid code groups.

Coding efficiency:

\\[ R_c=\frac{8}{10}=0.8 \\]

Therefore, its coding overhead is 25% relative to the original 8-bit payload.

It has been used in technologies such as:

- Gigabit Ethernet 1000BASE-X.
- Fibre Channel.
- Various high-speed serial interfaces.

## **4.4 64B/66B encoding**

64B/66B transforms 64-bit blocks into 66-bit blocks.

Two synchronization header bits are added.

Coding efficiency:

\\[ R_c=\frac{64}{66} \\]

\\[ R_c\approx0.9697 \\]

This is approximately 96.97% coding efficiency.

It offers significantly lower coding overhead than 8B/10B.

64B/66B is used in high-speed Ethernet physical-layer technologies.

## **4.5 Coding comparison**

| Coding method | Input   | Output  | Efficiency |
| ------------- | ------- | ------- | ---------- |
| 4B/5B         | 4 bits  | 5 bits  | 80%        |
| 8B/10B        | 8 bits  | 10 bits | 80%        |
| 64B/66B       | 64 bits | 66 bits | 96.97%     |

A crucial distinction:

**Block coding is not identical to error-correcting coding.**

Some block codes primarily constrain signal patterns and facilitate synchronization. Other codes are specifically designed to detect or correct errors.

# **5. Scrambling**

Scrambling transforms transmitted bit patterns to improve transmission characteristics.

Unlike encryption, scrambling is not intended to provide confidentiality.

It commonly uses deterministic pseudo-random sequences or carefully designed transformation rules.

## **5.1 Why scrambling is needed**

Consider a transmission containing a long sequence of zeros:

```
000000000000000000000000
```

Depending on the underlying line code, this can create:

- Insufficient transitions.
- Clock recovery difficulties.
- Baseline problems.
- Undesirable spectral characteristics.

A scrambler changes the bit pattern in a reversible way.

## **5.2 Additive scrambling**

An additive scrambler combines input bits with a pseudo-random sequence using XOR.

\\[ y[n]=x[n]\oplus p[n] \\]

Where:

- \\(x[n]\\): original input bit.
- \\(p[n]\\): pseudo-random sequence bit.
- \\(y[n]\\): scrambled output.

At the receiver:

\\[ x[n]=y[n]\oplus p[n] \\]

Because:

\\[ a\oplus b\oplus b=a \\]

The original bitstream can be recovered if the receiver maintains the correct sequence and synchronization.

## **5.3 LFSR-based scrambling**

A Linear Feedback Shift Register (LFSR) uses shift-register stages and feedback taps.

Conceptual structure:

```
        +----------------------+
        |                      |
        v                      |
+-----+   +-----+   +-----+   +-----+
| Q3  |-->| Q2  |-->| Q1  |-->| Q0  |
+-----+   +-----+   +-----+   +-----+
   |                           |
   +------------ XOR ----------+
```

An LFSR can generate deterministic pseudo-random sequences.

Its behavior depends on:

- Register length.
- Feedback polynomial.
- Initial state.
- Tap positions.
- Shift direction.

A maximal-length LFSR with \\(n\\) stages can generate a sequence of length:

\\[ 2^n-1 \\]

under suitable polynomial and nonzero initial-state conditions.

## **5.4 Scrambling versus encryption**

| Scrambling                                    | Encryption                               |
| --------------------------------------------- | ---------------------------------------- |
| Improves transmission properties              | Protects confidentiality                 |
| Often uses deterministic transformations      | Uses cryptographic algorithms            |
| Usually not designed to resist attackers      | Designed to resist unauthorized recovery |
| May be reversible without a secret key        | Requires appropriate cryptographic keys  |
| Physical-layer or link implementation concern | Security architecture concern            |

Never treat a communications scrambler as a security control.

# **6. Baseband and Passband Transmission**

A communication system can transmit signals using baseband or passband techniques.

## **6.1 Baseband transmission**

Baseband transmission sends a signal directly through a channel without first shifting it onto a separate high-frequency carrier.

The signal occupies a frequency range starting near DC, subject to the specific encoding and physical-layer implementation.

Examples:

- Traditional Ethernet over copper.
- Many short-range digital serial links.
- Certain digital communication buses.

## **6.2 Passband transmission**

Passband transmission modulates information onto a carrier frequency.

A carrier can be expressed as:

\\[ c(t)=A_c\cos(2\pi f_ct+\phi) \\]

Where:

- \\(A_c\\): carrier amplitude.
- \\(f_c\\): carrier frequency.
- \\(\phi\\): carrier phase.

The information changes one or more carrier properties.

Examples:

- Wi-Fi.
- Cellular radio.
- Satellite communications.
- Broadcast radio.

## **6.3 Comparison**

| Property             | Baseband                        | Passband                              |
| -------------------- | ------------------------------- | ------------------------------------- |
| Signal placement     | Near baseband frequencies       | Around a carrier frequency            |
| Modulation           | May use line coding             | Uses carrier modulation               |
| Common medium        | Copper and some optical systems | Wireless and radio systems            |
| Frequency allocation | Depends on channel design       | Usually tied to allocated RF channels |
| Examples             | Ethernet baseband signaling     | Wi-Fi and cellular radio              |

Optical fiber systems can also use sophisticated optical modulation around an optical carrier, so baseband/passband should not be interpreted as simply copper versus wireless.

# **7. Signal Shaping and Pulse Engineering**

A transmitted digital signal is not an ideal square wave.

Physical channels have limited bandwidth, and sharp transitions contain high-frequency components.

Pulse shaping controls the waveform to improve transmission performance.

## **7.1 Ideal rectangular pulses**

A rectangular pulse has abrupt transitions.

Its frequency spectrum contains a sinc-shaped envelope with theoretically unbounded frequency extent.

This means a perfect rectangular pulse cannot be transmitted through a channel with finite bandwidth without distortion.

## **7.2 Inter-Symbol Interference**

Inter-Symbol Interference (ISI) occurs when the waveform associated with one symbol affects the detection of neighboring symbols.

Conceptually:

```
Ideal symbols:

   /\       /\       /\
  /  \     /  \     /  \
 /    \___/    \___/    \__

Distorted symbols:

   /\____
  /      \____
 /            \____
```

The overlapping waveforms make symbol decisions more difficult.

ISI can be caused by:

- Limited channel bandwidth.
- Multipath propagation.
- Dispersion.
- Reflections.
- Poor equalization.

## **7.3 Nyquist pulse shaping**

The Nyquist criterion for zero inter-symbol interference describes pulse shapes whose sampled responses at symbol decision times avoid interference from neighboring symbols.

An ideal sinc pulse satisfies the zero-ISI criterion.

However, ideal sinc pulses extend infinitely in time and are not directly practical.

## **7.4 Raised-cosine filtering**

Raised-cosine filtering is widely used in digital communication systems.

Its roll-off factor is:

\\[ 0\leq\alpha\leq1 \\]

The theoretical required bandwidth for a raised-cosine pulse at symbol rate \\(R_s\\) is:

\\[ B=\frac{R_s}{2}(1+\alpha) \\]

Where the stated bandwidth is the one-sided baseband bandwidth under the conventional real low-pass formulation.

Interpretation:

- \\(\alpha=0\\): minimum theoretical bandwidth, long time-domain tails.
- \\(\alpha=1\\): wider bandwidth, faster pulse decay.
- Intermediate values: trade-off between bandwidth and time-domain behavior.

Root-raised-cosine filters are commonly split between transmitter and receiver.

# **8. Clock Recovery and Synchronization**

Digital receivers need to determine where each bit or symbol begins and ends.

This is known as synchronization.

## **8.1 Why synchronization matters**

Suppose a transmitter sends:

```
101101001011
```

The receiver must determine the correct sampling instants.

If it samples too early or too late, it may interpret the wrong symbol.

Sources of synchronization error include:

- Clock frequency differences.
- Clock phase differences.
- Jitter.
- Propagation delay variations.
- Signal distortion.
- Missing transitions.

## **8.2 Clock recovery**

Clock recovery reconstructs the timing reference from the received signal.

Common approaches include:

- Transition-based timing recovery.
- Phase-locked loops.
- Oversampling.
- Digital timing recovery.
- Embedded clock techniques.

## **8.3 Phase-Locked Loop**

A Phase-Locked Loop (PLL) is a feedback system used to synchronize an oscillator with a reference signal.

A conceptual PLL contains:

```
+----------------+
| Phase Detector |
+-------+--------+
        |
        v
+----------------+
| Loop Filter    |
+-------+--------+
        |
        v
+----------------+
| Controlled     |
| Oscillator     |
+-------+--------+
        |
        +---------- Feedback
```

Applications include:

- Clock recovery.
- Frequency synthesis.
- Carrier recovery.
- Clock generation.
- High-speed serial interfaces.

## **8.4 Jitter**

Jitter is the variation of a signal transition's timing from its ideal position.

It can be expressed in:

- Seconds.
- Picoseconds.
- Unit intervals (UI).

One Unit Interval is the duration of one symbol period.

\\[ UI=\frac{1}{R_s} \\]

Example:

At 10 Gbaud:

\\[ UI=\frac{1}{10^{10}} \\]

\\[ UI=100\text{ ps} \\]

A timing error of 10 ps corresponds to:

\\[ \frac{10}{100}=0.1UI \\]

Jitter is particularly important in high-speed serial communication systems.

# **9. Copper Transmission Engineering**

Copper transmission remains important in Ethernet, industrial communication, embedded systems, and telecommunications.

## **9.1 Electrical transmission model**

A copper cable can be modeled using distributed electrical properties:

- Resistance \\(R\\).
- Inductance \\(L\\).
- Capacitance \\(C\\).
- Conductance \\(G\\).

These parameters influence signal propagation and loss.

A simplified distributed transmission-line model:

```
   R        L
---/\/\-----UUU-----/\/\-----UUU---
       |                 |
       C                 C
       |                 |
      GND               GND
```

A real transmission line has these properties distributed along its length rather than concentrated at isolated components.

## **9.2 Characteristic impedance**

Characteristic impedance is a fundamental property of a transmission line.

For an idealized lossless transmission line:

\\[ Z_0=\sqrt{\frac{L}{C}} \\]

Where:

- \\(L\\): inductance per unit length.
- \\(C\\): capacitance per unit length.

Common nominal characteristic impedances include:

- 50 Ω for many RF systems.
- 75 Ω for many video and coaxial systems.
- 100 Ω differential for many Ethernet twisted-pair interfaces.

## **9.3 Impedance mismatch**

When the load impedance differs from the transmission line's characteristic impedance, some signal energy may be reflected.

The voltage reflection coefficient is:

\\[ \Gamma=\frac{Z_L-Z_0}{Z_L+Z_0} \\]

Where:

- \\(Z_L\\): load impedance.
- \\(Z_0\\): characteristic impedance.

If:

\\[ Z_L=Z_0 \\]

Then:

\\[ \Gamma=0 \\]

There is no reflection in the ideal matched case.

## **9.4 Return loss**

Return loss measures reflected signal power relative to incident signal power.

\\[ RL=-20\log\_{10}|\Gamma| \\]

A higher positive return-loss value generally indicates a better impedance match.

Return loss is an important parameter in high-speed copper and RF links.

## **9.5 Insertion loss**

Insertion loss describes the reduction in signal power resulting from inserting a component or transmission path.

It is typically expressed in decibels.

It can be affected by:

- Cable length.
- Frequency.
- Material properties.
- Connectors.
- Cable installation.
- Temperature.

## **9.6 Crosstalk in twisted-pair systems**

Crosstalk occurs when electrical energy couples between neighboring pairs.

Two important measurements are:

- NEXT: Near-End Crosstalk.
- FEXT: Far-End Crosstalk.

NEXT measures coupling observed near the transmitting end of the disturbed link.

FEXT measures coupling observed near the far end.

Modern Ethernet systems use sophisticated signal processing to compensate for channel impairments, but cable construction and installation remain critical.

## **9.7 Ethernet over copper**

Common Ethernet twisted-pair standards include:

| Standard   | Nominal data rate | Typical maximum channel reach           |
| ---------- | ----------------- | --------------------------------------- |
| 10BASE-T   | 10 Mbps           | 100 m                                   |
| 100BASE-TX | 100 Mbps          | 100 m                                   |
| 1000BASE-T | 1 Gbps            | 100 m                                   |
| 10GBASE-T  | 10 Gbps           | 100 m with suitable Category 6A cabling |

The 100 m channel reach is dependent on the applicable cabling category, installation, and standard requirements.

The Ethernet physical layer is not simply a matter of placing binary voltage levels on a wire. Modern implementations include sophisticated DSP, echo cancellation, equalization, and coding.

# **10. Optical Transmission Engineering**

Optical communication is fundamental to high-capacity networks.

It provides high bandwidth, long transmission distances, and immunity to ordinary electromagnetic interference in the optical medium itself.

## **10.1 Optical transmission architecture**

```
+-------------------+
| Electrical Data   |
+---------+---------+
          |
          v
+-------------------+
| Optical Transmit  |
| Driver            |
+---------+---------+
          |
          v
+-------------------+
| Laser / Light     |
| Source            |
+---------+---------+
          |
          v
+-------------------+
| Optical Fiber     |
+---------+---------+
          |
          v
+-------------------+
| Photodetector     |
+---------+---------+
          |
          v
+-------------------+
| Electrical Signal |
| Processing        |
+---------+---------+
          |
          v
+-------------------+
| Recovered Data    |
+-------------------+
```

## **10.2 Optical transmitters**

Common optical sources include:

- LEDs.
- Laser diodes.

Laser-based transmitters are widely used in high-speed and long-distance optical communication.

## **10.3 Photodetectors**

Photodetectors convert incoming optical energy into electrical signals.

Common types include:

- PIN photodiodes.
- Avalanche photodiodes (APDs).

The receiver then amplifies, conditions, and processes the electrical signal.

## **10.4 Optical wavelengths**

Common telecommunications wavelength regions include:

- 850 nm.
- 1310 nm.
- 1490 nm.
- 1550 nm.

Their suitability depends on fiber characteristics, transmitter design, receiver sensitivity, and the application.

## **10.5 Optical attenuation**

Optical attenuation is commonly expressed in dB/km.

A simplified link-loss equation:

\\[ L\_{total}=\alpha d+L_c+L_s+L_o \\]

Where:

- \\(\alpha\\): fiber attenuation in dB/km.
- \\(d\\): fiber length in km.
- \\(L_c\\): connector losses.
- \\(L_s\\): splice losses.
- \\(L_o\\): other optical losses.

Example:

- Fiber attenuation = 0.25 dB/km.
- Distance = 20 km.
- Connector loss = 1 dB.
- Splice loss = 0.5 dB.

\\[ L\_{total}=0.25(20)+1+0.5 \\]

\\[ \boxed{L\_{total}=6.5\text{ dB}} \\]

This excludes additional engineering margin and other system-specific penalties.

## **10.6 Optical dispersion**

Optical dispersion causes transmitted pulses to spread over time.

This can reduce the maximum usable bit rate over a given distance.

Types:

**Modal dispersion**

Occurs in multimode fiber because different propagation modes travel along different optical paths.

**Chromatic dispersion**

Different optical wavelengths travel at different group velocities.

**Polarization-mode dispersion**

Different polarization components may experience different propagation delays.

## **10.7 Optical transceivers**

An optical transceiver combines transmitting and receiving functions.

Common form factors include:

- SFP.
- SFP+.
- SFP28.
- QSFP+.
- QSFP28.
- QSFP-DD.
- OSFP.

Examples of applications:

| Form factor | Typical application                 |
| ----------- | ----------------------------------- |
| SFP         | 1G Ethernet and other interfaces    |
| SFP+        | 10G Ethernet                        |
| SFP28       | 25G Ethernet                        |
| QSFP+       | 40G Ethernet                        |
| QSFP28      | 100G Ethernet                       |
| QSFP-DD     | Higher-speed optical interfaces     |
| OSFP        | High-density, high-speed networking |

These form factors support multiple rates and technologies depending on the specific module.

# **11. Wireless Transmission Engineering**

Wireless networks transmit signals using electromagnetic waves through an unguided medium.

## **11.1 Wireless transmission architecture**

```
+----------------------+
| Digital Information  |
+----------+-----------+
           |
           v
+----------------------+
| Encoding and FEC     |
+----------+-----------+
           |
           v
+----------------------+
| Digital Modulation   |
+----------+-----------+
           |
           v
+----------------------+
| RF Transmitter       |
+----------+-----------+
           |
           v
+----------------------+
| Power Amplifier      |
+----------+-----------+
           |
           v
+----------------------+
| Antenna              |
+----------+-----------+
           |
           v
       RADIO CHANNEL
           |
           v
+----------------------+
| Receiving Antenna    |
+----------+-----------+
           |
           v
+----------------------+
| RF Front End         |
+----------+-----------+
           |
           v
+----------------------+
| Demodulation and FEC |
+----------+-----------+
           |
           v
+----------------------+
| Recovered Data       |
+----------------------+
```

## **11.2 Antenna fundamentals**

An antenna converts electrical signals into electromagnetic waves and vice versa.

Important properties:

- Radiation pattern.
- Gain.
- Polarization.
- Efficiency.
- Directivity.
- Impedance.
- Bandwidth.

## **11.3 Antenna gain**

Antenna gain describes directional concentration of radiated power relative to a reference antenna.

Common units:

- dBi: relative to an ideal isotropic radiator.
- dBd: relative to a half-wave dipole.

Antenna gain does not create additional energy. It redistributes radiation spatially.

## **11.4 Polarization**

Polarization describes the orientation of the electric field.

Examples:

- Vertical polarization.
- Horizontal polarization.
- Circular polarization.
- Elliptical polarization.

A mismatch in polarization can introduce additional signal loss.

## **11.5 Multipath propagation**

Wireless signals may reach a receiver through multiple paths.

```
                  Reflection
              +----------------+
              |                |
              v                |
+----------+  Direct path  +----------+
| Sender   | ------------> | Receiver |
+----------+                +----------+
      \                           ^
       \                          |
        \------ Reflection -------+
```

Multipath can cause:

- Constructive interference.
- Destructive interference.
- Frequency-selective fading.
- Time-varying signal quality.

## **11.6 Fading**

Fading describes variations in received signal strength or phase.

Two important categories:

**Large-scale fading**

Associated with distance-dependent path loss and shadowing.

**Small-scale fading**

Associated with rapid signal variation caused by multipath and motion.

Wireless systems use diversity, equalization, coding, interleaving, and adaptive modulation to manage these effects.

# **12. Multiplexing and Multiple Access**

Multiplexing allows multiple signals to share a physical communication resource.

Multiple access describes how multiple users or devices share a common communication medium.

The concepts overlap, but they are not identical.

## **12.1 Frequency Division Multiplexing**

FDM allocates separate frequency regions to different signals.

```
Frequency
   |
   v

+----------+----------+----------+
| Channel A| Channel B| Channel C|
+----------+----------+----------+
```

Each signal occupies a distinct frequency range.

## **12.2 Time Division Multiplexing**

TDM assigns different time intervals to different signals.

```
Time -->

+---------+---------+---------+---------+
| User A  | User B  | User C  | User A  |
+---------+---------+---------+---------+
```

## **12.3 Wavelength Division Multiplexing**

WDM allows multiple optical wavelengths to share one optical fiber.

Each wavelength can carry a separate data channel.

## **12.4 Code Division Multiple Access**

CDMA uses spreading codes to distinguish multiple users sharing a common frequency and time resource.

## **12.5 Orthogonal Frequency Division Multiplexing**

OFDM divides a channel into multiple closely spaced orthogonal subcarriers.

Its advantages include:

- Efficient use of spectrum.
- Better handling of frequency-selective channels.
- Flexible resource allocation.
- Compatibility with advanced coding and modulation.

## **12.6 Orthogonal Frequency Division Multiple Access**

OFDMA extends the OFDM resource structure to support multiple users.

Different users can be allocated different groups of subcarriers and time resources.

It is used in technologies such as Wi-Fi 6 and 5G NR.

## **12.7 Multiplexing comparison**

| Technique | Resource separation                     |
| --------- | --------------------------------------- |
| FDM       | Frequency                               |
| TDM       | Time                                    |
| WDM       | Optical wavelength                      |
| CDMA      | Code                                    |
| OFDM      | Orthogonal subcarriers                  |
| OFDMA     | Subcarrier and time-resource allocation |

# **13. Transmission Efficiency and Overhead**

A communication link's raw physical-layer bit rate is not necessarily equal to its useful application throughput.

Several mechanisms consume transmission resources.

Examples:

- Line coding.
- Block coding.
- Forward error correction.
- Framing.
- Preamble and synchronization.
- Inter-frame gaps.
- Acknowledgments.
- Retransmissions.
- Protocol headers.

## **13.1 Coding efficiency**

For a block code that maps \\(m\\) information bits to \\(n\\) transmitted bits:

\\[ \eta_c=\frac{m}{n} \\]

Example:

64B/66B:

\\[ \eta_c=\frac{64}{66} \\]

\\[ \eta_c\approx96.97\\% \\]

## **13.2 Effective data rate**

A simplified estimate is:

\\[ R\_{effective}=R\_{raw}\times\eta \\]

Where \\(\eta\\) represents the combined efficiency of coding and protocol overhead.

Example:

A raw link rate of 1 Gbps with an illustrative combined efficiency of 90%:

\\[ R\_{effective}=1\times0.90 \\]

\\[ \boxed{R\_{effective}=900\text{ Mbps}} \\]

The actual result depends on the link standard, frame sizes, traffic patterns, and measurement layer.

## **13.3 Goodput**

Goodput is the rate of successfully delivered useful application data.

It excludes overhead such as:

- Protocol headers.
- Retransmitted data.
- Control information.
- Other non-payload transmission.

For example, a file transfer achieving 850 Mbps of useful payload over a nominal 1 Gbps Ethernet connection has:

\\[ Goodput=850\text{ Mbps} \\]

Goodput is often more meaningful to application performance than raw link speed.

# **14. Physical-Layer Standards and Ethernet Examples**

The IEEE 802.3 family defines Ethernet technologies, including physical-layer specifications.

Ethernet PHYs differ in:

- Transmission medium.
- Signaling method.
- Encoding.
- Modulation.
- Lane count.
- Data rate.
- Reach.
- Connector and optical requirements.

## **14.1 Ethernet PHY terminology**

Examples:

- 10BASE-T.
- 100BASE-TX.
- 1000BASE-T.
- 10GBASE-T.
- 10GBASE-SR.
- 10GBASE-LR.
- 25GBASE-SR.
- 100GBASE-SR4.
- 100GBASE-LR4.

The names encode useful clues about the technology, but the specific standard defines the actual implementation.

## **14.2 Copper versus optical Ethernet**

| Characteristic       | Copper Ethernet              | Optical Ethernet                       |
| -------------------- | ---------------------------- | -------------------------------------- |
| Medium               | Copper cable                 | Optical fiber                          |
| Signal               | Electrical                   | Optical                                |
| EMI susceptibility   | Can be affected              | Fiber itself is immune to ordinary EMI |
| Typical applications | LAN access                   | Backbone, uplinks, data centers        |
| Reach                | Standard and cable dependent | Module and fiber dependent             |
| Transceiver          | Copper PHY                   | Optical transceiver                    |

## **14.3 Auto-negotiation**

Auto-negotiation allows connected Ethernet devices to exchange capabilities and select compatible operating parameters.

Depending on the PHY, these may include:

- Speed.
- Duplex.
- Pause capabilities.
- Other PHY-specific capabilities.

A mismatch or configuration problem can lead to degraded link operation or failure to establish connectivity.

## **14.4 Duplex**

**Half-duplex:** Communication can occur in both directions, but not simultaneously.

**Full-duplex:** Communication can occur in both directions simultaneously.

Modern switched Ethernet generally operates in full-duplex mode.

Duplex mismatches can cause severe performance problems.

# **15. Physical-Layer Troubleshooting**

Physical-layer faults can appear as application or transport failures.

An engineer should therefore examine the physical link before assuming that an application is defective.

## **15.1 Common symptoms**

| Symptom                 | Possible cause                                  |
| ----------------------- | ----------------------------------------------- |
| Link does not come up   | Cable, transceiver, power, compatibility        |
| Frequent disconnections | Physical instability, connector issues          |
| High CRC errors         | Signal integrity problems                       |
| Low throughput          | Negotiation, interference, errors, congestion   |
| High retransmissions    | Packet corruption or loss                       |
| Fiber link instability  | Dirty connectors, bending, optical power issues |
| Wireless fluctuation    | Interference, fading, obstructions              |
| Duplex mismatch         | Inconsistent interface configuration            |

## **15.2 Copper testing**

Useful instruments include:

- Cable testers.
- Cable certifiers.
- Time-domain reflectometers (TDR).
- Oscilloscopes.
- Ethernet test equipment.

A TDR sends a signal into a cable and analyzes reflections to identify impedance changes or faults.

## **15.3 Optical testing**

Useful tools include:

- Optical power meters.
- Optical light sources.
- Optical time-domain reflectometers (OTDR).
- Fiber inspection microscopes.
- Optical spectrum analyzers.

An OTDR can help locate fiber faults, connectors, splices, and attenuation events.

## **15.4 Wireless testing**

Useful tools include:

- Spectrum analyzers.
- Wi-Fi analyzers.
- RF power meters.
- Directional antennas.
- Wireless site-survey tools.

A wireless investigation should consider both signal strength and signal quality.

A strong received signal can still perform poorly when interference is high.

## **15.5 Linux interface inspection**

Useful Linux commands include:

```
ip link show
```

Displays network interfaces and link state.

```
ip -s link show
```

Displays interface statistics.

```
ethtool eth0
```

Displays Ethernet link information when supported.

```
ethtool -S eth0
```

Displays driver and hardware statistics when supported.

```
ethtool -i eth0
```

Displays driver information.

```
dmesg | grep -i -E 'link|ethernet|firmware'
```

Searches kernel messages for relevant events.

```
cat /sys/class/net/eth0/carrier
```

Reads the carrier state for a supported interface.

# **16. Practical Laboratory Exercises**

These exercises connect the theory with actual implementation.

## **Lab 1 — Implement NRZ-L encoding**

```
bits = [1, 0, 1, 1, 0, 0, 1]high = 1low = -1encoded = [    high if bit == 1 else low    for bit in bits]print("Bits:   ", bits)print("Encoded:", encoded)
```

Tasks:

1. Change the input bit sequence.
2. Generate a sequence containing 20 zeros.
3. Generate a sequence containing 20 ones.
4. Explain the synchronization problem with long runs.
5. Compare the result with NRZI.

## **Lab 2 — Implement NRZI**

Use the convention that a 1 causes a transition and a 0 causes no transition.

```
def nrzi_encode(bits, initial_level=0):    level = initial_level    output = []    for bit in bits:        if bit == 1:            level = 1 - level        output.append(level)    return outputbits = [1, 0, 1, 1, 0, 0, 1]print(nrzi_encode(bits))
```

Tasks:

1. Change the initial level.
2. Encode a long sequence of zeros.
3. Encode a long sequence of ones.
4. Explain why a transition-based encoding can still have synchronization limitations.

## **Lab 3 — Implement 4B/5B encoding**

```
four_b_five_b = {    "0000": "11110",    "0001": "01001",    "0010": "10100",    "0011": "10101",    "0100": "01010",    "0101": "01011",    "0110": "01110",    "0111": "01111",}def encode_4b5b(bits):    if len(bits) % 4 != 0:        raise ValueError("Input must contain complete 4-bit groups")    output = []    for i in range(0, len(bits), 4):        group = bits[i:i + 4]        if group not in four_b_five_b:            raise ValueError(f"Codeword not defined: {group}")        output.append(four_b_five_b[group])    return "".join(output)print(encode_4b5b("000100100011"))
```

This is a partial encoder containing only eight data mappings. A complete implementation requires the full data and control code table.

Tasks:

1. Complete the mapping.
2. Implement a decoder.
3. Reject invalid code groups.
4. Calculate coding overhead.
5. Compare 4B/5B with 8B/10B.

## **Lab 4 — Generate a digital pulse waveform**

```
import numpy as npimport matplotlib.pyplot as pltbits = [1, 0, 1, 1, 0, 0, 1]samples_per_bit = 100signal = np.repeat(    bits,    samples_per_bit)time = np.arange(len(signal))plt.plot(time, signal)plt.xlabel("Sample")plt.ylabel("Signal Level")plt.title("Digital NRZ Waveform")plt.grid()plt.show()
```

Tasks:

1. Generate an NRZ-L waveform.
2. Generate an NRZI waveform.
3. Compare their transition counts.
4. Implement Manchester encoding.
5. Compare the number of transitions.

## **Lab 5 — Simulate a noisy digital channel**

```
import numpy as nprng = np.random.default_rng(42)bits = rng.integers(0, 2, 10000)signal = 2 * bits - 1noise = rng.normal(    loc=0,    scale=0.5,    size=len(signal))received = signal + noiserecovered = (received > 0).astype(int)errors = np.sum(bits != recovered)ber = errors / len(bits)print("Errors:", errors)print("BER:", ber)
```

Tasks:

1. Increase noise standard deviation.
2. Reduce noise standard deviation.
3. Calculate BER for each case.
4. Explain the relationship between SNR and BER.
5. Discuss why practical modulation systems need error-correcting codes.

## **Lab 6 — Calculate optical link loss**

```
def optical_link_loss(    attenuation_db_per_km,    distance_km,    connector_loss_db,    splice_loss_db):    return (        attenuation_db_per_km * distance_km        + connector_loss_db        + splice_loss_db    )loss = optical_link_loss(    attenuation_db_per_km=0.25,    distance_km=20,    connector_loss_db=1.0,    splice_loss_db=0.5)print(f"Total optical loss: {loss:.2f} dB")
```

Tasks:

1. Increase the distance.
2. Increase connector losses.
3. Calculate received power from a known launch power.
4. Introduce an engineering margin.
5. Compare the result with a hypothetical receiver sensitivity.

# **17. Integrated Engineering Case Study: Designing a Network Link**

Consider a small enterprise environment that requires connectivity between its access switch and a central distribution switch.

Requirements:

- 1 Gbps minimum Ethernet link.
- 100 m maximum channel reach.
- Full-duplex operation.
- Reliable transmission.
- Future expansion.
- Low installation complexity.

## **17.1 Architecture**

```
+---------------------+
| Enterprise Devices  |
| PCs / POS / Printers|
+----------+----------+
           |
           | Copper Ethernet
           |
+----------v----------+
| Access Switch       |
| 1 Gbps Ethernet     |
+----------+----------+
           |
           | 1 Gbps Uplink
           |
+----------v----------+
| Distribution Switch|
+----------+----------+
           |
           v
+---------------------+
| Router / Firewall   |
+----------+----------+
           |
           v
      WAN / Internet
```

## **17.2 Engineering decisions**

The engineer should evaluate:

1. Whether the cable category supports the target Ethernet PHY.
2. Whether the installed channel meets reach requirements.
3. Whether the interfaces support the same speed.
4. Whether auto-negotiation is correctly configured.
5. Whether the cable installation meets the required performance specifications.
6. Whether the link is operating in full-duplex mode.
7. Whether interface counters show physical errors.
8. Whether the link has adequate capacity for projected traffic.

## **17.3 Validation**

Example Linux commands:

```
ip link show
```

```
ethtool eth0
```

```
ethtool -S eth0
```

```
iperf3 -s
```

On the remote endpoint:

```
iperf3 -c <server-ip> -t 30
```

The test should be interpreted carefully: a throughput result depends on the endpoint hardware, operating system, TCP settings, test direction, and network conditions—not just the physical cable.

## **17.4 Acceptance criteria**

| Requirement          | Validation                         |
| -------------------- | ---------------------------------- |
| Link established     | Interface carrier state            |
| Correct speed        | PHY negotiation status             |
| Full duplex          | Interface status                   |
| Low physical errors  | Interface counters                 |
| Stable transmission  | Sustained testing                  |
| Required throughput  | Throughput measurement             |
| Correct installation | Cable certification where required |

# **18. Engineering Design Principles**

When designing a physical communication system, consider these principles.

**1. Signal integrity first**

The receiver must be able to distinguish valid symbols despite channel impairments.

**2. Synchronization is fundamental**

A receiver must correctly identify symbol timing.

**3. Bandwidth is a physical resource**

Encoding and modulation choices affect the frequency spectrum required.

**4. Noise limits communication performance**

Higher data rates often require improved SNR, more efficient modulation, or better coding.

**5. Transmission media have different constraints**

Copper, fiber, and wireless links cannot be treated as interchangeable.

**6. Coding introduces trade-offs**

Redundancy improves certain transmission properties but consumes bandwidth.

**7. Physical and logical performance are connected**

A physical-layer issue may appear as packet loss, latency, retransmissions, or application failure.

**8. Measure rather than assume**

Use counters, cable certification, optical measurements, spectrum analysis, and controlled throughput tests.

# **19. Chapter Competency Checklist**

A learner completing this chapter should be able to:

## **Signal encoding**

- Explain the purpose of line coding.
- Distinguish NRZ-L from NRZI.
- Explain Manchester and Differential Manchester encoding.
- Compare 4B/5B, 8B/10B, and 64B/66B.
- Explain the role of scrambling.
- Distinguish scrambling from encryption.

## **Transmission engineering**

- Explain baseband and passband transmission.
- Explain pulse shaping.
- Describe inter-symbol interference.
- Explain clock recovery and PLL operation.
- Define jitter and unit interval.
- Explain bit rate and symbol rate.

## **Physical media**

- Explain characteristic impedance.
- Calculate reflection coefficient.
- Explain return loss and insertion loss.
- Describe copper crosstalk.
- Compare single-mode and multimode fiber.
- Explain optical attenuation and dispersion.
- Describe optical transceiver form factors.
- Explain antenna gain and polarization.

## **Communication performance**

- Explain multipath propagation and fading.
- Compare FDM, TDM, WDM, CDMA, OFDM, and OFDMA.
- Calculate coding efficiency.
- Distinguish raw bit rate from goodput.
- Identify physical-layer errors using interface counters.
- Design and validate a basic Ethernet physical link.

# **20. Chapter Summary**

This chapter examined how digital information becomes a physically transmissible signal.

The central concepts are:

- Line coding determines how bits are represented by signal levels or transitions.
- Block coding adds structured redundancy to improve transmission properties.
- Scrambling helps produce suitable transmission patterns but is not encryption.
- Baseband and passband describe different approaches to signal transmission.
- Pulse shaping controls bandwidth and inter-symbol interference.
- Clock recovery allows receivers to identify symbol timing.
- Copper transmission depends on impedance, insertion loss, return loss, and crosstalk.
- Optical communication depends on transmitters, fiber characteristics, photodetectors, attenuation, and dispersion.
- Wireless communication depends on antennas, propagation, fading, and interference.
- Multiplexing allows multiple communication streams to share physical resources.
- Coding and protocol overhead reduce useful throughput relative to raw link speed.
- Physical-layer testing is essential to diagnosing communication failures.

These ideas prepare us to study the formal architecture of networking protocols and the relationship between physical transmission and higher networking layers.

# **Volume IV — Networking Engineering Progress**

**Chapter 03 — Completed**

12.50% complete

# **3 / 24**

**Completed chapters**

1. Foundations and Intellectual Principles of Networking Engineering
2. Mathematical and Physical Foundations of Communication
3. Signals, Encoding, Bandwidth, and Transmission Media

**Next — Chapter 04: OSI and TCP/IP Reference Models and Protocol Architecture**

Upcoming focus:

1. Origins and purpose of layered network architecture.
2. The seven-layer OSI reference model.
3. The TCP/IP architecture and its layers.
4. Mapping OSI layers to TCP/IP.
5. Encapsulation and decapsulation.
6. Protocol Data Units (PDUs).
7. Service interfaces and layer boundaries.
8. Connection-oriented and connectionless communication.
9. Addressing across networking layers.
10. Protocol stacks and interoperability.
11. Network architecture design principles.
12. Practical packet analysis using Wireshark and tcpdump.