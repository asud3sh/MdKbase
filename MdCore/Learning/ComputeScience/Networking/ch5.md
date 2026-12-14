# **Volume IV — Networking Engineering**

## **Chapter 05 — Ethernet, MAC, ARP, VLANs, Switching, and Bridging**



Chapter 05

Volume IV

IEEE 802.3 · Layer 2 · LAN Engineering



# **1. Introduction to Ethernet and Local Area Networks**

Ethernet is one of the foundational technologies of modern computer networking.

It provides the mechanisms through which devices communicate across wired local-area networks (LANs).

Ethernet defines important aspects of communication, including:

- Frame structure.
- MAC addressing.
- Frame transmission.
- Frame reception.
- Media access behavior.
- Link operation.
- Error detection.
- Physical-layer interfaces and signaling specifications.

Modern Ethernet networks are commonly built using switches, network interface cards, copper cabling, optical fiber, and standardized Ethernet PHY technologies.

Ethernet is defined primarily through the IEEE 802.3 family of standards.

## **1.1 What is a Local Area Network?**

A Local Area Network is a network connecting devices within a relatively limited administrative or geographic area.

Examples:

- Home networks.
- Office networks.
- University networks.
- Data-center networks.
- Industrial networks.
- Hospital networks.
- Payment-terminal networks.
- Laboratory networks.

A typical Ethernet LAN:

```
                  INTERNET
                     |
                     |
                +----+----+
                | Router  |
                +----+----+
                     |
                     |
                +----+----+
                | Switch  |
                +----+----+
                 /   |   \
                /    |    \
               /     |     \
          +------+ +------+ +------+
          | PC 1 | | PC 2 | | POS  |
          +------+ +------+ +------+
```

The switch connects devices within the local Ethernet network.

The router provides connectivity to other IP networks.

## **1.2 Ethernet's architectural position**

Ethernet spans two conceptual OSI layers:

- Layer 1: Physical signaling and transmission.
- Layer 2: Data-link framing and MAC functionality.

Its operation can be summarized as:

```
Application Data
       |
       v
TCP / UDP
       |
       v
IP Packet
       |
       v
Ethernet Frame
       |
       v
Ethernet PHY
       |
       v
Electrical / Optical Signals
```

Ethernet is therefore not simply a cable or connector. It is a family of link-layer and physical-layer technologies.

# **2. History and Evolution of Ethernet**

Ethernet originated from research into packet-based local networking.

Robert Metcalfe and colleagues developed early Ethernet technology at Xerox PARC during the 1970s.

Its evolution involved several important milestones.

| Period     | Development                                              |
| ---------- | -------------------------------------------------------- |
| 1970s      | Early Ethernet research and implementation               |
| 1980       | DIX Ethernet specification                               |
| 1983       | IEEE 802.3 standardization                               |
| 1990s      | Fast Ethernet adoption                                   |
| Late 1990s | Gigabit Ethernet                                         |
| 2000s      | 10 Gigabit Ethernet expansion                            |
| 2010s      | 40G, 100G and higher-speed data-center Ethernet          |
| 2020s      | 200G, 400G, 800G and continuing higher-speed development |

## **2.1 Important Ethernet families**

| Standard family   | Typical speed |
| ----------------- | ------------- |
| 10BASE-T          | 10 Mbps       |
| 100BASE-TX        | 100 Mbps      |
| 1000BASE-T        | 1 Gbps        |
| 2.5GBASE-T        | 2.5 Gbps      |
| 5GBASE-T          | 5 Gbps        |
| 10GBASE-T         | 10 Gbps       |
| 25GBASE-SR        | 25 Gbps       |
| 40GBASE-SR4       | 40 Gbps       |
| 100GBASE-SR4      | 100 Gbps      |
| 400GBASE variants | 400 Gbps      |
| 800GBASE variants | 800 Gbps      |

These are representative examples, not an exhaustive list. Ethernet specifications include many copper, optical, and specialized physical interfaces.

## **2.2 Understanding Ethernet naming**

Consider:

`1000BASE-T`

- `1000`: nominal data rate of 1000 Mbps.
- `BASE`: baseband transmission.
- `T`: twisted-pair copper medium.

Another example:

`10GBASE-SR`

- `10G`: 10 Gbps.
- `BASE`: baseband transmission.
- `SR`: short-reach optical interface.

Ethernet naming conventions communicate important physical-layer characteristics.

# **3. Ethernet Architecture and Components**

A functional Ethernet link consists of several components.

[What Is an SFP Module? Types, Uses, and How to Choose the Right One](https://images.openai.com/static-rsc-4/xIfpZKevp-w2GzP7Ux31GOmfZdk94fp1DBqA-0i1mWVpiTxrKZpJp9ZGZ1SoO1irp1_p3EPRANuvWeNn3YjjKSXoPOQAb0JapOSYp3eBw4NY5PhlcG4lfGrfhz72__oHRMQNOK0--0TnvsknNs3G0PWTA6WmBYlexNTEnxbyt-s?purpose=inline)

[focc-fiber.com](https://www.focc-fiber.com/info/what-is-an-sfp-module-types-uses-and-how-to-103501066.html?utm_source=chatgpt.com)

## **3.1 Network Interface Card**

A Network Interface Card (NIC) connects a host to a network.

It may be:

- Integrated into a motherboard.
- Installed as a PCIe expansion card.
- Implemented as a USB adapter.
- Integrated into an embedded processor.
- Implemented within a system-on-chip.

Typical NIC responsibilities include:

- Frame transmission.
- Frame reception.
- MAC address handling.
- Frame validation.
- DMA operations.
- Interrupt generation.
- Checksum offloading.
- Segmentation offloading.
- Queue management.

A NIC generally contains a MAC controller and a physical-layer interface or PHY.

## **3.2 MAC and PHY**

The Ethernet interface is commonly understood through two important functional components.

**MAC — Media Access Control**

Responsible for link-layer functions such as:

- Frame construction.
- MAC addressing.
- Frame reception.
- Frame validation.
- Transmission control.

**PHY — Physical Layer Device**

Responsible for physical communication functions such as:

- Signal encoding.
- Signal transmission.
- Signal reception.
- Link establishment.
- Physical medium interfacing.

Conceptually:

```
+----------------------------------+
| Operating System                 |
+----------------------------------+
| Network Stack                    |
+----------------------------------+
| NIC Driver                       |
+----------------------------------+
| MAC Controller                   |
+----------------------------------+
| PHY                              |
+----------------------------------+
| Cable / Fiber                    |
+----------------------------------+
| Switch PHY                       |
+----------------------------------+
| Switch MAC                       |
+----------------------------------+
| Switching Fabric                 |
+----------------------------------+
```

Actual hardware integration varies by platform.

## **3.3 Ethernet connectors and media**

[Robot or human?](https://images.openai.com/static-rsc-4/5aXFZuwGGKP84tcoDywfqLNdHuwFmuVKpmYDmNRZxJ64q4kt3Kb3UN2kSindyB0MSFJePWNZTLKr5lHqUr65JFfCMpzbnuATullnv027d1I4PgmdXP5LNlKtXN3PGNMrfMaijF_HI8flmWVPPU7NX4jxEzU-HFLC8jNEsgnp1-4?purpose=inline)

**RJ45-style connector**

Commonly used with twisted-pair Ethernet cabling.

[What is LC Fiber Connector? - Newsun Tech](https://images.openai.com/static-rsc-4/OBKSYrX7q7pyMqZSHnze4VAGSkiC8l9AyzMfwZ50tzjf6jp0WIX51zdBnr12jPl5kh5banZ5EiV8B57b-N8Hs6dmLCy3wl0QRoNvpTXYeevl_YOpFG93LpPwskPy648vE81R5pOoQkcvIgNq8SS0GzuCdqEUaW3t-Lbx_k1PaAI?purpose=inline)

**Fiber connector**

Commonly used with optical Ethernet links.

[STARTECH.COM | günstig kaufen](https://images.openai.com/static-rsc-4/ar0NLHZO5Lca-Q10egMaJImVr-Kng7L1z8-hyRiCqBjqrWDE9kUN4vk4NnxCRQ4p2X19YsMy33FNwyWysnKksXxqm2pe3ejfDzqZeaEWGzqb--66330UEHSaPsN6Rq-O_mTMlq6t-DPZngfP0IqfZePeEm9m8hyskH-4Z54C3-I?purpose=inline)

**SFP transceiver**

Modular optical or copper interface.

[CAT6 Ethernet Network Cable (100m)](https://images.openai.com/static-rsc-4/PMdozeWSVThpV7cFt-CtAPrPstyEBTgeMLbLo6a7xyc5gyPkfeBCZsGnqYw5afudbUtszmVV9AXJuyZKQ7ffoqpMpW_eC8IDyTnfLOvbjaGTcSTCft4glZCbNDvGUtlBnpzu0ATZOhi87hal_2bOt5W1erDtUdtgs6P8RYLd-HU?purpose=inline)

**Twisted-pair cable**

Copper transmission medium for Ethernet.

# **4. Ethernet Frame Structure**

Ethernet uses frames to carry network-layer packets and other payloads.

The Ethernet frame contains control information and a payload.

## **4.1 Ethernet II frame**

Ethernet II is widely used for IP communication.

```
+--------------------------+
| Destination MAC          | 6 bytes
+--------------------------+
| Source MAC               | 6 bytes
+--------------------------+
| EtherType                | 2 bytes
+--------------------------+
| Payload                  | 46–1500 bytes*
+--------------------------+
| Frame Check Sequence     | 4 bytes
+--------------------------+
```

*For conventional untagged Ethernet II frames with a 1500-byte payload limit, the minimum payload is padded to 46 bytes when necessary.*

The standard Ethernet MAC frame size is commonly described as:

- Minimum: 64 bytes.
- Maximum: 1518 bytes without an 802.1Q tag.
- Maximum: 1522 bytes with a single 802.1Q VLAN tag.

These sizes exclude the preamble, Start Frame Delimiter, and interpacket gap.

Jumbo frames are supported by many implementations but are not part of the conventional 1500-byte Ethernet payload baseline.

## **4.2 Destination MAC address**

The destination MAC address identifies the intended link-layer recipient.

Possible destinations include:

- Individual unicast addresses.
- Multicast addresses.
- Broadcast address.

The Ethernet broadcast address is:

```
FF:FF:FF:FF:FF:FF
```

A frame sent to this address is intended for all stations in the relevant broadcast domain.

## **4.3 Source MAC address**

The source MAC address identifies the transmitting interface for the frame.

Switches use source MAC addresses to learn which interfaces are reachable through which switch ports.

## **4.4 EtherType**

EtherType identifies the protocol carried in the Ethernet payload.

Common examples:

| EtherType | Protocol                      |
| --------- | ----------------------------- |
| `0x0800`  | IPv4                          |
| `0x0806`  | ARP                           |
| `0x86DD`  | IPv6                          |
| `0x8100`  | IEEE 802.1Q VLAN-tagged frame |
| `0x88CC`  | LLDP                          |

For example, when EtherType is `0x0800`, the Ethernet payload normally contains an IPv4 packet.

## **4.5 Frame Check Sequence**

The Frame Check Sequence (FCS) is a 32-bit cyclic redundancy check used to detect frame corruption.

Ethernet uses CRC-32-based error detection.

The FCS allows a receiver to detect certain transmission errors.

It does not provide:

- Error correction.
- Authentication.
- Encryption.
- Guaranteed retransmission.

Frames with invalid FCS values are normally discarded by the receiving MAC.

# **5. MAC Addressing**

A Media Access Control address is a link-layer identifier used by technologies such as Ethernet and Wi-Fi.

A conventional Ethernet MAC address contains 48 bits.

## **5.1 MAC address representation**

Example:

```
00:1A:2B:3C:4D:5E
```

The address consists of six octets.

Each octet contains eight bits.

\\[ 6 \times 8 = 48 \text{ bits} \\]

The same address may be represented in other formats:

```
00-1A-2B-3C-4D-5E
001A.2B3C.4D5E
001A2B3C4D5E
```

## **5.2 Traditional MAC address structure**

A universally administered unicast MAC address traditionally contains:

```
+--------------------------+--------------------------+
| Organizational Identifier| Interface Identifier     |
| First 24 bits            | Last 24 bits             |
+--------------------------+--------------------------+
```

The first portion is commonly associated with an organizational assignment.

The remaining portion is assigned by the organization under the relevant allocation rules.

However, this representation is not universal for all MAC addresses, especially locally administered addresses and newer allocation formats.

## **5.3 U/L bit and I/G bit**

The two least significant bits of the first octet have special meanings.

- I/G bit: Individual or Group.
- U/L bit: Universal or Local.

For the first octet:

```
Bit 7  Bit 6  Bit 5  Bit 4  Bit 3  Bit 2  Bit 1  Bit 0
                                         U/L    I/G
```

More precisely, when the octet is written in conventional most-significant-bit-first binary representation:

- Bit 0: I/G.
- Bit 1: U/L.

### **I/G bit**

| Value | Meaning              |
| ----- | -------------------- |
| 0     | Individual / unicast |
| 1     | Group / multicast    |

### **U/L bit**

| Value | Meaning                  |
| ----- | ------------------------ |
| 0     | Universally administered |
| 1     | Locally administered     |

## **5.4 Unicast, multicast, and broadcast**

**Unicast**

[Anycast Routing on Modern Networks: An Introduction](https://images.openai.com/static-rsc-4/sglgf7HhQxCttMdLq2yaUicSEGL5WgRhg-Ex_ncyxrbLH6OhoCcUf4F6RvmqqNiJT9ZJPIdxQGBaYEfH7sPcmvVd87TLGdWjaXFMt078bWPdkX8uI1vY3t-lPs3SJFiRpOLxEapQD6SBKZw4r_Aajkyh7MUaJSD1FCYt5vXYGbQ?purpose=inline)

[subspace.com](https://subspace.com/resources/anycast-routing-introduction?utm_source=chatgpt.com)

One sender communicates with one intended recipient.

**Multicast**

[What is Multicast Communication? - Sierra Hardware Design's Blog](https://images.openai.com/static-rsc-4/K-cxEbrVGcEYFloVf7YrgyTVfCj9BStDksti-rNeeQKSr8QGjBcFON6O5VWtGV5lyDWLNxD47_5MwZlsUTbN3NTEa9-uTgQZSeI24ww09NE-OYBTP1n5lMxNMxsae252Q78br_sNymxyip5-qu0r3vJr5ogGpeHiz_HEn7FhF2Y?purpose=inline)

[sierrahardwaredesign.com](https://sierrahardwaredesign.com/basic-networking/what-is-multicast-communication/?utm_source=chatgpt.com)

One sender communicates with a selected group of recipients.

**Broadcast**

[Week 5 - Intro to Network Technology](https://images.openai.com/static-rsc-4/0LdXVpXeprU285WcM_Y1DLxJqHR8deybzzgvVz-G03_1xlpXT_NX9iW3ir_zCAi1EohAFM_XpyWsZmyafMch9Gb3VZuCFPPMefsMIC-s1WeXWRZkQ2_VMKD3o-5PHW2kPl-qf8PlBNb-4squYeQRXzCJX9OfLLNa7udjAVi7O4w?purpose=inline)

[edshare.gcu.ac.uk](https://edshare.gcu.ac.uk/2145/2/index.html?utm_source=chatgpt.com)

One sender communicates with all devices in the relevant broadcast domain.

## **5.5 MAC address versus IP address**

| Property            | MAC address           | IP address               |
| ------------------- | --------------------- | ------------------------ |
| Architectural layer | Link                  | Network                  |
| Purpose             | Link-layer delivery   | Network-layer addressing |
| Scope               | Local link technology | Routed network           |
| Typical size        | 48 bits in Ethernet   | 32 or 128 bits           |
| Used by             | Switches and NICs     | Routers and hosts        |
| Example             | `00:1A:2B:3C:4D:5E`   | `192.0.2.10`             |

A MAC address is not a substitute for an IP address.

A host can have several IP addresses associated with the same network interface, and virtual interfaces can have their own MAC addresses.

# **6. Ethernet Switching**

An Ethernet switch connects multiple devices within a Layer 2 network.

It receives frames, learns MAC addresses, and forwards frames based on its MAC address table.

## **6.1 Basic switch architecture**

```
               +------------------+
               | Ethernet Switch  |
               |                  |
               |  MAC Table       |
               |  Switching       |
               |  Fabric          |
               +--------+---------+
                        |
        +---------------+---------------+
        |               |               |
        v               v               v
      Port 1          Port 2          Port 3
        |               |               |
        v               v               v
      Host A          Host B          Host C
```

## **6.2 MAC address learning**

Suppose Host A sends a frame to Host B.

The switch receives the frame on Port 1.

The switch examines the source MAC address and learns:

```
MAC_A -> Port 1
```

It then checks the destination MAC address.

If Host B is not yet known, the switch floods the frame to the other eligible ports in the same VLAN.

When Host B responds, the switch learns:

```
MAC_B -> Port 2
```

The switch can then forward later unicast frames directly between Ports 1 and 2.

## **6.3 MAC address table**

Example:

| MAC address         | VLAN | Port |
| ------------------- | ---- | ---- |
| `00:11:22:33:44:01` | 10   | 1    |
| `00:11:22:33:44:02` | 10   | 2    |
| `00:11:22:33:44:03` | 20   | 3    |
| `00:11:22:33:44:04` | 20   | 4    |

The VLAN column is important.

A switch's forwarding decision is generally made using both the destination MAC address and the VLAN context.

## **6.4 MAC learning algorithm**

Simplified logic:

```
RECEIVE FRAME
     |
     v
Read Source MAC
     |
     v
Learn Source MAC -> Incoming Port
     |
     v
Read Destination MAC
     |
     v
Lookup Destination in VLAN Table
     |
     +-------------------------+
     |                         |
     v                         v
Known Destination       Unknown Destination
     |                         |
     v                         v
Forward to Port         Flood within VLAN
```

Broadcast frames are also flooded within the relevant VLAN, subject to applicable filtering and control mechanisms.

## **6.5 MAC address aging**

Switches do not normally retain learned MAC entries indefinitely.

Dynamic entries expire after an aging interval if they are not refreshed.

Aging helps prevent stale forwarding information when devices move or disconnect.

Static entries can be configured manually and may follow different behavior.

## **6.6 Store-and-forward switching**

In store-and-forward switching, the switch receives the entire frame before forwarding it.

Advantages:

- Can validate FCS.
- Can discard corrupted frames.
- Supports straightforward handling of differing interface speeds.

Disadvantages:

- Requires buffering.
- Introduces additional forwarding latency compared with some alternatives.

## **6.7 Cut-through switching**

In cut-through switching, a switch begins forwarding after receiving enough information to make a forwarding decision.

Advantages:

\- Potentially lower forwarding latency.

Disadvantages:

\- May forward frames before their complete integrity has been checked.

Modern switches may support several forwarding modes and hardware-specific optimizations.

# **7. Bridging and Switching Concepts**

A bridge connects Layer 2 network segments.

An Ethernet switch is essentially a multiport bridge implemented with specialized hardware and forwarding logic.

## **7.1 Transparent bridging**

A transparent bridge:

1. Receives frames.
2. Learns source MAC addresses.
3. Maintains a forwarding database.
4. Forwards known unicast traffic.
5. Floods unknown unicast and relevant broadcast traffic.
6. Prevents forwarding through blocked ports when spanning-tree mechanisms require it.

## **7.2 Learning bridge example**

```
             Segment A
                 |
                 |
              +--+--+
              |     |
              |Bridge|
              |     |
              +--+--+
                 |
                 |
             Segment B
```

The bridge learns which MAC addresses exist on each segment.

It forwards frames only when necessary.

## **7.3 Collision domains**

A collision domain is a network segment where simultaneous transmissions can interfere under shared-medium Ethernet operation.

Traditional half-duplex Ethernet required collision-handling mechanisms.

Modern switched full-duplex Ethernet links generally provide a separate point-to-point collision domain per link and do not use CSMA/CD during normal operation.

## **7.4 Broadcast domains**

A broadcast domain is the logical area within which Layer 2 broadcast frames are distributed.

VLANs are commonly used to divide a switched infrastructure into multiple broadcast domains.

This is one of the most important reasons for VLAN deployment.

# **8. ARP — Address Resolution Protocol**

The Address Resolution Protocol maps an IPv4 address to a link-layer address on a local network.

It is specified in RFC 826.

A host needs the destination MAC address before transmitting an Ethernet frame to an IPv4 next hop.

## **8.1 Why ARP is necessary**

Suppose a computer has:

```
IP address:       192.168.10.10
Subnet mask:      255.255.255.0
Default gateway:  192.168.10.1
```

It wants to communicate with:

```
Destination IP:   192.168.10.20
```

The destination is within the same IPv4 subnet.

The computer needs the MAC address corresponding to `192.168.10.20`.

It uses ARP.

## **8.2 ARP request**

The computer broadcasts an ARP request:

```
Who has 192.168.10.20?

Tell 192.168.10.10
```

Conceptually:

```
                Host A
          192.168.10.10
                 |
                 |
                 v
       Broadcast ARP Request
                 |
       +---------+---------+
       |         |         |
       v         v         v
     Host B    Host C    Host D
 192.168.10.20
       |
       v
   ARP Reply
       |
       v
  Host A learns
  Host B's MAC
```

## **8.3 ARP reply**

The device owning the target IP address replies with its MAC address.

Example:

```
192.168.10.20 is at
00:AA:BB:CC:DD:EE
```

Host A stores this mapping in its ARP cache.

It can now construct the Ethernet frame.

## **8.4 ARP packet structure**

ARP contains fields such as:

| Field                   | Purpose                |
| ----------------------- | ---------------------- |
| Hardware Type           | Link-layer technology  |
| Protocol Type           | Network-layer protocol |
| Hardware Address Length | Hardware address size  |
| Protocol Address Length | Protocol address size  |
| Operation               | Request or reply       |
| Sender Hardware Address | Sender MAC             |
| Sender Protocol Address | Sender IPv4            |
| Target Hardware Address | Target MAC             |
| Target Protocol Address | Target IPv4            |

For Ethernet and IPv4, typical values are:

- Hardware type: 1.
- Protocol type: `0x0800`.
- Hardware address length: 6.
- Protocol address length: 4.
- Operation: 1 for request, 2 for reply.

## **8.5 ARP cache**

Linux command:

```
ip neigh show
```

Example output:

```
192.168.10.1 dev eth0 lladdr 00:11:22:33:44:55 REACHABLE
192.168.10.20 dev eth0 lladdr 00:AA:BB:CC:DD:EE STALE
```

The neighbor table stores information used for link-layer delivery.

Useful operations:

```
ip neigh show
```

```
ip neigh flush dev eth0
```

The flush operation changes the local neighbor cache and should be used carefully, especially on production systems.

## **8.6 ARP and routing**

An important distinction:

A host does not normally ARP for every remote destination IP address.

Suppose the destination is outside the local subnet.

The host resolves the MAC address of its default gateway, not the MAC address of the remote server.

Example:

```
Host IP:          192.168.10.10
Gateway IP:       192.168.10.1
Remote Server:    203.0.113.20
```

The Ethernet frame is addressed to the gateway's MAC address.

The IP packet is addressed to `203.0.113.20`.

```
Ethernet:
  Destination MAC = Gateway MAC

IPv4:
  Destination IP = 203.0.113.20
```

This distinction is fundamental to understanding routing.

## **8.7 ARP security concerns**

ARP does not provide cryptographic authentication.

This creates opportunities for ARP spoofing or poisoning.

An attacker on a shared Layer 2 network may send misleading ARP messages to associate an IP address with an attacker-controlled MAC address.

Potential consequences include:

- Traffic interception.
- Man-in-the-middle attacks.
- Denial of service.
- Traffic redirection.

Defensive mechanisms include:

- Dynamic ARP Inspection.
- DHCP snooping.
- Port security.
- Network segmentation.
- Static neighbor entries in carefully controlled environments.
- Encryption at higher layers.
- Monitoring for unusual ARP behavior.

Static ARP entries are not a universal solution for large dynamic networks.

# **9. IPv6 Neighbor Discovery Protocol**

IPv6 does not use ARP.

Instead, it uses Neighbor Discovery Protocol (NDP), defined in RFC 4861, and related IPv6 mechanisms.

NDP operates through ICMPv6.

Its responsibilities include:

- Router discovery.
- Neighbor discovery.
- Address resolution.
- Neighbor reachability detection.
- Duplicate Address Detection.
- Redirect functions.

## **9.1 Neighbor Solicitation**

A device sends an ICMPv6 Neighbor Solicitation message to discover the link-layer address associated with an IPv6 address.

## **9.2 Neighbor Advertisement**

The target device responds with a Neighbor Advertisement message containing the relevant link-layer information when applicable.

## **9.3 IPv6 Neighbor Discovery versus ARP**

| Property                    | ARP                         | IPv6 NDP                  |
| --------------------------- | --------------------------- | ------------------------- |
| Used with                   | IPv4                        | IPv6                      |
| Mechanism                   | ARP messages                | ICMPv6                    |
| Address resolution          | Yes                         | Yes                       |
| Router discovery            | No                          | Yes                       |
| Neighbor reachability       | Limited separate mechanisms | Built in                  |
| Duplicate address detection | No                          | Yes                       |
| Security extension          | Separate protections        | SEND specification exists |

IPv6 multicast is used for many Neighbor Discovery operations rather than Ethernet broadcast.

## **9.4 Linux commands**

```
ip -6 neigh show
```

Inspect IPv6 addresses:

```
ip -6 addr show
```

Inspect IPv6 routes:

```
ip -6 route show
```

# **10. VLAN — Virtual Local Area Network**

A VLAN divides a physical switched network into multiple logical Layer 2 networks.

It allows administrators to separate traffic without requiring physically independent switch infrastructures for every group.

VLANs are standardized through IEEE 802.1Q.

## **10.1 Why VLANs are necessary**

Consider an organization with:

- Administration.
- Development.
- Finance.
- Guest Wi-Fi.
- Payment terminals.
- Servers.
- Network management.

Without segmentation, these systems might share the same broadcast domain.

This creates operational and security challenges.

VLANs allow logical separation.

## **10.2 VLAN architecture**

[Designing Security Into the SOHO Network: Architecture Over Afterthought | CloudTechEngine](https://images.openai.com/static-rsc-4/xkZdBN46qrMgqRTqy9mCg1FJIIJP5p8FUgdPMYD5Vs0slUSiETK09FJ2bSseoz1ZzMZ2Rss37g_q0BypkvS2I6vHQGglRYFyDLifEqUq5cfSsqEnp-CcabxM-z93ryHR8dEAop8ki2gmxrN2gwkW_shBg5IAZkQLtcNVIX_D9kA?purpose=inline)

[cloudtechengine.com](https://www.cloudtechengine.com/blog/soho-network-security?utm_source=chatgpt.com)

Conceptually:

```
                  +----------------+
                  | Managed Switch |
                  +-------+--------+
                          |
       +------------------+------------------+
       |                  |                  |
       v                  v                  v
    VLAN 10            VLAN 20            VLAN 30
   Finance             Dev                 Guest
       |                  |                  |
    +--+--+            +--+--+            +--+--+
    |     |            |     |            |     |
   PC1   PC2          PC3   PC4          AP1   AP2
```

Devices in different VLANs belong to different Layer 2 broadcast domains.

Communication between VLANs requires Layer 3 routing.

## **10.3 VLAN identifiers**

IEEE 802.1Q uses a 12-bit VLAN Identifier field.

\\[ 2^{12}=4096 \\]

The field represents values from 0 to 4095.

However:

- VLAN 0 is reserved for priority-tagged frames.
- VLAN 4095 is reserved.
- VLAN IDs 1 through 4094 are available for VLAN identification, subject to implementation and configuration constraints.

Some vendors also reserve certain VLAN IDs for internal purposes.

## **10.4 IEEE 802.1Q tagging**

An 802.1Q tag is inserted into the Ethernet frame between the Source MAC address and the EtherType/Length field.

Untagged frame:

```
+----------------------+
| Destination MAC      |
+----------------------+
| Source MAC           |
+----------------------+
| EtherType            |
+----------------------+
| Payload              |
+----------------------+
| FCS                  |
+----------------------+
```

Tagged frame:

```
+----------------------+
| Destination MAC      |
+----------------------+
| Source MAC           |
+----------------------+
| TPID                 | 2 bytes
+----------------------+
| TCI                  | 2 bytes
+----------------------+
| EtherType            |
+----------------------+
| Payload              |
+----------------------+
| FCS                  |
+----------------------+
```

The tag contains:

- Priority Code Point (PCP): 3 bits.
- Drop Eligible Indicator (DEI): 1 bit.
- VLAN Identifier (VID): 12 bits.

The common TPID value is `0x8100`.

## **10.5 VLAN priority**

The PCP field provides Layer 2 priority information.

It supports traffic differentiation and Quality of Service mechanisms.

| PCP | Common interpretation |
| --- | --------------------- |
| 0   | Best effort           |
| 1   | Background            |
| 2   | Excellent effort      |
| 3   | Critical applications |
| 4   | Video                 |
| 5   | Voice                 |
| 6   | Internetwork control  |
| 7   | Network control       |

These are commonly associated priority mappings; actual deployment policy may vary.

# **11. Access Ports and Trunk Ports**

Switch ports are commonly configured to support different VLAN membership models.

## **11.1 Access port**

An access port is typically associated with one VLAN for ordinary endpoint traffic.

Example:

```
+------------------+
| Laptop           |
+------------------+
         |
         | Untagged Ethernet
         |
+------------------+
| Switch Port 1    |
| Access VLAN 10   |
+------------------+
```

The switch associates untagged ingress traffic with the configured access VLAN.

Frames transmitted toward the endpoint are commonly untagged.

## **11.2 Trunk port**

A trunk port carries traffic belonging to multiple VLANs.

It commonly uses 802.1Q tags to identify VLAN membership.

Example:

```
+------------------+
| Switch A         |
+------------------+
         |
         | 802.1Q Trunk
         |
+------------------+
| Switch B         |
+------------------+

VLAN 10
VLAN 20
VLAN 30
```

## **11.3 Access versus trunk**

| Property                | Access port                  | Trunk port             |
| ----------------------- | ---------------------------- | ---------------------- |
| Typical VLAN membership | One data VLAN                | Multiple VLANs         |
| Frame tagging           | Usually untagged at endpoint | Usually tagged         |
| Common connection       | Host or endpoint             | Switch, router, server |
| Broadcast domain        | Assigned VLAN                | Carries several VLANs  |

The exact behavior depends on switch configuration and vendor implementation.

## **11.4 Native VLAN**

A native VLAN is a VLAN whose traffic is carried untagged on an IEEE 802.1Q trunk under conventional configuration.

Native VLAN mismatches can cause traffic classification errors and security problems.

Good practice:

- Configure the same native VLAN at both ends.
- Avoid using the default VLAN for ordinary user traffic.
- Explicitly restrict allowed VLANs.
- Use tagged-only configurations where supported and appropriate.
- Monitor for unexpected untagged frames.

# **12. Inter-VLAN Routing**

Devices in different VLANs cannot communicate directly through ordinary Layer 2 switching.

They require Layer 3 routing.

## **12.1 Router-on-a-stick**

One method uses a router with a trunk connection to a switch.

The router creates logical subinterfaces for different VLANs.

```
                  +---------+
                  | Router  |
                  |         |
                  | VLAN 10 |
                  | VLAN 20 |
                  +----+----+
                       |
                       | Trunk
                       |
                  +----+----+
                  | Switch  |
                  +----+----+
                   /       \
                  /         \
                 v           v
             VLAN 10      VLAN 20
               Host A      Host B
```

Each router subinterface is associated with a VLAN.

## **12.2 Layer 3 switch**

A Layer 3 switch can provide routing between VLANs using switched virtual interfaces (SVIs).

Example:

```
+--------------------------------+
| Layer 3 Switch                 |
|                                |
| VLAN 10 SVI: 192.168.10.1      |
| VLAN 20 SVI: 192.168.20.1      |
| VLAN 30 SVI: 192.168.30.1      |
+--------------------------------+
       |          |          |
       v          v          v
    VLAN 10    VLAN 20    VLAN 30
```

The SVI provides the logical Layer 3 interface and often serves as the default gateway for devices in that VLAN.

## **12.3 Routing policy and security**

Inter-VLAN routing should not automatically mean unrestricted access.

For example:

| Source VLAN | Destination VLAN    | Example policy                        |
| ----------- | ------------------- | ------------------------------------- |
| Finance     | Finance             | Allow necessary communication         |
| Guest       | Internal servers    | Deny                                  |
| POS         | Payment gateway     | Allow approved destinations and ports |
| Development | Production database | Restrict                              |
| Management  | Network devices     | Allow authorized administration       |

A VLAN provides segmentation, but it is not a complete security boundary by itself.

Effective security also requires routing policy, firewalls, identity controls, endpoint security, and monitoring.

# **13. Spanning Tree Protocol**

Layer 2 Ethernet networks can contain redundant paths.

Redundancy improves availability, but it can create switching loops.

## **13.1 Why switching loops are dangerous**

Ethernet broadcast frames do not have a Layer 2 TTL field.

If a broadcast frame enters a loop, it may circulate indefinitely.

Potential consequences include:

- Broadcast storms.
- Duplicate frame delivery.
- MAC address table instability.
- Network congestion.
- Widespread connectivity failure.

Example:

```
          +---------+
          | Switch A|
          +----+----+
              / \
             /   \
            /     \
           v       v
      +------+   +------+
      |  B   |---|  C   |
      +------+   +------+
```

This topology contains a Layer 2 loop.

## **13.2 Spanning Tree Protocol**

Spanning Tree Protocol prevents Layer 2 forwarding loops by selecting a loop-free logical topology.

It identifies a root bridge and determines which ports should forward or block traffic.

The original STP is specified in IEEE 802.1D.

Modern networks commonly use Rapid Spanning Tree Protocol (RSTP), standardized through IEEE 802.1w and incorporated into later bridging standards.

## **13.3 Basic STP concepts**

**Root Bridge:** The central reference switch selected by the spanning-tree algorithm.

**Root Port:** The port on a non-root bridge that provides the best path toward the root bridge.

**Designated Port:** The port selected to forward traffic for a given LAN segment.

**Alternate Port:** A backup path that is not forwarding under the current topology.

## **13.4 Root bridge election**

The root bridge is selected based on the Bridge ID.

A simplified Bridge ID consists of:

- Bridge priority.
- MAC address.

The bridge with the lowest Bridge ID wins the election.

## **13.5 STP topology example**

```
              Root Bridge
               Switch A
               /      \
              /        \
             v          v
         Switch B ---- Switch C
              \          /
               \        /
                \------/

One redundant path is blocked
to prevent a forwarding loop.
```

The physical topology remains redundant, but the active forwarding topology is loop-free.

## **13.6 RSTP improvements**

RSTP improves convergence compared with traditional STP.

It introduces more efficient port roles and state transitions.

Important port roles include:

- Root.
- Designated.
- Alternate.
- Backup.

RSTP is widely used in enterprise networks.

## **13.7 STP operational protections**

Common protections include:

- BPDU Guard.
- Root Guard.
- Loop Guard.
- BPDU filtering, used with caution.
- PortFast or equivalent edge-port behavior.

These mechanisms reduce the risk of accidental topology changes and loops.

For example, BPDU Guard can disable an edge port if it unexpectedly receives a Bridge Protocol Data Unit.

# **14. Link Aggregation and LACP**

Link aggregation combines multiple physical Ethernet links into one logical link.

It improves:

- Aggregate bandwidth.
- Redundancy.
- Link utilization.
- Resilience against individual link failure.

## **14.1 Basic architecture**

```
       +--------------------+
       | Switch A           |
       +--------------------+
          ||          ||
          ||          ||
          ||          ||
          ||          ||
       +--------------------+
       | Switch B           |
       +--------------------+
```

The links operate as one logical aggregation group.

## **14.2 Link Aggregation Control Protocol**

LACP is standardized in IEEE 802.1AX.

It negotiates and maintains link aggregation between compatible devices.

LACP helps identify:

- Compatible links.
- Aggregation membership.
- Link state.
- Aggregation parameters.

## **14.3 Bandwidth considerations**

Suppose two 1 Gbps links are aggregated.

The total theoretical aggregate capacity is:

\\[ 2 \times 1\text{ Gbps}=2\text{ Gbps} \\]

However, a single traffic flow will not necessarily use both links simultaneously.

Most implementations use hashing based on fields such as:

- Source MAC.
- Destination MAC.
- Source IP.
- Destination IP.
- TCP or UDP ports.

This distributes different flows across physical links.

## **14.4 Failure handling**

If one member link fails:

- The aggregation group can remain operational.
- Traffic can be redistributed across remaining links.
- Available aggregate capacity decreases.

Link aggregation is not a substitute for end-to-end high availability.

# **15. Ethernet Security Engineering**

Layer 2 networks have security risks that must be considered in enterprise and industrial environments.

## **15.1 MAC flooding**

An attacker may attempt to overwhelm a switch's MAC address table with large numbers of source MAC addresses.

Depending on switch behavior, this can cause unknown-unicast flooding and expose traffic to additional ports.

Mitigations:

- Port security.
- MAC learning limits.
- Monitoring.
- Network access control.
- Physical access restrictions.

## **15.2 ARP spoofing**

False ARP information may redirect traffic.

Mitigations:

- Dynamic ARP Inspection.
- DHCP snooping.
- Segmentation.
- Endpoint security.
- Encryption.

## **15.3 VLAN hopping**

VLAN hopping refers to techniques that attempt to access traffic in a VLAN beyond the attacker's intended network segment.

Potential causes include:

- Incorrect trunk configuration.
- Unnecessary trunk negotiation.
- Native VLAN mismatches.
- Improper port assignments.

Mitigations:

- Explicitly configure access ports.
- Disable unnecessary dynamic trunk negotiation.
- Restrict allowed VLANs.
- Use a dedicated unused native VLAN where supported.
- Avoid connecting untrusted endpoints to trunk ports.

## **15.4 STP manipulation**

Malicious or misconfigured devices may send unexpected BPDUs and influence spanning-tree topology.

Mitigations include:

- BPDU Guard.
- Root Guard.
- Appropriate edge-port configuration.
- Monitoring.
- Restricting access to switching infrastructure.

## **15.5 DHCP-related attacks**

Rogue DHCP servers can distribute incorrect network configuration.

DHCP snooping helps distinguish trusted DHCP server-facing ports from untrusted client-facing ports.

It can also provide binding information for other security controls.

## **15.6 802.1X Network Access Control**

IEEE 802.1X provides port-based network access control.

It can require authentication before allowing normal network access.

A simplified architecture:

```
+------------------+
| Supplicant       |
| Laptop / POS     |
+--------+---------+
         |
         |
+--------v---------+
| Authenticator    |
| Ethernet Switch  |
+--------+---------+
         |
         |
+--------v---------+
| Authentication   |
| Server           |
| RADIUS           |
+------------------+
```

This is especially useful in enterprise environments where devices should not automatically receive unrestricted network access.

# **16. Linux Networking: Practical Commands**

Linux provides tools for inspecting Ethernet interfaces, addresses, neighbor entries, and link state.

## **16.1 Interface information**

```
ip link show
```

Example:

```
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP>
    mtu 1500
    state UP
    link/ether 00:11:22:33:44:55
```

This provides:

- Interface name.
- Operational flags.
- MTU.
- Link state.
- MAC address.

## **16.2 Change interface state**

```
sudo ip link set eth0 down
```

```
sudo ip link set eth0 up
```

These commands interrupt connectivity on the affected interface.

Do not execute them remotely on a production interface unless you have a safe recovery path.

## **16.3 Inspect MAC addresses**

```
ip link show eth0
```

Or:

```
cat /sys/class/net/eth0/address
```

## **16.4 Inspect neighbor tables**

```
ip neigh show
```

## **16.5 Inspect Ethernet statistics**

```
ip -s link show eth0
```

Look for:

- RX errors.
- TX errors.
- Dropped packets.
- Overruns.
- Carrier problems.

For driver-specific details:

```
sudo ethtool eth0
```

Inspect driver statistics:

```
sudo ethtool -S eth0
```

## **16.6 Inspect VLAN interfaces**

```
ip -d link show
```

This can reveal VLAN interfaces and their configuration.

## **16.7 Packet capture**

Capture ARP:

```
sudo tcpdump -i eth0 arp
```

Capture VLAN-tagged traffic:

```
sudo tcpdump -i eth0 -e vlan
```

Capture Ethernet frames with link-layer addresses:

```
sudo tcpdump -i eth0 -e
```

Note that hardware VLAN offloading can affect how tags appear in packet captures. Some tags may be handled by the NIC or driver rather than presented exactly as they appeared on the wire.

# **17. Switch Configuration: Conceptual Examples**

Switch command syntax differs between vendors.

The following examples use Cisco IOS-style syntax to illustrate the concepts.

They are not universal commands.

## **17.1 Create VLANs**

```
configure terminal

vlan 10
 name FINANCE

vlan 20
 name DEVELOPMENT

vlan 30
 name POS

vlan 40
 name GUEST

end
```

## **17.2 Configure an access port**

```
configure terminal

interface gigabitEthernet 0/1
 switchport mode access
 switchport access vlan 30
 spanning-tree portfast

end
```

The port is assigned to VLAN 30.

PortFast is intended for appropriate edge ports, not ordinary switch-to-switch links.

## **17.3 Configure a trunk port**

```
configure terminal

interface gigabitEthernet 0/24
 switchport mode trunk
 switchport trunk allowed vlan 10,20,30,40

end
```

This permits the specified VLANs across the trunk.

Exact configuration requirements vary by switch model and software version.

## **17.4 Verify VLAN configuration**

```
show vlan brief
```

## **17.5 Verify trunk configuration**

```
show interfaces trunk
```

## **17.6 Verify MAC address table**

```
show mac address-table
```

## **17.7 Verify spanning tree**

```
show spanning-tree
```

The objective is to understand what the switch is doing, not merely memorize commands.

# **18. Integrated Enterprise Network Design**

Consider an organization with:

- Finance department.
- Development department.
- Payment terminals.
- Servers.
- Guest wireless network.
- Network administration.

A possible segmentation plan:

| VLAN | Name        | Subnet            | Purpose                    |
| ---- | ----------- | ----------------- | -------------------------- |
| 10   | Finance     | `192.168.10.0/24` | Finance workstations       |
| 20   | Development | `192.168.20.0/24` | Development workstations   |
| 30   | POS         | `192.168.30.0/24` | Payment terminals          |
| 40   | Servers     | `192.168.40.0/24` | Application infrastructure |
| 50   | Guest       | `192.168.50.0/24` | Guest devices              |
| 99   | Management  | `192.168.99.0/24` | Network administration     |

## **18.1 Architecture**

```
                       INTERNET
                          |
                          |
                   +------+------+
                   | Firewall    |
                   | / Router    |
                   +------+------+
                          |
                          |
                   +------+------+
                   | Layer 3     |
                   | Switch      |
                   +------+------+
                          |
        +-----------------+------------------+
        |                 |                  |
        v                 v                  v
    VLAN 10            VLAN 20            VLAN 30
    Finance            Development        POS
        |                 |                  |
        +-----------------+------------------+
                          |
                          |
                       VLAN 40
                        Servers

                  VLAN 50: Guest
                  VLAN 99: Management
```

## **18.2 Security policy**

An example of a restrictive policy:

- Finance can access approved business applications.
- Development can access development infrastructure.
- POS devices can access only approved payment services and management endpoints.
- Guest devices receive Internet-only access.
- Management interfaces are accessible only from authorized administration systems.
- Servers accept only necessary application traffic.

The POS VLAN should not have unrestricted access to finance or development systems.

## **18.3 Why this design matters**

Segmentation improves:

- Broadcast containment.
- Operational organization.
- Security policy enforcement.
- Fault isolation.
- Monitoring.
- Network administration.

However, VLANs alone do not encrypt traffic or authenticate devices.

They should be combined with stronger network security controls.

# **19. Engineering Case Study: POS Terminal Ethernet Connectivity**

Consider a payment terminal connected to a managed switch.

The terminal must communicate with a payment gateway.

Its configuration:

```
Terminal IP:       192.168.30.25
Subnet:            255.255.255.0
Gateway:           192.168.30.1
VLAN:              30
Gateway Service:   203.0.113.50:443
```

## **19.1 Local network communication**

The terminal needs to communicate with its default gateway.

It first determines that `192.168.30.1` belongs to its local subnet.

It resolves the gateway's MAC address using ARP.

It constructs an Ethernet frame addressed to the gateway.

## **19.2 Remote gateway communication**

The terminal sends an IP packet addressed to:

```
203.0.113.50
```

The Ethernet destination MAC is the local gateway's MAC.

The router receives the frame, removes the local Ethernet encapsulation, processes the IP packet, and forwards it according to its routing and security policy.

## **19.3 Layer 2 failure example**

Suppose the switch port is mistakenly configured for VLAN 20 instead of VLAN 30.

The terminal may receive no appropriate network connectivity or may be placed in an unintended network.

A systematic investigation:

1. Check physical link state.
2. Inspect switch port VLAN.
3. Verify VLAN 30 exists.
4. Verify the uplink carries VLAN 30.
5. Inspect MAC address learning.
6. Check ARP resolution.
7. Verify IP configuration.
8. Test gateway connectivity.
9. Inspect routing and firewall policy.
10. Test the application connection.

## **19.4 Production engineering considerations**

For payment-terminal networks, consider:

- Dedicated VLANs.
- Restricted egress.
- Secure device identity.
- Network admission controls.
- Monitoring for rogue devices.
- Controlled switch administration.
- DHCP reservation or carefully managed static addressing.
- Time synchronization.
- Redundant network paths where appropriate.
- Clear incident logs and transaction correlation.

A successful Ethernet link does not prove that the payment application is operational. Each layer must be validated independently.

# **20. Practical Laboratory Exercises**

## **Lab 1 — Inspect MAC addresses**

Run:

```
ip link show
```

Tasks:

1. Identify all interfaces.
2. Record each MAC address.
3. Identify which interfaces are physical and which are virtual.
4. Explain the meaning of locally administered addresses.
5. Compare MAC addresses across interfaces.

## **Lab 2 — Observe ARP**

Start a packet capture:

```
sudo tcpdump -i eth0 -e -n arp
```

Then generate local network traffic:

```
ping -c 3 192.168.10.1
```

Tasks:

1. Observe ARP requests.
2. Observe ARP replies.
3. Identify sender and target IP addresses.
4. Identify sender and target MAC addresses.
5. Inspect the neighbor table.

## **Lab 3 — Inspect switch learning**

On a managed switch, inspect:

```
show mac address-table
```

Tasks:

1. Identify learned MAC addresses.
2. Identify the VLAN associated with each entry.
3. Identify the switch port.
4. Generate traffic between two hosts.
5. Observe how the table changes.

## **Lab 4 — Build a VLAN topology**

Using a managed switch or a network simulator:

Create:

- VLAN 10: Finance.
- VLAN 20: Development.
- VLAN 30: POS.

Assign separate access ports.

Tasks:

1. Create VLANs.
2. Assign ports.
3. Configure a trunk.
4. Verify VLAN membership.
5. Test communication within each VLAN.
6. Observe that direct communication between VLANs requires routing.

## **Lab 5 — Inter-VLAN routing**

Configure a Layer 3 switch or router-on-a-stick topology.

Tasks:

1. Configure an SVI or router subinterface for each VLAN.
2. Assign default gateways.
3. Test connectivity between VLANs.
4. Apply restrictive access-control rules.
5. Verify permitted and denied traffic.

## **Lab 6 — Study spanning tree**

Using a network simulator:

1. Create three interconnected switches.
2. Add a redundant link.
3. Enable STP or RSTP.
4. Inspect root bridge election.
5. Identify blocked or alternate ports.
6. Remove an active link.
7. Observe topology reconvergence.

## **Lab 7 — Ethernet frame inspection**

Capture packets in Wireshark.

Identify:

- Destination MAC.
- Source MAC.
- EtherType.
- VLAN tag, if present.
- IPv4 or IPv6 header.
- TCP or UDP header.
- Application data.

Explain the complete encapsulation process.

Use only networks and devices you own or are authorized to administer.

# **21. Advanced Engineering Considerations**

## **21.1 Ethernet flow control**

IEEE 802.3x defines link-level pause mechanisms for full-duplex Ethernet.

A device can send a PAUSE frame to request that its link partner temporarily stop transmitting certain traffic.

Flow control can help manage congestion in some environments, but it can also propagate congestion and affect latency.

It should be deployed according to the network's traffic characteristics and design requirements.

## **21.2 Energy Efficient Ethernet**

IEEE 802.3az defines Energy Efficient Ethernet.

It allows compatible devices to reduce power consumption during periods of low link activity.

This can be useful in enterprise and embedded environments where many network interfaces operate continuously.

## **21.3 Power over Ethernet**

Power over Ethernet (PoE) allows compatible Ethernet cabling to carry both data and electrical power.

IEEE standards include:

- IEEE 802.3af.
- IEEE 802.3at.
- IEEE 802.3bt.

Common applications:

- Wireless access points.
- IP cameras.
- VoIP phones.
- Industrial devices.
- IoT equipment.

PoE design must account for power sourcing equipment, powered-device requirements, cable limitations, and power budgets.

## **21.4 Industrial Ethernet**

Industrial networking uses Ethernet technologies in environments with demanding reliability, timing, and operational requirements.

Examples include:

- PROFINET.
- EtherNet/IP.
- EtherCAT.
- Modbus TCP.
- Time-Sensitive Networking (TSN).

Some industrial Ethernet systems use specialized scheduling, synchronization, redundancy, and real-time mechanisms.

## **21.5 Time-Sensitive Networking**

IEEE TSN standards extend Ethernet capabilities for deterministic or bounded-latency communication.

Important mechanisms include:

- Time synchronization.
- Scheduled traffic.
- Traffic shaping.
- Frame preemption.
- Stream reservation.
- Redundant transmission.

TSN is relevant to:

- Industrial automation.
- Automotive networks.
- Robotics.
- Audio/video transport.
- Cyber-physical systems.

# **22. Chapter Knowledge Assessment**

1. What is Ethernet, and which IEEE standards family defines it?
2. Why does Ethernet span both the physical and data-link layers?
3. What is the difference between a MAC controller and a PHY?
4. Describe the Ethernet II frame structure.
5. What is the purpose of EtherType?
6. What is the purpose of the FCS?
7. Explain the I/G and U/L bits in a MAC address.
8. What is the difference between unicast, multicast, and broadcast?
9. How does a switch learn MAC addresses?
10. What is the difference between store-and-forward and cut-through switching?
11. What is a broadcast domain?
12. What problem does ARP solve?
13. Why does a host ARP for its gateway when communicating with a remote destination?
14. Why does IPv6 use Neighbor Discovery instead of ARP?
15. What is the purpose of VLANs?
16. Explain IEEE 802.1Q tagging.
17. What is the difference between access and trunk ports?
18. What is a native VLAN?
19. Why is inter-VLAN routing necessary?
20. What problems does STP solve?
21. How does RSTP improve upon traditional STP?
22. What is LACP?
23. What is MAC flooding?
24. How does Dynamic ARP Inspection work conceptually?
25. Why are VLANs not a complete security boundary?
26. What does IEEE 802.1X provide?
27. How would you investigate a POS terminal assigned to the wrong VLAN?
28. What is the difference between Ethernet link aggregation and a single faster physical link?
29. What is Power over Ethernet?
30. Why is deterministic Ethernet important for industrial systems?

# **23. Chapter Competency Checklist**

**Ethernet fundamentals**

- Explain Ethernet architecture.
- Understand MAC and PHY responsibilities.
- Identify Ethernet physical media.
- Interpret Ethernet naming conventions.
- Understand Ethernet frame structure.

**MAC and switching**

- Explain MAC address structure.
- Distinguish unicast, multicast, and broadcast.
- Explain MAC address learning.
- Understand switch forwarding databases.
- Explain bridging and switching.
- Understand broadcast and collision domains.

**Address resolution**

- Explain ARP.
- Inspect ARP requests and replies.
- Understand ARP caching.
- Explain IPv6 Neighbor Discovery.
- Understand ARP spoofing and defensive mechanisms.

**VLAN engineering**

- Explain VLAN architecture.
- Understand 802.1Q tagging.
- Configure access ports.
- Configure trunk ports.
- Understand native VLAN behavior.
- Implement inter-VLAN routing.
- Design VLAN-based segmentation.

**Reliability and security**

- Explain STP and RSTP.
- Understand LACP.
- Explain MAC flooding and VLAN hopping.
- Understand 802.1X.
- Describe DHCP snooping and Dynamic ARP Inspection.
- Explain PoE and TSN fundamentals.

**Practical implementation**

- Inspect Ethernet interfaces using Linux.
- Inspect neighbor tables.
- Analyze Ethernet frames.
- Configure VLANs in a lab.
- Troubleshoot Layer 2 connectivity.
- Design a segmented enterprise LAN.

# **Volume IV — Networking Engineering Progress**

**Chapter 05 — Completed**

20.83% complete

# **5 / 24**

**Completed chapters**

1. Foundations and Intellectual Principles of Networking Engineering
2. Mathematical and Physical Foundations of Communication
3. Signals, Encoding, Bandwidth, and Transmission Media
4. OSI and TCP/IP Reference Models and Protocol Architecture
5. Ethernet, MAC, ARP, VLANs, Switching, and Bridging

**Next — Chapter 06: IPv4, IPv6, Subnetting, CIDR, and Address Management**

Upcoming focus:

1. Foundations of logical network addressing.
2. IPv4 architecture and address representation.
3. Binary, decimal, and hexadecimal conversion.
4. Network IDs, host IDs, and subnet masks.
5. Classful addressing and its historical limitations.
6. CIDR and variable-length subnet masking.
7. Subnet calculations and address planning.
8. Public, private, reserved, and special-purpose addresses.
9. DHCP and dynamic address allocation.
10. IPv6 architecture and address representation.
11. IPv6 unicast, multicast, and anycast.
12. SLAAC, DHCPv6, and IPv6 configuration.
13. IPv4/IPv6 coexistence and transition mechanisms.
14. Address management, IPAM, and enterprise planning.
15. Practical subnetting exercises and Linux implementation.