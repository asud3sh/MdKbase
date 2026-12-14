# **Volume IV — Networking Engineering**

## **Chapter 02 — Mathematical and Physical Foundations of Communication**



Chapter 02

Volume IV

Mathematics · Physics · Signal Engineering



# **1. Introduction to Communication Theory**

Computer networks exist to transfer information between independent systems. At the most fundamental level, this requires converting information into physical signals, transmitting those signals through a medium, and reconstructing the original information at the receiving end.

Whether data travels through copper cable, optical fiber, radio waves, or satellite links, the underlying engineering problem is similar:

1. Represent information.
2. Encode information into signals.
3. Transmit signals through a communication channel.
4. Deal with noise, interference, and distortion.
5. Recover the transmitted information.
6. Determine whether the received information is correct.

This chapter establishes the mathematical and physical foundations behind these processes.

It connects several disciplines:

- Applied mathematics.
- Electromagnetism.
- Signal processing.
- Information theory.
- Digital communications.
- Telecommunications engineering.
- Computer networking.

The objective is to understand not only how networking technologies operate, but why their physical and mathematical limitations exist.

## **1.1 The fundamental communication model**

A generalized communication system can be represented as:

```
+-------------+
| Information |
| Source      |
+------+------+
       |
       v
+-------------+
| Transmitter |
| Encoding    |
| Modulation  |
+------+------+
       |
       v
+-------------+
| Physical    |
| Channel     |
+------+------+
       |
       v
+-------------+
| Receiver    |
| Detection   |
| Demodulation|
+------+------+
       |
       v
+-------------+
| Information |
| Destination |
+-------------+
```

A communication system may also contain:

- Source coding.
- Channel coding.
- Synchronization.
- Multiplexing.
- Error detection.
- Error correction.
- Encryption.
- Feedback mechanisms.

For example, an Ethernet interface converts digital data into electrical signals that travel through a cable. A Wi-Fi interface uses radio-frequency electromagnetic waves. An optical interface uses light transmitted through fiber.

The physical implementation differs, but both systems are solving the same fundamental communication problem.

# **2. Mathematical Foundations**

Communication engineering uses mathematical models to describe signals, channels, transmission systems, and information.

The most important mathematical foundations include:

1. Algebra and logarithms.
2. Trigonometry.
3. Complex numbers.
4. Calculus.
5. Differential equations.
6. Linear algebra.
7. Probability and statistics.
8. Fourier analysis.
9. Information theory.

## **2.1 Units and dimensional analysis**

Communication engineering uses several units that must not be confused.

| Quantity    | Symbol        | SI unit            |
| ----------- | ------------- | ------------------ |
| Time        | \\(t\\)       | Second (s)         |
| Frequency   | \\(f\\)       | Hertz (Hz)         |
| Wavelength  | \\(\lambda\\) | Meter (m)          |
| Distance    | \\(d\\)       | Meter (m)          |
| Power       | \\(P\\)       | Watt (W)           |
| Voltage     | \\(V\\)       | Volt (V)           |
| Current     | \\(I\\)       | Ampere (A)         |
| Resistance  | \\(R\\)       | Ohm (\\(\Omega\\)) |
| Capacitance | \\(C\\)       | Farad (F)          |
| Inductance  | \\(L\\)       | Henry (H)          |
| Energy      | \\(E\\)       | Joule (J)          |
| Bit rate    | \\(R_b\\)     | bit/s              |
| Symbol rate | \\(R_s\\)     | baud               |

Dimensional analysis helps detect incorrect equations.

For example:

\\[ v = f\lambda \\]

The dimensions are:

\\[ \frac{1}{s}\times m = \frac{m}{s} \\]

Therefore, the result has the dimension of velocity.

## **2.2 Scientific notation**

Communication systems operate across extremely large and small numerical ranges.

Scientific notation is essential.

Examples:

\\[ 1,000,000 = 10^6 \\]

\\[ 0.000001 = 10^{-6} \\]

Common metric prefixes:

| Prefix | Symbol    | Factor         |
| ------ | --------- | -------------- |
| Tera   | T         | \\(10^{12}\\)  |
| Giga   | G         | \\(10^9\\)     |
| Mega   | M         | \\(10^6\\)     |
| Kilo   | k         | \\(10^3\\)     |
| Milli  | m         | \\(10^{-3}\\)  |
| Micro  | \\(\mu\\) | \\(10^{-6}\\)  |
| Nano   | n         | \\(10^{-9}\\)  |
| Pico   | p         | \\(10^{-12}\\) |

Examples:

- 2.4 GHz = \\(2.4 \times 10^9\\) Hz.
- 100 MHz = \\(100 \times 10^6\\) Hz.
- 5 μs = \\(5 \times 10^{-6}\\) seconds.
- 10 ns = \\(10 \times 10^{-9}\\) seconds.

## **2.3 Logarithms**

Logarithms are important because communication systems deal with ratios of power, voltage, and signal strength across wide ranges.

The logarithm to base 10 is:

\\[ \log\_{10}(1000)=3 \\]

The decibel scale uses base-10 logarithms.

For a power ratio:

\\[ G\_{dB}=10\log\_{10}\left(\frac{P_2}{P_1}\right) \\]

For a voltage ratio across equal impedances:

\\[ G\_{dB}=20\log\_{10}\left(\frac{V_2}{V_1}\right) \\]

The factor differs because power is proportional to voltage squared when impedance is unchanged.

## **2.4 Trigonometry**

Periodic signals are commonly represented using sine and cosine functions.

A sinusoidal signal can be expressed as:

\\[ x(t)=A\sin(2\pi ft+\phi) \\]

Where:

- \\(A\\): amplitude.
- \\(f\\): frequency.
- \\(t\\): time.
- \\(\phi\\): phase.
- \\(2\pi ft+\phi\\): instantaneous phase.

Trigonometry helps describe:

- Oscillations.
- Radio-frequency signals.
- Phase differences.
- Wave propagation.
- Modulation.
- Interference.

## **2.5 Complex numbers**

Complex numbers provide a convenient mathematical representation of signals with magnitude and phase.

A complex number is:

\\[ z=a+jb \\]

Where:

- \\(a\\) is the real component.
- \\(b\\) is the imaginary component.
- \\(j=\sqrt{-1}\\) in electrical engineering notation.

The magnitude is:

\\[ |z|=\sqrt{a^2+b^2} \\]

The phase angle is:

\\[ \theta=\tan^{-1}\left(\frac{b}{a}\right) \\]

A complex number can also be represented in polar form:

\\[ z=re^{j\theta} \\]

Complex representations are extensively used in:

- Fourier analysis.
- Digital modulation.
- Impedance calculations.
- RF engineering.
- Antenna systems.
- Signal processing.

## **2.6 Calculus and differential equations**

Communication systems involve signals that change over time.

Calculus describes those changes.

The derivative of a signal represents its instantaneous rate of change:

\\[ \frac{dx(t)}{dt} \\]

The integral represents accumulation over time:

\\[ \int\_{t_1}^{t_2}x(t)\\,dt \\]

These concepts are useful in:

- Circuit analysis.
- Filtering.
- Signal reconstruction.
- System response.
- Wave propagation.
- Modulation and demodulation.

For example, the relationship between voltage and current in an ideal capacitor is:

\\[ i(t)=C\frac{dv(t)}{dt} \\]

For an ideal inductor:

\\[ v(t)=L\frac{di(t)}{dt} \\]

These component relationships form part of the physical foundation of communication circuits.

# **3. Understanding Signals**

A signal is a physical or mathematical representation of information.

Examples:

- Voltage variation in a copper cable.
- Light intensity variation in optical fiber.
- Radio-frequency electromagnetic waves.
- Audio pressure variations.
- Digital electrical pulses.

Signals can be classified according to how they vary over time and amplitude.

## **3.1 Continuous-time signals**

A continuous-time signal is defined at every instant of time.

Example:

\\[ x(t)=5\sin(2\pi 1000t) \\]

This represents a sinusoidal signal with an amplitude of 5 units and frequency of 1 kHz.

## **3.2 Discrete-time signals**

A discrete-time signal is defined only at discrete time instants.

It is represented as:

\\[ x[n] \\]

Example:

```
n:       0   1   2   3   4   5
x[n]:    2   4   3   5   1   0
```

Digital signal processing frequently operates on discrete-time signals.

## **3.3 Analog signals**

An analog signal can vary continuously in amplitude.

Examples:

- Microphone output voltage.
- Analog radio waveform.
- Temperature sensor voltage.

## **3.4 Digital signals**

Digital signals represent information using discrete symbols or levels.

A simple binary electrical signal may use two voltage ranges:

```
HIGH  ────────       ────────
             |       |
LOW          └───────┘

Bits:    1       0       1
```

Actual digital transmission systems use more sophisticated signaling schemes, including multiple voltage levels and transitions.

## **3.5 Signal classification**

| Classification  | Description                                                            |
| --------------- | ---------------------------------------------------------------------- |
| Continuous-time | Defined for every time instant                                         |
| Discrete-time   | Defined at discrete time instants                                      |
| Analog          | Continuous-valued amplitude                                            |
| Digital         | Discrete-valued representation                                         |
| Periodic        | Repeats after a fixed period                                           |
| Aperiodic       | Does not repeat periodically                                           |
| Deterministic   | Described by a known mathematical rule                                 |
| Random          | Requires a probabilistic description                                   |
| Stationary      | Statistical properties remain invariant under the relevant time shifts |
| Non-stationary  | Statistical properties change over time                                |

Continuous-time versus discrete-time describes the time domain. Analog versus digital describes amplitude representation. These are related but not interchangeable classifications.

# **4. Fundamental Signal Properties**

The most important basic signal properties are amplitude, frequency, period, wavelength, phase, and power.

## **4.1 Amplitude**

Amplitude represents the magnitude of a signal.

For a sinusoidal waveform:

\\[ x(t)=A\sin(2\pi ft) \\]

The maximum absolute value is \\(A\\).

[Virtual Labs](https://images.openai.com/static-rsc-4/wkDYBRzN1KDntccVAjpG_hREubdBYbXn7gjZbkcteQRwce95VKb0A-fz_IoP5vFESiE_i9Ld3zJKYOczpZ_Rz3lg6x2CXBC-jNpPURxc9i2ljxV9eajFNEvdEZtabOzsB5O-oxAOoNPxvUUtQ0ydoUInQAyxiFN1ZFEDgD2Yr1c?purpose=inline)

[aec-iitkgp.vlabs.ac.in](https://aec-iitkgp.vlabs.ac.in/exp/oscilloscope/theory.html?utm_source=chatgpt.com)

Important amplitude measurements:

- Peak amplitude.
- Peak-to-peak amplitude.
- Root mean square amplitude.

For a sinusoid:

\\[ V\_{pp}=2V_p \\]

Where:

- \\(V\_{pp}\\): peak-to-peak voltage.
- \\(V_p\\): peak voltage.

## **4.2 Frequency**

Frequency describes how many complete cycles occur per second.

\\[ f=\frac{1}{T} \\]

Where:

- \\(f\\): frequency in hertz.
- \\(T\\): period in seconds.

Example:

A signal completes 1,000 cycles per second.

\\[ f=1000\text{ Hz}=1\text{ kHz} \\]

## **4.3 Period**

Period is the time required to complete one cycle.

\\[ T=\frac{1}{f} \\]

Examples:

| Frequency | Period |
| --------- | ------ |
| 1 Hz      | 1 s    |
| 10 Hz     | 100 ms |
| 1 kHz     | 1 ms   |
| 1 MHz     | 1 μs   |
| 1 GHz     | 1 ns   |

A higher-frequency signal has a shorter period.

## **4.4 Angular frequency**

Angular frequency describes how quickly the phase of a sinusoidal signal changes.

\\[ \omega=2\pi f \\]

Its unit is radians per second.

For a 1 MHz signal:

\\[ \omega=2\pi\times10^6 \\]

\\[ \omega\approx6.2832\times10^6\text{ rad/s} \\]

The sinusoidal equation can therefore be written:

\\[ x(t)=A\sin(\omega t+\phi) \\]

## **4.5 Phase**

Phase describes the relative position of a periodic signal within its cycle.

It is commonly measured in:

- Degrees.
- Radians.

A full cycle corresponds to:

\\[ 360^\circ=2\pi\text{ radians} \\]

Two signals may have identical frequency and amplitude but different phases.

[Phase-shifted Sine Wave | EWskills](https://images.openai.com/static-rsc-4/6BDgCNy8d6ASAsTNs19U71VboEdAChH8lz2t0VB1OxViR5fxG0BjNXiJUKHqb8fjpV_Ef8Jmn9wvqGeQthQejqvUdMSJnOPRd39_XZsZIY9xKWeiM-XDh9rdvv35Lu7-mKBZLDkL4DutS4XaS6NftOslE9rOjRu92Brdw3pPadQ?purpose=inline)

[ewskills.com](https://www.ewskills.com/task/phase-shifted-sine-wave/209/solution?utm_source=chatgpt.com)

Phase differences matter in:

- Signal combination.
- Interference.
- Quadrature modulation.
- Antenna arrays.
- RF communication.
- Synchronization.

## **4.6 Wavelength**

Wavelength is the physical distance occupied by one complete wave cycle.

\\[ \lambda=\frac{v}{f} \\]

Where:

- \\(\lambda\\): wavelength.
- \\(v\\): wave propagation speed.
- \\(f\\): frequency.

In vacuum, electromagnetic waves travel at approximately:

\\[ c=299,792,458\text{ m/s} \\]

For practical calculations, this is often approximated as:

\\[ c\approx3\times10^8\text{ m/s} \\]

Example: wavelength of a 2.4 GHz electromagnetic wave in free space.

\\[ \lambda=\frac{3\times10^8}{2.4\times10^9} \\]

\\[ \lambda=0.125\text{ m} \\]

\\[ \boxed{\lambda=12.5\text{ cm}} \\]

The wavelength inside a material can differ because propagation velocity depends on the material's electromagnetic properties.

# **5. Electromagnetic Waves and Propagation**

Wireless communication and optical communication rely on electromagnetic waves.

An electromagnetic wave consists of coupled electric and magnetic fields that propagate through space or a medium.

## **5.1 Electric and magnetic fields**

An electromagnetic wave has:

- Electric field component.
- Magnetic field component.
- Direction of propagation.

For a plane electromagnetic wave in free space, the electric and magnetic fields are perpendicular to each other and to the direction of propagation.

```
                Electric Field
                      ^
                      |
                      |
                      |
                      +----------> Direction of propagation
                     /
                    /
           Magnetic Field
```

The electromagnetic field carries energy through space.

## **5.2 Electromagnetic spectrum**

The electromagnetic spectrum contains waves across a wide range of frequencies.

[Spectrum Management Free Notes | ApnaTestPrep](https://images.openai.com/static-rsc-4/DtIwLyBh_n4sEoAmSPvGmfaqEehegiH8YBnNqHHGELREk0Vmeljvwy1bS1ZJuBm7bDNjvLtmAnbyTCW70r4fxA3DiLxJupk1muMVulfhs_EMjePtABuXsf9qeykp3Al2vOtV7TYr_RQZpl6NsUcQKs2BV1Z2gy05RFpFvS_ysKk?purpose=inline)

[apnatestprep.com](https://www.apnatestprep.com/notes/telecom/basic-telecommunications-concepts/spectrum-management?utm_source=chatgpt.com)

Important regions:

| Region        | Approximate characteristics       | Networking relevance             |
| ------------- | --------------------------------- | -------------------------------- |
| Radio         | Lower electromagnetic frequencies | Radio communications             |
| Microwave     | Higher radio frequencies          | Wi-Fi, cellular, satellite links |
| Infrared      | Above visible red light           | Short-range optical links        |
| Visible light | Human-visible spectrum            | Optical communication research   |
| Ultraviolet   | Higher frequency                  | Specialized optical applications |

Wi-Fi and cellular systems use radio-frequency electromagnetic waves. Optical fiber systems use light, typically in infrared wavelength regions.

## **5.3 Frequency and propagation**

In an ideal vacuum, electromagnetic waves travel at the speed of light.

In a medium:

\\[ v=\frac{c}{n} \\]

Where:

- \\(v\\): propagation speed in the medium.
- \\(c\\): speed of light in vacuum.
- \\(n\\): refractive index.

For a medium with refractive index 1.5:

\\[ v=\frac{3\times10^8}{1.5} \\]

\\[ v=2\times10^8\text{ m/s} \\]

This simplified model is useful for estimating propagation through optical fiber.

## **5.4 Reflection**

Reflection occurs when electromagnetic energy encounters a boundary and some of the energy is redirected.

Examples:

- Radio waves reflecting from buildings.
- Signals reflecting from metal structures.
- Optical reflection at material boundaries.

In wireless communication, reflections contribute to multipath propagation.

## **5.5 Refraction**

Refraction occurs when a wave changes direction due to a change in propagation speed as it enters another medium.

It is important in:

- Optical systems.
- Fiber optics.
- Atmospheric propagation.
- Antenna and RF engineering.

## **5.6 Diffraction**

Diffraction describes the bending and spreading of waves around obstacles or through openings.

It can help radio waves reach areas that do not have direct line-of-sight connectivity.

However, diffraction behavior depends on wavelength and obstacle geometry.

## **5.7 Scattering**

Scattering occurs when a wave encounters irregularities or objects that redirect energy in multiple directions.

Examples:

- Buildings.
- Trees.
- Terrain.
- Surface irregularities.
- Atmospheric particles.

Scattering can affect wireless signal strength and multipath characteristics.

# **6. Communication Media**

A communication medium is the physical channel through which signals propagate.

There are two broad categories:

1. Guided media.
2. Unguided media.

## **6.1 Guided media**

Guided media constrain the signal to a physical path.

Examples:

- Twisted-pair copper cable.
- Coaxial cable.
- Optical fiber.

### **Twisted-pair cable**

[Cavi LAN, come sceglierli? Categorie e prestazioni](https://images.openai.com/static-rsc-4/846BxV-M-X6fTP-Km4sRYUiuQSSuwazAIQWMRMCyO0WrTuT3MNLyMSAfyXnR8wvvPajpcP0MbC2j0O-FaMstr-MjcUasfszk5wt9mRBedIUNzyn6VhOdMYMZptilA2mj2zL86axDQWQg9re8lPRKjsZcthH7J4DgtDCv7M_NFqo?purpose=inline)

[impiantinews.it](https://www.impiantinews.it/sicurezza/tecnica/cavi-lan-come-sceglierli-categorie-e-prestazioni/?utm_source=chatgpt.com)

Twisted-pair cable contains insulated copper conductors arranged in twisted pairs.

Twisting helps reduce electromagnetic interference and crosstalk.

Common categories include:

- Cat5e.
- Cat6.
- Cat6A.
- Cat7 and Cat8 specifications in their respective standards and implementations.

Applications:

- Ethernet LANs.
- Structured cabling.
- Telephony.
- Industrial communication.

Important considerations:

- Cable category.
- Link length.
- Electromagnetic interference.
- Connector quality.
- Installation quality.
- Supported Ethernet standard.

### **Coaxial cable**

[Coaxial Cable Guide | Amphenol RF](https://images.openai.com/static-rsc-4/kXJAkT7qoulM5yM64cx4UAqi2RNiyb2AE4xEALRG86h1APluYej-rqegt5HQScjODv9Y6Ksl7OnDJVhn2hNFPqMviNjs9AWutxY_E38lwKexbGLyFNSzfuLJFSoQ-5bKIMa1ss5-Whyk4QAgOyuEN5cROxYwQ9hge3Ebw8XaKhk?purpose=inline)

[amphenolrf.com](https://www.amphenolrf.com/en-us/engineering-center/engineering-resources/coaxial-cable-guide/?utm_source=chatgpt.com)

A coaxial cable typically contains:

1. Central conductor.
2. Dielectric insulator.
3. Conductive shield.
4. Outer jacket.

Applications include:

- Cable television.
- Broadband access.
- RF distribution.
- Antenna systems.

### **Optical fiber**

[Fiber Optic Cable in Computer Network: 10 Powerful Benefits 2025](https://images.openai.com/static-rsc-4/6uueTLpe1iV7A7AUJYVuqD0WMVpxahS44s0TWAtjy4s50SHdh4cnjMROYBrvH5xT3A5YUx5z1dopBjyDe6i6K4wH8nUuo2Xxtuu2mybGpXVYbLXDrOVuR8rB6j4n-y-D7HxeHn5_8e5quPM24uB8g9N7RCWNApKS51Z3xUOXFVw?purpose=inline)

[accutechcom.com](https://accutechcom.com/fiber-optic-cable-in-computer-network/?utm_source=chatgpt.com)

Optical fiber transmits information using light.

Its basic structure includes:

- Core.
- Cladding.
- Protective coating.
- Buffer and outer jacket, depending on cable construction.

The refractive index of the core and cladding supports optical confinement, commonly through total internal reflection in conventional fiber designs.

Two broad fiber categories:

**Single-mode fiber**

- Very small core.
- Supports one principal propagation mode.
- Suitable for long-distance and high-capacity transmission.
- Common in telecom and data-center interconnects.

**Multimode fiber**

- Larger core.
- Supports multiple propagation modes.
- Common in shorter-distance environments.
- Used in some enterprise and data-center links.

## **6.2 Unguided media**

Unguided media transmit signals through free space or another propagation environment.

Examples:

- Wi-Fi.
- Bluetooth.
- Cellular networks.
- Satellite communication.
- Microwave radio links.

These technologies are affected by:

- Distance.
- Obstacles.
- Interference.
- Antenna characteristics.
- Frequency.
- Environmental conditions.
- Regulatory power limits.

## **6.3 Transmission media comparison**

| Medium            | Signal type     | Major advantages                  | Limitations                                     |
| ----------------- | --------------- | --------------------------------- | ----------------------------------------------- |
| Twisted pair      | Electrical      | Low cost, convenient installation | Distance and interference limitations           |
| Coaxial           | Electrical      | Good shielding, RF capability     | Bulkier than twisted pair                       |
| Single-mode fiber | Optical         | Long distance, high capacity      | Specialized equipment and handling              |
| Multimode fiber   | Optical         | Useful for short high-speed links | Modal dispersion limits                         |
| Radio             | Electromagnetic | Mobility, flexible deployment     | Interference and shared spectrum                |
| Satellite         | Radio-frequency | Wide geographic reach             | Propagation delay and environmental constraints |

# **7. Analog and Digital Communication**

Communication systems can transmit information using analog or digital representations.

## **7.1 Analog communication**

Analog communication represents information through continuous signal variations.

Example:

A microphone converts acoustic pressure variations into an electrical signal.

That signal may be transmitted using an analog modulation technique.

Common analog modulation methods include:

- Amplitude Modulation (AM).
- Frequency Modulation (FM).
- Phase Modulation (PM).

## **7.2 Digital communication**

Digital communication represents information using discrete symbols.

A typical digital communication chain:

```
Source Data
    |
    v
Source Encoding
    |
    v
Channel Encoding
    |
    v
Modulation
    |
    v
Physical Transmission
    |
    v
Demodulation
    |
    v
Channel Decoding
    |
    v
Recovered Data
```

Advantages include:

- Regeneration of signals.
- Error detection and correction.
- Efficient compression.
- Encryption integration.
- Flexible multiplexing.
- Compatibility with digital computing.

Digital transmission is not automatically error-free. Noise and interference can still cause bit errors.

## **7.3 Analog versus digital comparison**

| Property          | Analog                              | Digital                                    |
| ----------------- | ----------------------------------- | ------------------------------------------ |
| Representation    | Continuous-valued                   | Discrete symbols                           |
| Noise sensitivity | Often accumulates as degradation    | Can be regenerated, but errors still occur |
| Error correction  | More limited in traditional systems | Extensive coding techniques available      |
| Encryption        | Possible                            | Widely integrated                          |
| Processing        | Analog circuits                     | Digital signal processing                  |
| Storage           | Physical waveform representation    | Binary representation                      |

# **8. Sampling, Quantization, and Digital Representation**

To represent an analog signal digitally, a system commonly uses three major operations:

1. Sampling.
2. Quantization.
3. Encoding.

## **8.1 Sampling**

Sampling measures an analog signal at discrete time intervals.

Suppose:

\\[ x(t)=A\sin(2\pi ft) \\]

A sampled signal is:

\\[ x[n]=x(nT_s) \\]

Where:

- \\(T_s\\): sampling interval.
- \\(f_s\\): sampling frequency.

\\[ f_s=\frac{1}{T_s} \\]

## **8.2 Nyquist-Shannon sampling theorem**

For a band-limited signal with maximum frequency \\(f\_{max}\\), ideal reconstruction requires a sampling frequency greater than twice the highest signal frequency:

\\[ f_s>2f\_{max} \\]

The quantity:

\\[ 2f\_{max} \\]

is the Nyquist rate.

Example:

An audio signal with a maximum frequency of 20 kHz requires a sampling frequency above 40 kHz under ideal band-limited assumptions.

A sampling frequency of 44.1 kHz is commonly used in digital audio.

[The Nyquist–Shannon Theorem in the Frequency Domain - Technical Articles](https://images.openai.com/static-rsc-4/-fIHTqvV7b5MpkAhfCiJcMoD33zoYj6lOVR1_G7SEE-MZAgfxhvouy3VcM8XJw5_ymYO-f4mfmSXMO0YawyJdMfd-_KrlGv6wWsa1LNrI_SbTuePBTLx7FvjBpuIc-n6cg9wkSMcZCqoYLxUAlyvSkAdceDBt4aBcFdTzMkpYm0?purpose=inline)

[allaboutcircuits.com](https://www.allaboutcircuits.com/technical-articles/understanding-sampled-systems-the-nyquistshannon-theorem-in-the-frequency-domain/?utm_source=chatgpt.com)

## **8.3 Aliasing**

Aliasing occurs when a signal is sampled insufficiently and higher-frequency components appear as lower-frequency components in the sampled representation.

Example:

A 900 Hz signal sampled at 1,000 samples per second cannot be uniquely reconstructed as a 900 Hz signal under the ordinary Nyquist assumptions.

Its sampled representation can appear indistinguishable from a lower-frequency signal.

Aliasing is controlled through:

- Adequate sampling frequency.
- Anti-aliasing filters.
- Proper analog front-end design.

## **8.4 Quantization**

Quantization maps continuous amplitude values into a finite set of levels.

For an ideal uniform quantizer with \\(N\\) bits:

\\[ L=2^N \\]

Where \\(L\\) is the number of available quantization levels.

Examples:

| Quantization bits | Number of levels |
| ----------------- | ---------------- |
| 1                 | 2                |
| 4                 | 16               |
| 8                 | 256              |
| 12                | 4,096            |
| 16                | 65,536           |
| 24                | 16,777,216       |

More levels generally allow finer amplitude representation.

## **8.5 Quantization error**

Quantization introduces an error between the original signal value and its quantized representation.

For an ideal uniform quantizer, assuming no overload and the usual uniform-error model:

\\[ -\frac{\Delta}{2}\leq e_q\leq\frac{\Delta}{2} \\]

Where:

- \\(\Delta\\): quantization step size.
- \\(e_q\\): quantization error.

For a full-scale sinusoidal input, an ideal uniform quantizer's approximate signal-to-quantization-noise ratio is:

\\[ SQNR \approx 6.02N+1.76\text{ dB} \\]

This approximation assumes ideal quantization and does not account for real converter imperfections.

For 16-bit quantization:

\\[ SQNR\approx6.02(16)+1.76 \\]

\\[ SQNR\approx98.08\text{ dB} \\]

## **8.6 Binary encoding**

After quantization, values can be represented using binary codes.

Example with 3 bits:

| Decimal | Binary |
| ------- | ------ |
| 0       | 000    |
| 1       | 001    |
| 2       | 010    |
| 3       | 011    |
| 4       | 100    |
| 5       | 101    |
| 6       | 110    |
| 7       | 111    |

This is the foundation of representing sampled measurements as digital data.

# **9. Signal-to-Noise Ratio**

Noise is an unwanted component that affects the transmitted signal.

Examples:

- Thermal noise.
- Atmospheric noise.
- Electromagnetic interference.
- Crosstalk.
- Impulse noise.
- Quantization noise.

The signal-to-noise ratio (SNR) measures signal power relative to noise power.

\\[ SNR=\frac{P\_{signal}}{P\_{noise}} \\]

SNR is dimensionless.

In decibels:

\\[ SNR\_{dB}=10\log\_{10} \left( \frac{P\_{signal}}{P\_{noise}} \right) \\]

## **9.1 Example calculation**

Suppose:

\\[ P\_{signal}=100\text{ mW} \\]

\\[ P\_{noise}=1\text{ mW} \\]

Then:

\\[ SNR=\frac{100}{1}=100 \\]

\\[ SNR\_{dB}=10\log\_{10}(100) \\]

\\[ \boxed{SNR=20\text{ dB}} \\]

## **9.2 Interpreting SNR**

| SNR   | Power ratio | Interpretation                     |
| ----- | ----------- | ---------------------------------- |
| 0 dB  | 1:1         | Equal signal and noise power       |
| 10 dB | 10:1        | Signal power is 10 times noise     |
| 20 dB | 100:1       | Signal power is 100 times noise    |
| 30 dB | 1,000:1     | Signal power is 1,000 times noise  |
| 40 dB | 10,000:1    | Signal power is 10,000 times noise |

Higher SNR generally supports more reliable signal detection and potentially higher data rates.

However, the relationship also depends on modulation, coding, receiver design, channel characteristics, and implementation quality.

## **9.3 Thermal noise**

Thermal noise is caused by random thermal motion of charge carriers.

A common idealized model for available thermal noise power is:

\\[ P_n=kTB \\]

Where:

- \\(k\\): Boltzmann constant.
- \\(T\\): absolute temperature in kelvin.
- \\(B\\): bandwidth in hertz.

\\[ k=1.380649\times10^{-23}\text{ J/K} \\]

Example:

For a 1 MHz bandwidth at 290 K:

\\[ P_n=kTB \\]

\\[ P_n= 1.380649\times10^{-23} \times290 \times10^6 \\]

\\[ P_n\approx4.004\times10^{-15}\text{ W} \\]

This is the ideal available thermal noise power before accounting for receiver noise figure and other noise sources.

# **10. Decibels and Signal Power Calculations**

Decibels are fundamental in telecommunications and RF engineering.

They express logarithmic ratios rather than absolute quantities.

## **10.1 Power gain in decibels**

\\[ G\_{dB}=10\log\_{10}\left(\frac{P\_{out}}{P\_{in}}\right) \\]

Example:

Input power = 10 mW.

Output power = 100 mW.

\\[ G\_{dB}=10\log\_{10}(10) \\]

\\[ G\_{dB}=10\text{ dB} \\]

## **10.2 Power loss**

Suppose output power is 1 mW and input power is 10 mW.

\\[ G\_{dB}=10\log\_{10}(0.1) \\]

\\[ G\_{dB}=-10\text{ dB} \\]

The negative value represents a 10 dB reduction in power.

## **10.3 dBm**

dBm expresses absolute power relative to 1 milliwatt.

\\[ P\_{dBm}=10\log\_{10} \left( \frac{P\_{mW}}{1\text{ mW}} \right) \\]

Examples:

| Power  | dBm     |
| ------ | ------- |
| 1 mW   | 0 dBm   |
| 10 mW  | 10 dBm  |
| 100 mW | 20 dBm  |
| 1 W    | 30 dBm  |
| 0.1 mW | -10 dBm |

## **10.4 dBW**

dBW expresses power relative to one watt.

\\[ P\_{dBW}=10\log\_{10} \left( \frac{P_W}{1\text{ W}} \right) \\]

Relationship:

\\[ P\_{dBm}=P\_{dBW}+30 \\]

## **10.5 Voltage ratios**

For voltage measurements across equal impedances:

\\[ G\_{dB}=20\log\_{10} \left( \frac{V\_{out}}{V\_{in}} \right) \\]

If impedance is not equal, the voltage ratio alone does not establish the power ratio. The relevant impedances must be considered.

## **10.6 Link budget**

A link budget calculates expected received signal power by accounting for transmitter power, gains, and losses.

A simplified equation:

\\[ P_r=P_t+G_t+G_r-L \\]

Where all quantities are expressed in dB-compatible units:

- \\(P_r\\): received power in dBm.
- \\(P_t\\): transmitted power in dBm.
- \\(G_t\\): transmitter antenna gain in dBi.
- \\(G_r\\): receiver antenna gain in dBi.
- \\(L\\): total path and system losses in dB.

Example:

| Parameter             | Value  |
| --------------------- | ------ |
| Transmitter power     | 20 dBm |
| Transmit antenna gain | 5 dBi  |
| Receive antenna gain  | 3 dBi  |
| Total losses          | 100 dB |

\\[ P_r=20+5+3-100 \\]

\\[ \boxed{P_r=-72\text{ dBm}} \\]

The receiver's sensitivity and required SNR determine whether this received power is sufficient.

# **11. Frequency-Domain Analysis and Fourier Transform**

A signal can be studied in two complementary domains:

- Time domain.
- Frequency domain.

Time-domain analysis describes how a signal changes over time.

Frequency-domain analysis describes which frequency components make up the signal.

## **11.1 Time-domain representation**

Consider:

\\[ x(t)=A\sin(2\pi ft) \\]

A time-domain plot shows the waveform's amplitude as time progresses.

## **11.2 Frequency-domain representation**

A frequency-domain representation shows the distribution of signal energy across frequencies.

A pure sinusoid has one principal frequency component.

A complex waveform can contain many frequency components.

[Fourier Dönüşümü:Alanlar Arasındaki Dönüşüm | by Yusagunes | Medium](https://images.openai.com/static-rsc-4/EzPZk-4ZhYnnSF-2AxWqxbkyEXp0vTpwUTBsRXtzSL7M1KmwHU3UC2RTgei86hKyAr4Kpe2XnU_vzzVYC9aEENVhurG6468gtfySOCKA6Yin_3JgdYTpedoX9mk34v86QTpGBngyb4TC9LEKNFLsGIZ2QS6ZT8gSS8h4VKYo1q0?purpose=inline)

[medium.com](https://medium.com/%40yusagunes36/fourier-d%C3%B6n%C3%BC%C5%9F%C3%BCm%C3%BC-alanlar-aras%C4%B1ndaki-d%C3%B6n%C3%BC%C5%9F%C3%BCm-cb10448da3b9?utm_source=chatgpt.com)

## **11.3 Fourier series**

A periodic signal can be represented as a combination of sinusoidal components.

A general Fourier series is:

\\[ x(t)=\frac{a_0}{2} +\sum\_{n=1}^{\infty} \left[ a_n\cos(n\omega_0t) +b_n\sin(n\omega_0t) \right] \\]

Where:

- \\(a_0\\): average or DC component contribution.
- \\(a_n\\): cosine coefficients.
- \\(b_n\\): sine coefficients.
- \\(\omega_0\\): fundamental angular frequency.

A square wave, for example, can be represented using a sum of odd harmonics under the ideal symmetric waveform assumptions.

## **11.4 Fourier transform**

The continuous-time Fourier transform converts a time-domain signal into its frequency-domain representation.

\\[ X(f)=\int\_{-\infty}^{\infty} x(t)e^{-j2\pi ft}\\,dt \\]

The inverse transform is:

\\[ x(t)=\int\_{-\infty}^{\infty} X(f)e^{j2\pi ft}\\,df \\]

This provides a mathematical foundation for understanding:

- Frequency components.
- Signal bandwidth.
- Filtering.
- Modulation.
- Spectral analysis.
- Noise distribution.

## **11.5 Discrete Fourier transform**

Digital systems process sampled data.

The Discrete Fourier Transform (DFT) is:

\\[ X[k]= \sum\_{n=0}^{N-1} x[n]e^{-j2\pi kn/N} \\]

Where:

- \\(x[n]\\): input samples.
- \\(X[k]\\): frequency-domain coefficients.
- \\(N\\): number of samples.
- \\(k\\): frequency-bin index.

The Fast Fourier Transform (FFT) is an efficient family of algorithms for computing the DFT.

## **11.6 Why Fourier analysis matters in networking**

Fourier analysis is important for:

1. Understanding the frequency content of signals.
2. Designing filters.
3. Measuring occupied bandwidth.
4. Analyzing electromagnetic interference.
5. Designing modulation systems.
6. Understanding channel characteristics.
7. Evaluating spectral efficiency.

For example, an engineer investigating interference in a wireless system may inspect a frequency spectrum to identify unwanted signals occupying the same frequency region.

# **12. Bandwidth and Channel Capacity**

Bandwidth is one of the most important concepts in communication engineering.

However, the term has different meanings depending on the context.

## **12.1 Signal bandwidth**

Signal bandwidth is the frequency range occupied by a signal.

\\[ B=f\_{high}-f\_{low} \\]

Example:

A signal occupies frequencies from 2.40 GHz to 2.42 GHz.

\\[ B=2.42-2.40 \\]

\\[ \boxed{B=20\text{ MHz}} \\]

This describes frequency bandwidth.

## **12.2 Channel bandwidth**

Channel bandwidth is the frequency range allocated or available to a communication channel.

It determines, together with signal quality and modulation, how much information can potentially be carried.

## **12.3 Bit rate versus baud rate**

Bit rate measures the number of bits transmitted per second.

Symbol rate measures the number of signal symbols transmitted per second.

\\[ R_b=R_s\log_2(M) \\]

Where:

- \\(R_b\\): bit rate.
- \\(R_s\\): symbol rate.
- \\(M\\): number of distinct symbols.

This equation assumes each symbol carries \\(\log_2(M)\\) bits and does not include coding overhead.

Example:

For a 16-symbol modulation scheme:

\\[ \log_2(16)=4 \\]

At 1 million symbols per second:

\\[ R_b=1,000,000\times4 \\]

\\[ \boxed{R_b=4\text{ Mbps}} \\]

With forward error correction and framing overhead, the usable application data rate will be lower.

## **12.4 Spectral efficiency**

Spectral efficiency measures data rate per unit of bandwidth.

\\[ \eta=\frac{R_b}{B} \\]

Where:

- \\(\eta\\): spectral efficiency in bits/s/Hz.
- \\(R_b\\): bit rate.
- \\(B\\): channel bandwidth.

Example:

A system transmits 100 Mbps over a 20 MHz channel.

\\[ \eta=\frac{100}{20} \\]

\\[ \boxed{\eta=5\text{ bits/s/Hz}} \\]

Higher spectral efficiency allows more data to be carried within a given frequency allocation, subject to signal quality and practical implementation constraints.

# **13. Nyquist Bit-Rate Limit**

The Nyquist formula describes a theoretical maximum signaling rate for a noiseless band-limited channel under ideal assumptions.

For a channel with bandwidth \\(B\\), the maximum symbol rate is commonly expressed as:

\\[ R_s\leq2B \\]

For \\(M\\)-level signaling, the corresponding maximum bit rate is:

\\[ \boxed{R_b\leq2B\log_2(M)} \\]

Where:

- \\(B\\): bandwidth in hertz.
- \\(M\\): number of signaling levels.

## **13.1 Example**

Consider:

- Bandwidth = 3,000 Hz.
- Signaling levels = 4.

\\[ R_b\leq2(3000)\log_2(4) \\]

Since:

\\[ \log_2(4)=2 \\]

\\[ R_b\leq6000\times2 \\]

\\[ \boxed{R_b\leq12,000\text{ bits/s}} \\]

This is a theoretical limit under ideal noiseless channel assumptions, not a guaranteed practical data rate.

## **13.2 Practical interpretation**

Increasing the number of signaling levels can increase the theoretical bit rate without increasing bandwidth.

However, more signaling levels require the receiver to distinguish between more closely spaced signal states.

That becomes harder when noise and interference are present.

# **14. Shannon-Hartley Channel Capacity**

The Shannon-Hartley theorem defines the theoretical maximum information capacity of an idealized band-limited channel with additive white Gaussian noise.

\\[ \boxed{C=B\log_2(1+SNR)} \\]

Where:

- \\(C\\): channel capacity in bits per second.
- \\(B\\): channel bandwidth in hertz.
- \\(SNR\\): linear signal-to-noise power ratio.

The SNR must be a linear ratio, not a decibel value.

## **14.1 Example calculation**

Suppose:

- Bandwidth = 1 MHz.
- SNR = 100.

Then:

\\[ C=10^6\log_2(1+100) \\]

\\[ C=10^6\log_2(101) \\]

\\[ C\approx10^6\times6.6582 \\]

\\[ \boxed{C\approx6.66\text{ Mbps}} \\]

This represents the theoretical capacity under the theorem's assumptions.

## **14.2 Converting SNR from dB**

Suppose SNR is 20 dB.

\\[ SNR\_{linear}=10^{SNR\_{dB}/10} \\]

\\[ SNR\_{linear}=10^{20/10} \\]

\\[ SNR\_{linear}=100 \\]

Now Shannon capacity can be calculated.

## **14.3 Nyquist versus Shannon**

| Property                  | Nyquist                              | Shannon-Hartley                          |
| ------------------------- | ------------------------------------ | ---------------------------------------- |
| Channel assumption        | Ideal noiseless band-limited channel | Band-limited channel with Gaussian noise |
| Main variables            | Bandwidth and signal levels          | Bandwidth and SNR                        |
| Main purpose              | Signaling-rate limit                 | Information-capacity limit               |
| Noise explicitly included | No                                   | Yes                                      |
| Practical importance      | Symbol-rate and modulation reasoning | Fundamental capacity bound               |

These formulas describe different theoretical constraints. They should not be treated as interchangeable.

## **14.4 Why Shannon capacity matters**

The theorem establishes that communication systems cannot transmit unlimited information through a finite-bandwidth noisy channel.

To approach the theoretical limit, engineers use:

- Efficient modulation.
- Error-correcting codes.
- Adaptive coding and modulation.
- Multiple antennas.
- Diversity techniques.
- Improved receiver algorithms.
- Better channel estimation.

Modern communication systems operate below the theoretical capacity because of practical constraints, implementation overhead, and changing channel conditions.

# **15. Attenuation, Distortion, and Interference**

Real communication channels are imperfect.

Signals change as they propagate through physical media.

Three major problems are:

1. Attenuation.
2. Distortion.
3. Interference.

## **15.1 Attenuation**

Attenuation is the reduction in signal strength as it travels through a medium.

Causes include:

- Conductor resistance.
- Dielectric losses.
- Optical absorption.
- Scattering.
- Free-space path loss.
- Connectors and splices.

Attenuation is commonly expressed in decibels.

\\[ L\_{dB}=10\log\_{10} \left( \frac{P\_{in}}{P\_{out}} \right) \\]

For a power reduction from 100 mW to 10 mW:

\\[ L\_{dB}=10\log\_{10}(10) \\]

\\[ L\_{dB}=10\text{ dB} \\]

## **15.2 Distortion**

Distortion occurs when a signal's shape changes during transmission.

Types include:

- Amplitude distortion.
- Phase distortion.
- Frequency-dependent attenuation.
- Nonlinear distortion.
- Delay distortion.

A channel may attenuate different frequency components by different amounts, changing the original waveform.

## **15.3 Interference**

Interference occurs when unwanted signals affect the intended signal.

Examples:

- Electromagnetic interference.
- Radio-frequency interference.
- Crosstalk.
- Adjacent-channel interference.
- Co-channel interference.

In wireless networks, interference is a major factor influencing channel selection, modulation, and achievable throughput.

## **15.4 Crosstalk**

Crosstalk occurs when a signal in one communication path couples into another path.

It can occur in:

- Copper cables.
- Circuit boards.
- Electrical connectors.
- Closely spaced transmission lines.

Twisted-pair cable construction helps reduce certain forms of crosstalk.

## **15.5 Dispersion**

Dispersion occurs when different components of a signal propagate at different velocities.

It is particularly important in optical fiber systems.

Major types include:

- Modal dispersion.
- Chromatic dispersion.
- Polarization-mode dispersion.

Dispersion can cause transmitted pulses to spread and overlap, making it harder for receivers to distinguish adjacent symbols.

# **16. Wireless Propagation and Free-Space Path Loss**

Wireless signals spread as they travel through free space.

The received power generally decreases with distance, assuming other conditions remain fixed.

## **16.1 Free-space path loss**

The Friis transmission relationship describes ideal free-space propagation under specified antenna and far-field assumptions.

A common path-loss formula is:

\\[ FSPL= \left(\frac{4\pi d}{\lambda}\right)^2 \\]

Expressed in decibels:

\\[ FSPL\_{dB} = 20\log\_{10}\left(\frac{4\pi d}{\lambda}\right) \\]

A commonly used form is:

\\[ FSPL\_{dB} = 32.44 + 20\log\_{10}(d\_{km}) + 20\log\_{10}(f\_{MHz}) \\]

This form assumes distance in kilometers and frequency in megahertz.

## **16.2 Example**

Consider:

- Distance = 1 km.
- Frequency = 2,400 MHz.

\\[ FSPL= 32.44+ 20\log\_{10}(1)+ 20\log\_{10}(2400) \\]

Since:

\\[ \log\_{10}(1)=0 \\]

\\[ FSPL\approx32.44+67.60 \\]

\\[ \boxed{FSPL\approx100.04\text{ dB}} \\]

This is ideal free-space path loss, not a complete prediction of real-world Wi-Fi performance.

Real environments include walls, terrain, reflections, antenna orientation, atmospheric effects, and interference.

## **16.3 Frequency and path loss**

At the same distance, free-space path loss increases with frequency.

However, real-world coverage depends on much more than frequency alone.

Other considerations include:

- Transmit power.
- Antenna gain.
- Receiver sensitivity.
- Channel bandwidth.
- Regulatory limits.
- Obstruction.
- Propagation environment.

# **17. Modulation Fundamentals**

Modulation is the process of changing a carrier signal according to the information being transmitted.

A carrier can be modified in amplitude, frequency, phase, or combinations of these properties.

## **17.1 Amplitude Shift Keying (ASK)**

ASK represents digital information by changing carrier amplitude.

```
Bit 1:  /\/\/\/\/\/\/\
Bit 0:  ______________
```

Conceptually, a carrier is present at one amplitude for one symbol and at another amplitude for a different symbol.

## **17.2 Frequency Shift Keying (FSK)**

FSK represents information using different carrier frequencies.

```
Symbol A:  /\/\/\/\/\
Symbol B:  /\/\ /\/\ /\/\
```

Different frequencies represent different symbols.

## **17.3 Phase Shift Keying (PSK)**

PSK represents information through changes in carrier phase.

Common variants:

- BPSK.
- QPSK.
- 8-PSK.

QPSK uses four phase states and can represent:

\\[ \log_2(4)=2 \\]

bits per symbol.

## **17.4 Quadrature Amplitude Modulation (QAM)**

QAM varies both amplitude and phase.

Examples:

- 16-QAM.
- 64-QAM.
- 256-QAM.
- 1024-QAM.

For 256-QAM:

\\[ \log_2(256)=8 \\]

Each ideal symbol represents 8 bits before accounting for coding and other overhead.

[调制技术回顾（通俗易懂）-CSDN博客](https://images.openai.com/static-rsc-4/-FU9WibLdWa-4OB4eVyRlITyo0zxdfTPAEM9Cmr956l6fBWKzuQCIQhJlzhsjLrvaxoFXEJ0Qx047iNt5sjABHMBFRx1wulm3JMd2D2y6RnvIxS4TkN_YZS5mylF_uBv1aWGnD_4DZy8YKEcfdFqPZH8jM7TF8qTvIYdXj9xiGo?purpose=inline)

[blog.csdn.net](https://blog.csdn.net/weixin_47065524/article/details/138247341?utm_source=chatgpt.com)

Higher-order QAM can improve spectral efficiency but requires better signal quality and receiver accuracy.

This is why modern wireless systems adapt their modulation and coding schemes according to channel conditions.

# **18. Multiplexing**

Multiplexing allows multiple information streams to share a communication resource.

## **18.1 Frequency Division Multiplexing (FDM)**

Different signals occupy different frequency bands.

```
Frequency Spectrum

|--- Channel A ---|--- Channel B ---|--- Channel C ---|
```

Applications:

- Radio broadcasting.
- Cable systems.
- Some broadband communication systems.

## **18.2 Time Division Multiplexing (TDM)**

Different users or streams share the channel at different time intervals.

```
Time:

| User A | User B | User C | User A | User B |
```

Applications:

- Traditional digital telephony.
- Certain synchronous communication systems.

## **18.3 Wavelength Division Multiplexing (WDM)**

WDM transmits multiple optical wavelengths through the same optical fiber.

```
+----------+
| Optical  |
| Channel 1| ----\
+----------+      \
+----------+       \
| Optical  | -------> Optical Fiber
| Channel 2|       /
+----------+      /
+----------+     /
| Optical  | ---/
| Channel 3|
+----------+
```

WDM allows substantial aggregate capacity over optical fiber infrastructure.

Common variants include:

- CWDM — Coarse Wavelength Division Multiplexing.
- DWDM — Dense Wavelength Division Multiplexing.

## **18.4 Code Division Multiple Access (CDMA)**

CDMA allows multiple users to share a communication channel using distinguishable spreading codes.

It was important in earlier generations of cellular communication.

## **18.5 Orthogonal Frequency Division Multiplexing (OFDM)**

OFDM divides a wide channel into multiple orthogonal subcarriers.

It is used in technologies including:

- Wi-Fi.
- LTE.
- 5G NR, with its OFDM-based radio waveform framework.

OFDM helps manage frequency-selective channel effects and supports efficient allocation of resources.

# **19. Physical Layer Performance Considerations**

Physical-layer design must consider the interaction between signal characteristics and channel properties.

Important parameters include:

| Parameter            | Meaning                                                                       |
| -------------------- | ----------------------------------------------------------------------------- |
| Bandwidth            | Frequency range available                                                     |
| SNR                  | Signal power relative to noise                                                |
| BER                  | Bit error rate                                                                |
| Symbol rate          | Symbols transmitted per second                                                |
| Modulation order     | Number of distinct signal states                                              |
| Coding rate          | Fraction of transmitted coded bits representing information                   |
| Spectral efficiency  | Data rate per hertz                                                           |
| Link budget          | Expected received signal power                                                |
| Receiver sensitivity | Minimum signal level for a specified operating condition                      |
| Noise figure         | Degradation of SNR introduced by a receiver component                         |
| Channel coherence    | How long or over what bandwidth channel properties remain sufficiently stable |

## **19.1 Bit Error Rate**

Bit Error Rate (BER) measures the fraction of received bits that are incorrect.

\\[ BER=\frac{\text{Number of erroneous bits}}{\text{Total received bits}} \\]

Example:

If 100 bits are incorrect out of \\(10^9\\) received bits:

\\[ BER=\frac{100}{10^9} \\]

\\[ \boxed{BER=10^{-7}} \\]

BER is an important measure of physical communication quality.

## **19.2 Bit Error Rate versus Packet Loss**

These metrics describe different problems.

- BER measures incorrect bits.
- Packet loss measures packets that do not successfully arrive or are discarded.

A link can have low BER while still experiencing packet loss due to congestion, buffer exhaustion, or other failures.

Likewise, link-layer error detection may discard corrupted frames, resulting in packet loss at higher layers.

## **19.3 Forward Error Correction**

Forward Error Correction (FEC) adds structured redundancy to transmitted data so the receiver can detect or correct certain errors without requiring retransmission.

Examples:

- Hamming codes.
- Reed-Solomon codes.
- Convolutional codes.
- Turbo codes.
- LDPC codes.
- Polar codes.

Different systems use different coding schemes depending on their performance, latency, complexity, and channel requirements.

# **20. Integrated Numerical Problems**

This section combines the concepts into practical engineering calculations.

## **Problem 1 — Frequency and period**

A communication signal operates at 500 MHz.

Calculate its period.

\\[ T=\frac{1}{f} \\]

\\[ T=\frac{1}{500\times10^6} \\]

\\[ \boxed{T=2\text{ ns}} \\]

## **Problem 2 — Wavelength**

Calculate the free-space wavelength of a 5 GHz signal.

\\[ \lambda=\frac{c}{f} \\]

\\[ \lambda=\frac{3\times10^8}{5\times10^9} \\]

\\[ \boxed{\lambda=0.06\text{ m}=6\text{ cm}} \\]

## **Problem 3 — SNR conversion**

A receiver has an SNR of 30 dB.

Calculate its linear SNR.

\\[ SNR=10^{30/10} \\]

\\[ \boxed{SNR=1000} \\]

## **Problem 4 — Shannon capacity**

A channel has:

- Bandwidth = 10 MHz.
- SNR = 30 dB.

Convert SNR:

\\[ SNR=1000 \\]

Apply Shannon-Hartley:

\\[ C=10^7\log_2(1001) \\]

\\[ \boxed{C\approx99.67\text{ Mbps}} \\]

This is the theoretical capacity under the model assumptions.

## **Problem 5 — Nyquist maximum bit rate**

A noiseless channel has:

- Bandwidth = 4 kHz.
- 8 signaling levels.

\\[ R_b\leq2B\log_2(M) \\]

\\[ R_b\leq2(4000)\log_2(8) \\]

\\[ R_b\leq8000\times3 \\]

\\[ \boxed{R_b\leq24\text{ kbps}} \\]

## **Problem 6 — Digital sampling**

A sensor produces an analog signal with a maximum frequency component of 15 kHz.

Determine the minimum theoretical sampling rate.

\\[ f_s>2f\_{max} \\]

\\[ f_s>2(15,000) \\]

\\[ \boxed{f_s>30\text{ kHz}} \\]

A practical implementation should also consider the anti-aliasing filter and required transition band.

## **Problem 7 — dBm conversion**

Convert 250 mW into dBm.

\\[ P\_{dBm}=10\log\_{10}(250) \\]

\\[ \boxed{P\_{dBm}\approx23.98\text{ dBm}} \\]

## **Problem 8 — Fiber propagation delay**

An optical link has a length of 500 km. Assume propagation velocity is \\(2\times10^8\\) m/s.

\\[ D=\frac{500,000}{2\times10^8} \\]

\\[ D=0.0025\text{ s} \\]

\\[ \boxed{D=2.5\text{ ms one-way}} \\]

This excludes equipment processing, queueing, and additional route length.

## **Problem 9 — Link budget**

A wireless transmitter has:

- Transmit power = 23 dBm.
- Transmit antenna gain = 4 dBi.
- Receive antenna gain = 2 dBi.
- Path and system losses = 105 dB.

\\[ P_r=23+4+2-105 \\]

\\[ \boxed{P_r=-76\text{ dBm}} \\]

The link can be evaluated further using receiver sensitivity and the required SNR.

## **Problem 10 — Spectral efficiency**

A wireless link delivers 200 Mbps over a 40 MHz channel.

\\[ \eta=\frac{200}{40} \\]

\\[ \boxed{\eta=5\text{ bits/s/Hz}} \\]

This describes achieved bit-rate efficiency if the stated rate and bandwidth use compatible definitions.

# **21. Practical Laboratory Work**

The mathematical theory becomes much more useful when connected to measurable signals.

## **Lab 1 — Generate and analyze a sinusoidal signal**

Use Python and NumPy.

```
import numpy as npimport matplotlib.pyplot as pltfrequency = 1000amplitude = 2sampling_rate = 100000duration = 0.005t = np.arange(    0,    duration,    1 / sampling_rate)signal = amplitude * np.sin(    2 * np.pi * frequency * t)plt.plot(t, signal)plt.xlabel("Time (seconds)")plt.ylabel("Amplitude")plt.title("1 kHz Sinusoidal Signal")plt.grid()plt.show()
```

Tasks:

1. Change the frequency to 500 Hz.
2. Change it to 5 kHz.
3. Compare the number of cycles.
4. Change the amplitude.
5. Add a phase offset of 90 degrees.
6. Calculate the signal period.

## **Lab 2 — Observe aliasing**

```
import numpy as npimport matplotlib.pyplot as pltsignal_frequency = 900sampling_rate = 1000duration = 0.02t = np.arange(    0,    duration,    1 / sampling_rate)signal = np.sin(    2 * np.pi * signal_frequency * t)plt.stem(t, signal)plt.xlabel("Time (seconds)")plt.ylabel("Amplitude")plt.title("Sampled Signal and Aliasing")plt.grid()plt.show()
```

Tasks:

1. Change the sampling rate to 5,000 Hz.
2. Compare the resulting samples.
3. Change the signal frequency.
4. Explain why insufficient sampling causes ambiguity.
5. Describe the role of anti-aliasing filters.

## **Lab 3 — Calculate an FFT**

```
import numpy as npimport matplotlib.pyplot as pltsampling_rate = 10000duration = 1.0t = np.arange(    0,    duration,    1 / sampling_rate)signal = (    np.sin(2 * np.pi * 100 * t)    + 0.5 * np.sin(2 * np.pi * 300 * t))spectrum = np.fft.rfft(signal)frequencies = np.fft.rfftfreq(    len(signal),    d=1 / sampling_rate)magnitude = np.abs(spectrum)plt.plot(frequencies, magnitude)plt.xlabel("Frequency (Hz)")plt.ylabel("Magnitude")plt.title("Frequency Spectrum")plt.grid()plt.show()
```

Tasks:

1. Identify the 100 Hz component.
2. Identify the 300 Hz component.
3. Change their amplitudes.
4. Add a 500 Hz component.
5. Explain how the frequency spectrum changes.

## **Lab 4 — SNR and channel capacity calculator**

```
import mathdef snr_linear(snr_db):    return 10 ** (snr_db / 10)def shannon_capacity(bandwidth_hz, snr_db):    snr = snr_linear(snr_db)    return bandwidth_hz * math.log2(1 + snr)bandwidth = 10_000_000snr_db = 25capacity = shannon_capacity(    bandwidth,    snr_db)print(f"Capacity: {capacity / 1e6:.2f} Mbps")
```

Tasks:

1. Change the bandwidth.
2. Change the SNR.
3. Compare the capacity at 10 dB, 20 dB, and 30 dB.
4. Explain why doubling bandwidth and doubling SNR do not have equivalent effects.

## **Lab 5 — Build a link-budget calculator**

```
def received_power(    tx_power_dbm,    tx_gain_dbi,    rx_gain_dbi,    total_losses_db):    return (        tx_power_dbm        + tx_gain_dbi        + rx_gain_dbi        - total_losses_db    )result = received_power(    tx_power_dbm=23,    tx_gain_dbi=4,    rx_gain_dbi=2,    total_losses_db=105)print(f"Received power: {result:.2f} dBm")
```

Tasks:

1. Change transmitter power.
2. Change antenna gains.
3. Increase path loss.
4. Compare received power with a hypothetical receiver sensitivity.
5. Explain why receiver sensitivity alone does not guarantee reliable communication.

# **22. Applications Across Modern Networking**

The concepts in this chapter are directly relevant to multiple engineering domains.

## **22.1 Ethernet**

Ethernet relies on physical signaling, encoding, clock recovery, and link-specific electrical or optical characteristics.

Examples of engineering concerns:

- Signal integrity.
- Cable characteristics.
- Transmission distance.
- Symbol rate.
- Error detection.
- Link negotiation.

## **22.2 Wi-Fi**

Wi-Fi depends on:

- Radio propagation.
- Frequency allocation.
- Modulation.
- Coding.
- Multiplexing.
- Interference management.
- Signal strength.
- Channel conditions.

Understanding SNR and modulation explains why a Wi-Fi link can remain connected while its throughput changes substantially.

## **22.3 Cellular networking**

Cellular systems use sophisticated radio engineering.

Relevant concepts:

- Frequency reuse.
- Modulation and coding.
- Multiple antennas.
- Channel estimation.
- OFDM.
- Adaptive transmission.
- Inter-cell interference.
- Handover.

## **22.4 Optical networking**

Optical communication relies on:

- Light sources.
- Optical modulation.
- Fiber propagation.
- Dispersion.
- Attenuation.
- Photodetection.
- Wavelength multiplexing.

This is fundamental to Internet backbone infrastructure and data-center interconnects.

## **22.5 Embedded and industrial systems**

Embedded devices may communicate using:

- UART.
- RS-232.
- RS-485.
- CAN.
- Ethernet.
- Optical links.
- Wireless communication.

Even when a protocol operates at a higher logical layer, physical properties determine the actual communication reliability.

## **22.6 Financial and payment infrastructure**

Payment systems depend on communication links with carefully controlled availability, latency, and reliability.

Examples:

- POS terminal to payment gateway.
- Payment gateway to switch.
- Switch to acquirer.
- HSM to payment processing services.
- Terminal management systems.
- Bank and financial institution connectivity.

For a payment terminal, poor radio conditions may cause a transaction timeout even if the payment application itself is functioning correctly.

Network engineers must therefore distinguish:

- Application failures.
- Transport failures.
- Routing failures.
- Link failures.
- Physical-layer signal problems.

# **23. Advanced Concepts and Research Directions**

The physical and mathematical foundations of communication continue to evolve.

Important areas include:

## **23.1 Multiple-Input Multiple-Output (MIMO)**

MIMO uses multiple transmit and receive antennas.

It can improve:

- Data throughput.
- Spectral efficiency.
- Reliability.
- Spatial diversity.

MIMO is a key technology in modern Wi-Fi and cellular communication.

## **23.2 Massive MIMO**

Massive MIMO uses large antenna arrays to serve multiple users and improve spatial processing.

It is important in advanced cellular networks.

## **23.3 Beamforming**

Beamforming uses coordinated antenna signals to shape the direction or spatial characteristics of transmitted or received energy.

It can improve signal quality in particular directions.

## **23.4 Software-defined radio**

Software-defined radio moves some traditionally hardware-specific radio functions into programmable digital processing systems.

This enables:

- Flexible modulation.
- Configurable signal processing.
- Rapid experimentation.
- Protocol research.
- Spectrum analysis.

## **23.5 Cognitive radio**

Cognitive radio research explores systems that adapt transmission behavior based on observed spectrum conditions and policy constraints.

## **23.6 Terahertz communication**

Terahertz communication explores extremely high-frequency electromagnetic bands for potential future high-capacity wireless links.

Challenges include:

- Propagation loss.
- Material absorption.
- Hardware complexity.
- Atmospheric effects.
- Antenna design.
- Practical range.

## **23.7 Reconfigurable intelligent surfaces**

These systems explore programmable electromagnetic surfaces that can influence wireless propagation environments.

Potential applications include coverage enhancement and controlled signal reflection.

## **23.8 Quantum communication**

Quantum communication uses quantum-mechanical principles to transmit or establish information.

An important example is quantum key distribution (QKD).

It is distinct from ordinary quantum computing and does not imply that all communication becomes quantum-based.

# **24. Engineering Knowledge Assessment**

Before progressing, ensure you can explain the following without relying entirely on memorized definitions.

## **Mathematical and signal foundations**

1. Explain the relationship between frequency, period, wavelength, and propagation speed.
2. Distinguish angular frequency from ordinary frequency.
3. Explain the meaning of phase and phase difference.
4. Describe the relationship between amplitude, peak amplitude, and RMS amplitude.
5. Explain why complex numbers are useful in communication engineering.
6. Distinguish continuous-time, discrete-time, analog, and digital signals.

## **Physical communication**

7. Explain how electromagnetic waves propagate.
8. Compare guided and unguided media.
9. Compare copper, coaxial, and optical fiber communication.
10. Explain reflection, refraction, diffraction, and scattering.
11. Describe attenuation, distortion, dispersion, and interference.
12. Explain why signal quality changes with distance and environment.

## **Digital communication**

13. Explain sampling, quantization, and encoding.
14. State the Nyquist-Shannon sampling theorem.
15. Explain aliasing and anti-aliasing.
16. Calculate quantization levels for a given bit depth.
17. Distinguish bit rate and symbol rate.
18. Explain ASK, FSK, PSK, and QAM.

## **Information theory and performance**

19. Calculate linear SNR from dB.
20. Explain the difference between dB, dBm, and dBW.
21. Calculate power gain and attenuation.
22. Explain the Nyquist bit-rate limit.
23. Explain Shannon-Hartley channel capacity.
24. Compare Nyquist and Shannon limits.
25. Calculate spectral efficiency.
26. Explain the significance of BER and FEC.

## **Engineering applications**

27. Calculate a simple wireless link budget.
28. Explain free-space path loss.
29. Describe how OFDM divides a communication channel.
30. Explain why MIMO improves wireless communication.
31. Identify the physical-layer challenges of a long-distance fiber link.
32. Explain how poor signal quality can affect a payment terminal's transaction reliability.

# **25. Chapter Summary**

This chapter established the mathematical and physical principles underlying communication systems.

The central ideas are:

- Communication systems transform information into physical signals.
- Signal behavior can be described through amplitude, frequency, phase, period, and wavelength.
- Electromagnetic waves provide the basis for radio and optical communication.
- Copper, coaxial, fiber, and wireless media have different physical characteristics.
- Digital communication relies on sampling, quantization, encoding, and modulation.
- Noise and interference influence the reliability of signal transmission.
- Decibels provide a logarithmic representation of power and signal ratios.
- Fourier analysis provides a bridge between time-domain and frequency-domain signal behavior.
- The Nyquist limit and Shannon-Hartley theorem describe fundamental communication constraints.
- Attenuation, distortion, dispersion, and propagation loss determine practical link performance.
- Modulation and multiplexing allow communication systems to use available physical resources efficiently.
- Link budgets, SNR, BER, and channel capacity provide quantitative tools for communication engineering.

These concepts form the foundation for understanding Ethernet signaling, Wi-Fi, cellular systems, optical networks, and physical-layer protocol design.

# **Volume IV — Networking Engineering Progress**

**Chapter 02 — Completed**

8.33% complete

# **2 / 24**

**Completed chapters**

1. Foundations and Intellectual Principles of Networking Engineering
2. Mathematical and Physical Foundations of Communication

**Next — Chapter 03: Signals, Encoding, Bandwidth, and Transmission Media**

Upcoming focus:

1. Signal representation and transmission encoding.
2. Line coding: NRZ, NRZI, Manchester, and differential Manchester.
3. Block coding and scrambling.
4. Digital modulation and constellation analysis.
5. Baseband and passband transmission.
6. Symbol synchronization and clock recovery.
7. Channel bandwidth and spectral efficiency.
8. Copper Ethernet transmission and signal integrity.
9. Optical transmission, transceivers, and fiber engineering.
10. Wireless transmission and radio-channel characteristics.
11. Multiplexing and multiple-access techniques.
12. Physical-layer performance measurement and troubleshooting.