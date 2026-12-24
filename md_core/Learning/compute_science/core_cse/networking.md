# 12 · NETWORKING

## 12.1 Foundations and Core Concepts

A **computer network** is a collection of interconnected devices that exchange data and share resources through communication links and protocols.

**Computer networking** studies how information is encoded, transmitted, addressed, routed, controlled, secured, and delivered between systems.

### Primary Objectives

1. **Communication:** Exchange information between devices and applications.
2. **Resource Sharing:** Share storage, printers, services, and computing resources.
3. **Reliability:** Maintain communication despite failures and disruptions.
4. **Scalability:** Support growing numbers of devices and traffic.
5. **Interoperability:** Enable heterogeneous systems to communicate.
6. **Performance:** Optimize throughput, latency, jitter, and resource utilization.
7. **Security:** Protect data, identities, devices, and communication channels.
8. **Availability:** Maintain connectivity and service continuity.

### Basic Network Model

```text
+----------------+       Network       +----------------+
| Device A       | <-----------------> | Device B       |
|                |                     |                |
| Application    |                     | Application    |
| OS Network     |                     | OS Network     |
| Stack          |                     | Stack          |
| NIC            |                     | NIC            |
+----------------+                     +----------------+
        |                                      |
        +--------------- Links ----------------+
```

### Essential Networking Terms

| Term | Meaning |
| --- | --- |
| Node | Device participating in a network |
| Host | Network-connected system with an address |
| Link | Communication connection between nodes |
| Packet | Network-layer data unit |
| Frame | Link-layer data unit |
| Segment | Common TCP transport-layer data unit |
| Datagram | Common UDP or IP data unit |
| Protocol | Rules governing communication |
| Address | Identifier used to locate or identify an endpoint |
| Port | Transport-layer identifier for an application endpoint |
| Bandwidth | Maximum or nominal data-transfer capacity |
| Throughput | Actual rate of successful data transfer |
| Latency | Time taken for data to travel or an operation to complete |
| Jitter | Variation in packet delay |
| MTU | Maximum Transmission Unit of a link or interface |

### Network Communication

A simplified communication sequence:

```text
Application Data
      |
      v
Encapsulation
      |
      v
Transmission
      |
      v
Network Forwarding
      |
      v
Reception
      |
      v
Decapsulation
      |
      v
Application Data
```

### Network Performance Metrics

**Bandwidth:** The capacity of a communication channel, commonly expressed in bits per second.

**Throughput:** The amount of data actually transferred per unit time.

**Goodput:** Useful application payload delivered per unit time, excluding protocol overhead and retransmitted data.

**Latency:** Delay between relevant communication events.

**Round-Trip Time (RTT):** Time for a message to travel to a destination and for a response to return.

**Jitter:** Variation in packet delay, particularly important for real-time communication.

**Packet Loss:** Failure of packets to reach their intended destination.

### Bandwidth-Delay Product

The bandwidth-delay product estimates the amount of data that can be in transit on a link:

$$
BDP = Bandwidth \times RTT
$$

For a 100 Mbps connection with a 40 ms RTT:

$$
BDP = 100 \times 10^6 \times 0.04
$$

$$
BDP = 4 \times 10^6 \text{ bits}
$$

Approximately 500 KB of data can be in flight at full utilization.

**Recall:** Networking is not merely transferring bytes. It is the coordinated delivery of information through addressing, framing, routing, transport, and application protocols.

---

## 12.2 Network Types and Topologies

Networks can be classified by geographic scope, ownership, purpose, and physical or logical organization.

### Network Types by Scope

| Network | Full Form | Typical Scope |
| --- | --- | --- |
| PAN | Personal Area Network | Personal devices |
| LAN | Local Area Network | Home, office, building |
| WLAN | Wireless LAN | Wireless local network |
| CAN | Campus Area Network | Campus or organization |
| MAN | Metropolitan Area Network | City or metropolitan region |
| WAN | Wide Area Network | Large geographic regions |
| GAN | Global Area Network | Global connectivity |
| SAN | Storage Area Network | Dedicated storage connectivity |
| VPN | Virtual Private Network | Logical private connectivity over shared networks |

### Common Network Topologies

#### 1. Bus Topology

All devices share a common communication medium.

```text
[A]----[B]----[C]----[D]
       Shared Bus
```

Advantages:

- Simple structure.
- Low cabling requirements in historical implementations.

Disadvantages:

- Shared-medium contention.
- Backbone failure affects communication.
- Difficult fault isolation.

#### 2. Star Topology

Devices connect through a central switch or hub.

```text
       [A]
        |
[B]---[SW]---[C]
        |
       [D]
```

Advantages:

- Easy management.
- Simple fault isolation.
- Individual link failures are usually localized.

Disadvantages:

- Central device can become a failure point.
- Requires more cabling than a bus.

#### 3. Ring Topology

Devices form a logical or physical ring.

```text
[A]------[B]
 |        |
 |        |
[D]------[C]
```

Advantages:

- Predictable access in some ring protocols.
- Can support controlled transmission.

Disadvantages:

- Ring disruption may affect communication unless redundancy exists.
- Adding or removing devices may be complex.

#### 4. Mesh Topology

Devices have multiple interconnections.

```text
       [A]
      / | \
     /  |  \
   [B]--+--[C]
     \  |  /
      \ | /
       [D]
```

Advantages:

- Multiple communication paths.
- Better resilience.
- Supports redundant routing.

Disadvantages:

- Higher infrastructure cost.
- Complex configuration and management.

#### 5. Tree Topology

A hierarchical arrangement of interconnected network segments.

```text
           [Core]
          /      \
      [Dist A]  [Dist B]
       /   \      /   \
     [A]  [B]   [C]  [D]
```

Common in enterprise networks.

#### 6. Hybrid Topology

Combines multiple topologies according to operational requirements.

### Physical vs Logical Topology

- **Physical topology:** Actual arrangement of cables, devices, and interfaces.
- **Logical topology:** How data flows between devices.

A network can have a physical star topology while implementing a different logical forwarding behavior.

### Network Design Considerations

- Redundancy.
- Fault domains.
- Broadcast domains.
- Collision domains.
- Scalability.
- Cable and wireless infrastructure.
- Security segmentation.
- Traffic patterns.
- Operational complexity.

**Recall:** Topology describes how network components are interconnected; architecture determines how communication and control operate over those connections.

---

## 12.3 Network Architecture and Layered Models

Networking is divided into layers to manage complexity and establish interoperable interfaces.

Each layer provides services to the layer above and uses services from the layer below.

### Why Layering Matters

- Modularity.
- Interoperability.
- Independent protocol development.
- Easier troubleshooting.
- Standardized interfaces.
- Separation of responsibilities.

### OSI Reference Model

The Open Systems Interconnection model defines seven conceptual layers.

```text
+-----------------------------+
| 7. Application              |
+-----------------------------+
| 6. Presentation             |
+-----------------------------+
| 5. Session                  |
+-----------------------------+
| 4. Transport                |
+-----------------------------+
| 3. Network                  |
+-----------------------------+
| 2. Data Link                |
+-----------------------------+
| 1. Physical                 |
+-----------------------------+
```

| Layer | Name | Main Responsibility | Examples |
| ---: | --- | --- | --- |
| 7 | Application | Network services for applications | HTTP, DNS, SMTP |
| 6 | Presentation | Data representation, encoding, encryption | TLS-related presentation functions, formats |
| 5 | Session | Session establishment and coordination | Session-control concepts |
| 4 | Transport | End-to-end process communication | TCP, UDP, QUIC |
| 3 | Network | Logical addressing and routing | IPv4, IPv6, ICMP |
| 2 | Data Link | Local delivery and framing | Ethernet, Wi-Fi MAC |
| 1 | Physical | Signal transmission | Copper, fiber, radio |

The OSI model is a conceptual reference. Real protocol implementations do not always map neatly to individual OSI layers.

### TCP/IP Model

The TCP/IP model describes the architecture used by the Internet.

A common four-layer representation:

```text
+-----------------------------+
| Application                 |
| HTTP, DNS, SMTP, SSH        |
+-----------------------------+
| Transport                   |
| TCP, UDP                    |
+-----------------------------+
| Internet                    |
| IP, ICMP                    |
+-----------------------------+
| Network Access / Link       |
| Ethernet, Wi-Fi             |
+-----------------------------+
```

Some presentations split the network-access layer into data-link and physical layers, producing a five-layer teaching model.

### OSI vs TCP/IP

| OSI | TCP/IP |
| --- | --- |
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link | Link / Network Access |
| Physical | Link / Network Access |

### Encapsulation

Each layer adds its own control information before passing data downward.

```text
Application:
+----------------------+
| Application Data     |
+----------------------+

Transport:
+-----------+----------+
| TCP Header| Data     |
+-----------+----------+

Network:
+-----------+-----------+----------+
| IP Header | TCP Header| Data     |
+-----------+-----------+----------+

Data Link:
+-----------+-----------+-----------+----------+---------+
| Ethernet  | IP Header | TCP Header| Data     | FCS     |
| Header    |           |           |          |         |
+-----------+-----------+-----------+----------+---------+
```

At the receiver, the headers are processed and removed in reverse order.

### Protocol Data Units

| Layer | Common PDU |
| --- | --- |
| Application | Message / Data |
| Transport | Segment (TCP), Datagram (UDP) |
| Network | Packet / IP Datagram |
| Data Link | Frame |
| Physical | Bits / Symbols |

### Control and Data Planes

Modern network architecture often separates:

- **Data plane:** Forwards packets through network devices.
- **Control plane:** Determines forwarding behavior and routing information.
- **Management plane:** Configures, monitors, and administers the network.

Software-Defined Networking (SDN) makes this separation more explicit.

**Recall:** Layered networking allows independent components to communicate through standardized interfaces, while encapsulation carries control information across the stack.

---

## 12.4 Physical Layer and Transmission Media

The physical layer concerns the transmission of signals through a physical medium.

### Main Responsibilities

- Signal representation.
- Bit transmission.
- Electrical and optical characteristics.
- Radio frequency communication.
- Connector and cable characteristics.
- Data rates.
- Physical link establishment.

### Transmission Media

#### 1. Twisted-Pair Copper

Common Ethernet medium.

Types:

- UTP: Unshielded Twisted Pair.
- STP: Shielded Twisted Pair.

Examples:

- Cat5e.
- Cat6.
- Cat6A.
- Cat8.

Characteristics:

- Low cost.
- Easy installation.
- Susceptible to electromagnetic interference depending on construction and environment.
- Limited transmission distance compared with many fiber systems.

#### 2. Coaxial Cable

Contains a central conductor, dielectric insulation, shielding, and an outer jacket.

Applications:

- Cable television.
- Broadband access.
- RF systems.
- Legacy Ethernet.

#### 3. Optical Fiber

Transmits information using light.

Types:

| Type | Characteristics |
| --- | --- |
| Single-mode fiber | Long-distance, narrow optical path |
| Multimode fiber | Multiple propagation modes, commonly shorter links |

Advantages:

- High capacity.
- Long-distance transmission.
- Immunity to electromagnetic interference.
- Electrical isolation.

Limitations:

- More specialized installation and termination.
- Optical transceiver requirements.
- Fiber handling and bend-radius considerations.

#### 4. Wireless Media

Uses electromagnetic waves for communication.

Examples:

- Wi-Fi.
- Bluetooth.
- Cellular networks.
- Satellite communication.
- Microwave links.
- NFC.

### Signal Concepts

**Amplitude:** Signal magnitude.

**Frequency:** Number of cycles per second, measured in hertz.

**Phase:** Position of a periodic signal within its cycle.

**Wavelength:** Physical distance occupied by one complete wave cycle.

$$
\lambda = \frac{v}{f}
$$

Where:

- $(\lambda)$: Wavelength.
- $(v)$: Propagation velocity.
- $(f)$: Frequency.

### Analog and Digital Signals

- Analog signals vary continuously.
- Digital signals represent information using discrete symbols or levels.

Physical transmission can use analog waveforms to represent digital data.

### Modulation

Modulation changes a carrier signal to encode information.

Common techniques:

- Amplitude Shift Keying (ASK).
- Frequency Shift Keying (FSK).
- Phase Shift Keying (PSK).
- Quadrature Amplitude Modulation (QAM).
- Orthogonal Frequency-Division Multiplexing (OFDM).

### Multiplexing

Multiplexing combines multiple logical signals over a shared medium.

| Technique | Principle |
| --- | --- |
| TDM | Time Division Multiplexing |
| FDM | Frequency Division Multiplexing |
| WDM | Wavelength Division Multiplexing |
| CDM | Code Division Multiplexing |
| OFDM | Orthogonal Frequency-Division Multiplexing |

### Transmission Impairments

- Attenuation.
- Noise.
- Interference.
- Distortion.
- Crosstalk.
- Multipath fading.
- Dispersion in optical fiber.

### Shannon Capacity

The Shannon-Hartley theorem gives the theoretical capacity of an idealized channel with additive white Gaussian noise:

$$
C = B\log_2(1 + S/N)
$$

Where:

- $(C)$: Channel capacity in bits per second.
- $(B)$: Bandwidth in hertz.
- $(S/N)$: Signal-to-noise ratio as a linear power ratio.

The theoretical capacity is not necessarily achievable in a real implementation.

**Recall:** The physical layer determines how bits become electrical, optical, or radio signals and how those signals travel through a medium.

---

## 12.5 Data Link Layer and Ethernet

The data-link layer provides communication between directly connected nodes over a link.

### Main Responsibilities

- Framing.
- Local addressing.
- Media access control.
- Error detection.
- Link-level flow control in some technologies.
- Link establishment and monitoring.

### MAC Address

A Media Access Control address identifies a network interface at the link layer.

Traditional Ethernet MAC addresses are 48 bits.

Example:

```text
00:1A:2B:3C:4D:5E
```

MAC addresses are commonly represented as six hexadecimal octets.

### Ethernet Frame

A simplified Ethernet frame:

```text
+----------+----------+----------+----------+------+
| Preamble | Dest MAC | Src MAC  | Type/Len | Data |
+----------+----------+----------+----------+------+
| FCS      |
+----------+
```

Common Ethernet fields include:

- Destination MAC.
- Source MAC.
- EtherType or length.
- Payload.
- Frame Check Sequence (FCS).

The preamble and Start Frame Delimiter are transmitted before the frame fields.

### Ethernet

Ethernet is standardized primarily through IEEE 802.3.

Common Ethernet speeds:

- 10 Mbps.
- 100 Mbps.
- 1 Gbps.
- 2.5 Gbps.
- 5 Gbps.
- 10 Gbps.
- 25 Gbps and above.

Actual supported speeds depend on the PHY, medium, transceiver, and equipment.

### Ethernet Switching

An Ethernet switch forwards frames using a MAC address table.

```text
          +----------+
          | Switch   |
          +----------+
          /    |    \
         /     |     \
       [A]    [B]    [C]
```

The switch learns source MAC addresses and associates them with ingress ports.

### MAC Address Table

| MAC Address | Switch Port |
| --- | --- |
| AA:AA:AA:AA:AA:AA | 1 |
| BB:BB:BB:BB:BB:BB | 2 |
| CC:CC:CC:CC:CC:CC | 3 |

When a destination MAC is unknown, an Ethernet switch generally floods the frame within the relevant VLAN, except through the ingress port.

### Collision Domains and Broadcast Domains

- **Collision domain:** A network segment in which simultaneous transmissions could collide under shared-medium operation.
- **Broadcast domain:** A set of devices that receive a particular link-layer broadcast.

Modern full-duplex switched Ethernet eliminates traditional Ethernet collision behavior on individual links.

Routers and VLAN boundaries separate broadcast domains.

### ARP

Address Resolution Protocol maps an IPv4 address to a link-layer address on a local network.

Simplified sequence:

```text
Host A wants to reach 192.168.1.20
             |
             v
     ARP Request (Broadcast)
             |
             v
       Local Network
             |
             v
Host B owns 192.168.1.20
             |
             v
       ARP Reply (Unicast)
             |
             v
Host A caches the mapping
```

ARP is an IPv4-specific local-link resolution mechanism. IPv6 uses Neighbor Discovery Protocol (NDP).

### VLAN

A Virtual LAN logically divides a switched network into separate Layer 2 broadcast domains.

IEEE 802.1Q defines VLAN tagging.

```text
             +----------------+
             | Managed Switch |
             +----------------+
              /              \
       VLAN 10                VLAN 20
       /    \                 /    \
     [A]    [B]             [C]    [D]
```

VLAN benefits:

- Segmentation.
- Broadcast containment.
- Administrative organization.
- Security boundary support when combined with appropriate controls.

A VLAN alone is not a complete security boundary.

### Trunk and Access Ports

- **Access port:** Commonly carries traffic for one assigned VLAN.
- **Trunk port:** Carries traffic for multiple VLANs, commonly using 802.1Q tags.

### Spanning Tree Protocol

STP prevents Layer 2 switching loops by creating a loop-free logical topology.

Variants include:

- STP.
- RSTP.
- MSTP.

### Link Aggregation

Link aggregation combines multiple physical links into a logical connection.

IEEE 802.1AX defines Link Aggregation.

Benefits:

- Increased aggregate capacity.
- Link redundancy.
- Improved resilience.

**Recall:** Ethernet handles local-link framing and delivery; switches use MAC learning, VLANs, and loop-prevention mechanisms to organize Layer 2 networks.

---

## 12.6 Network Layer and IP Addressing

The network layer provides logical addressing and packet forwarding across interconnected networks.

The Internet Protocol (IP) is the fundamental network-layer protocol of the Internet.

### Main Responsibilities

- Logical addressing.
- Packet forwarding.
- Routing.
- Fragmentation behavior.
- Hop-limit management.
- Best-effort packet delivery.

IP does not guarantee:

- Delivery.
- Ordering.
- Duplicate suppression.
- End-to-end reliability.

These properties may be provided by higher-layer protocols or applications.

### IPv4

IPv4 uses 32-bit addresses.

Example:

```text
192.168.1.10
```

An IPv4 address is conventionally represented as four decimal octets.

### IPv4 Address Structure

An address is interpreted using a prefix length.

Example:

```text
192.168.1.10/24
```

- Network prefix: First 24 bits.
- Host portion: Remaining 8 bits.

### IPv4 Address Classes

Historically, IPv4 used classful addressing:

| Class | First Octet Range | Historical Use |
| --- | ---: | --- |
| A | 1–126 | Large networks |
| B | 128–191 | Medium networks |
| C | 192–223 | Small networks |
| D | 224–239 | Multicast |
| E | 240–255 | Experimental/reserved |

Classful addressing is obsolete for modern routing and allocation. Classless Inter-Domain Routing (CIDR) is used instead.

### Private IPv4 Address Ranges

Defined by RFC 1918:

| Range | CIDR |
| --- | --- |
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

Private addresses are not globally routable on the public Internet without translation or another suitable connectivity mechanism.

### Special IPv4 Addresses

| Address / Range | Purpose |
| --- | --- |
| 127.0.0.0/8 | Loopback |
| 127.0.0.1 | Common loopback address |
| 169.254.0.0/16 | Link-local addressing |
| 0.0.0.0 | Unspecified address in relevant contexts |
| 255.255.255.255 | Limited broadcast |
| 224.0.0.0/4 | Multicast |

### Subnetting

Subnetting divides an IP network into smaller logical networks.

Example:

```text
192.168.1.0/24
        |
        +----------------------+
        |                      |
  192.168.1.0/25       192.168.1.128/25
        |                      |
      Subnet A               Subnet B
```

A `/25` prefix uses 25 network bits and leaves 7 host bits.

The total number of addresses is:

$$
2^{32-25}=128
$$

In a conventional IPv4 subnet, the network and broadcast addresses are not assigned to ordinary hosts.

### CIDR

Classless Inter-Domain Routing represents network prefixes using a slash notation.

Examples:

- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.1.0/24`
- `192.168.1.128/25`

CIDR supports flexible address allocation and route aggregation.

### IPv6

IPv6 uses 128-bit addresses.

Example:

```text
2001:db8:1234:5678::10
```

IPv6 addresses are represented using hexadecimal groups separated by colons.

### IPv6 Characteristics

- 128-bit addressing.
- Very large address space.
- Simplified base header.
- Extension headers.
- No broadcast addressing.
- Multicast and anycast support.
- Stateless Address Autoconfiguration (SLAAC).
- Neighbor Discovery Protocol.
- Mandatory support for IPsec implementation in the IPv6 specification, though actual use of IPsec is not universally required in deployments.

### IPv6 Address Categories

| Type | Purpose |
| --- | --- |
| Global Unicast | Globally routable addressing |
| Link-Local | Communication on a local link |
| Unique Local | Private-like internal addressing |
| Multicast | One-to-many delivery |
| Anycast | Delivery to one member of a group, typically the nearest according to routing |

### Important IPv6 Addresses

| Address | Purpose |
| --- | --- |
| `::1` | Loopback |
| `::` | Unspecified |
| `fe80::/10` | Link-local |
| `fc00::/7` | Unique local |
| `ff00::/8` | Multicast |
| `2001:db8::/32` | Documentation examples |

### IPv4 vs IPv6

| Property | IPv4 | IPv6 |
| --- | --- | --- |
| Address size | 32 bits | 128 bits |
| Notation | Dotted decimal | Colon-separated hexadecimal |
| Broadcast | Supported | Not supported |
| Header | Variable length | Fixed 40-byte base header |
| Address configuration | Static, DHCP | Static, SLAAC, DHCPv6 |
| Neighbor resolution | ARP | NDP |
| Fragmentation | Routers and hosts may fragment | Source host fragments; routers do not |
| NAT | Commonly used | Not inherently required |

### NAT

Network Address Translation modifies IP address information as packets pass through a translating device.

Common forms:

- Static NAT.
- Dynamic NAT.
- Port Address Translation (PAT).

NAT is widely used to share public IPv4 addresses, but it is not equivalent to a firewall or a complete security mechanism.

**Recall:** IP provides logical addressing and best-effort packet delivery across networks; subnetting and routing determine how packets reach their destinations.

---

## 12.7 Routing and Forwarding

Routing determines paths through a network. Forwarding moves packets from an incoming interface toward an appropriate outgoing interface.

### Routing vs Forwarding

| Routing | Forwarding |
| --- | --- |
| Determines paths | Sends packets to next hop |
| Control-plane function | Data-plane function |
| Builds routing information | Uses forwarding information |
| Uses routing protocols and policies | Uses forwarding tables |

### Routing Table

A routing table contains destination prefixes and corresponding forwarding information.

Example:

| Destination | Next Hop | Interface |
| --- | --- | --- |
| 192.168.1.0/24 | Direct | eth0 |
| 10.0.0.0/8 | 192.168.1.1 | eth0 |
| 0.0.0.0/0 | 192.168.1.254 | eth0 |

### Default Route

A default route is used when no more specific matching route exists.

IPv4:

```text
0.0.0.0/0
```

IPv6:

```text
::/0
```

### Longest Prefix Match

Routers generally select the most specific matching destination prefix.

For example, a destination matching both `10.0.0.0/8` and `10.1.0.0/16` uses the `/16` route when both are otherwise eligible.

### Static Routing

Routes are configured manually.

Advantages:

- Predictable.
- Simple in small networks.
- No routing-protocol overhead.

Disadvantages:

- Manual maintenance.
- Limited adaptability.
- Difficult to scale.

### Dynamic Routing

Routers exchange information to discover and maintain routes.

Benefits:

- Adaptation to topology changes.
- Scalability.
- Automatic route recalculation.

### Routing Protocol Categories

| Category | Description | Examples |
| --- | --- | --- |
| Distance Vector | Exchanges reachability and distance information | RIP |
| Link State | Builds a topology view and calculates shortest paths | OSPF, IS-IS |
| Path Vector | Advertises paths and policy attributes | BGP |
| Hybrid / Advanced Distance Vector | Combines routing concepts | EIGRP |

### Routing Algorithms

#### Bellman-Ford

A distance-vector algorithm based on iterative path-cost calculations.

#### Dijkstra

A shortest-path algorithm used by link-state routing protocols.

### OSPF

Open Shortest Path First is an interior gateway protocol based on link-state routing.

Characteristics:

- Areas.
- Link-state advertisements.
- Shortest-path calculations.
- Cost-based path selection.
- Hierarchical design.

### BGP

Border Gateway Protocol exchanges routing information between autonomous systems.

Important concepts:

- Autonomous System Number (ASN).
- AS path.
- Prefix announcements.
- Routing policies.
- Path attributes.
- Route filtering.
- Internet interdomain routing.

BGP is policy-driven; the selected path is not necessarily the path with the smallest physical distance or lowest latency.

### Autonomous System

An Autonomous System is a collection of IP networks under a common routing administration and policy.

### ICMP

Internet Control Message Protocol carries network-layer control and diagnostic messages.

Examples:

- Echo Request.
- Echo Reply.
- Destination Unreachable.
- Time Exceeded.
- Packet Too Big in IPv6-related path-MTU handling.

### Traceroute

Traceroute discovers intermediate routing hops by using packets with controlled TTL or Hop Limit values and observing responses.

Common tools:

- `traceroute`
- `tracepath`
- `tracert`

### TTL and Hop Limit

- IPv4 uses Time To Live (TTL).
- IPv6 uses Hop Limit.

The field is decremented by routers. A packet is discarded when the value reaches zero.

**Recall:** Routing computes or selects paths; forwarding applies the selected route to individual packets.

---

## 12.8 Transport Layer: TCP and UDP

The transport layer provides communication between application processes running on different hosts.

### Main Responsibilities

- Process-to-process delivery.
- Port addressing.
- Segmentation and reassembly.
- Reliability where supported.
- Flow control where supported.
- Congestion control where supported.
- Multiplexing and demultiplexing.

### Port Numbers

Transport protocols use port numbers to identify application endpoints.

Port ranges:

| Range | Category |
| --- | --- |
| 0–1023 | Well-known ports |
| 1024–49151 | Registered ports |
| 49152–65535 | Dynamic/private ports |

Actual operating-system allocation policies can vary.

### Common Ports

| Port | Protocol / Service |
| ---: | --- |
| 20/21 | FTP data/control |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67/68 | DHCPv4 |
| 80 | HTTP |
| 110 | POP3 |
| 123 | NTP |
| 143 | IMAP |
| 161/162 | SNMP |
| 389 | LDAP |
| 443 | HTTPS |
| 465 | SMTP over implicit TLS |
| 587 | SMTP submission |
| 993 | IMAPS |
| 995 | POP3S |
| 3306 | MySQL default |
| 5432 | PostgreSQL default |
| 6379 | Redis default |
| 1883 | MQTT |
| 8883 | MQTT over TLS |

Ports are conventions, not proof that a particular service is running.

### TCP

Transmission Control Protocol provides a reliable, ordered byte stream.

Characteristics:

- Connection-oriented.
- Sequence numbers.
- Acknowledgments.
- Retransmissions.
- Flow control.
- Congestion control.
- Ordered delivery.
- Full-duplex communication.

### TCP Header Concepts

Important fields:

- Source port.
- Destination port.
- Sequence number.
- Acknowledgment number.
- Header length.
- Flags.
- Window size.
- Checksum.
- Urgent pointer.
- Options.

### TCP Three-Way Handshake

```text
Client                         Server
  |                               |
  | -------- SYN ---------------->|
  |                               |
  |<------- SYN + ACK ------------|
  |                               |
  | -------- ACK ---------------->|
  |                               |
  |       Connection Ready        |
```

Purpose:

- Establish connection state.
- Synchronize initial sequence numbers.
- Confirm bidirectional reachability.

### TCP Connection Termination

A normal TCP connection close commonly uses a FIN/ACK exchange in each direction.

```text
Client                         Server
  |                               |
  | -------- FIN ---------------->|
  |<------- ACK ------------------|
  |<------- FIN ------------------|
  | -------- ACK ---------------->|
  |                               |
  |        Connection Closed      |
```

Actual close behavior can differ due to simultaneous close, resets, timeouts, or half-close operation.

### TCP Flow Control

TCP uses a receive window to prevent a sender from overwhelming the receiver.

### TCP Congestion Control

Congestion control attempts to prevent the network from being overloaded.

Important concepts:

- Congestion window.
- Slow start.
- Congestion avoidance.
- Fast retransmit.
- Fast recovery.
- Retransmission timeout.
- Explicit Congestion Notification (ECN).

Common congestion-control algorithms include:

- Reno.
- CUBIC.
- BBR.

Availability and default selection depend on the operating system and network environment.

### UDP

User Datagram Protocol provides a connectionless datagram service.

Characteristics:

- No connection establishment.
- No inherent retransmission.
- No inherent ordering guarantee.
- No built-in flow control.
- Small header.
- Preserves datagram boundaries.

Applications may implement reliability and congestion control above UDP.

### TCP vs UDP

| Property | TCP | UDP |
| --- | --- | --- |
| Communication | Connection-oriented | Connectionless |
| Delivery | Reliable transport | Best-effort |
| Ordering | Ordered byte stream | No inherent ordering |
| Retransmission | Built in | Application-defined |
| Flow control | Yes | No |
| Congestion control | Yes | No built-in mechanism |
| Data boundaries | Byte stream | Datagrams |
| Header size | Minimum 20 bytes | 8 bytes |
| Typical use | Web, SSH, databases | DNS, real-time media, QUIC transport |

### QUIC

QUIC is a secure transport protocol built over UDP.

Key characteristics:

- Integrated TLS 1.3 security.
- Stream multiplexing.
- Reduced connection-establishment latency in suitable cases.
- Connection migration.
- Independent stream delivery behavior.
- Congestion control.

HTTP/3 uses QUIC.

### Socket Pair

A network communication endpoint is commonly identified by:

```text
Protocol + Source IP + Source Port
+ Destination IP + Destination Port
```

A TCP connection is commonly identified by its protocol and endpoint tuple, subject to implementation and namespace context.

**Recall:** TCP provides reliable ordered streams; UDP provides lightweight datagrams; QUIC builds secure multiplexed transport over UDP.

---

## 12.9 Application Layer Protocols

The application layer defines protocols that directly support network applications and services.

### HTTP

Hypertext Transfer Protocol is the foundation of web communication.

Common methods:

| Method | Purpose |
| --- | --- |
| GET | Retrieve a resource |
| POST | Submit data or request processing |
| PUT | Replace or create a resource at a known URI |
| PATCH | Partially modify a resource |
| DELETE | Remove a resource |
| HEAD | Retrieve headers without response content |
| OPTIONS | Discover communication options |

### HTTP Status Codes

| Range | Meaning |
| --- | --- |
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

Examples:

- 200 OK.
- 201 Created.
- 204 No Content.
- 301 Moved Permanently.
- 302 Found.
- 304 Not Modified.
- 400 Bad Request.
- 401 Unauthorized.
- 403 Forbidden.
- 404 Not Found.
- 409 Conflict.
- 429 Too Many Requests.
- 500 Internal Server Error.
- 502 Bad Gateway.
- 503 Service Unavailable.
- 504 Gateway Timeout.

### HTTP Versions

| Version | Main Characteristics |
| --- | --- |
| HTTP/1.0 | Early request-response protocol |
| HTTP/1.1 | Persistent connections and standardized host handling |
| HTTP/2 | Binary framing, multiplexed streams, header compression |
| HTTP/3 | HTTP over QUIC |

### HTTPS

HTTPS is HTTP protected by TLS.

It provides:

- Confidentiality.
- Integrity.
- Server authentication.
- Optional client authentication.

### DNS

Domain Name System translates domain names into records used by network applications.

Example:

```text
www.example.com
       |
       v
DNS Resolver
       |
       v
DNS Hierarchy
       |
       v
Authoritative Server
       |
       v
IP Address
```

Common DNS record types:

| Record | Purpose |
| --- | --- |
| A | IPv4 address |
| AAAA | IPv6 address |
| CNAME | Canonical name alias |
| MX | Mail exchanger |
| NS | Name server |
| TXT | Text information |
| PTR | Reverse lookup |
| SOA | Zone authority information |
| SRV | Service location |
| CAA | Certificate Authority Authorization |

DNS typically uses UDP and TCP port 53. Other transport mechanisms and encrypted DNS protocols are also used.

### DHCP

Dynamic Host Configuration Protocol automatically provides network configuration.

Common DHCPv4 parameters:

- IP address.
- Subnet mask.
- Default gateway.
- DNS servers.
- Lease duration.

DHCPv4 DORA sequence:

```text
Client                    DHCP Server
  |                            |
  | -------- Discover -------->|
  |<--------- Offer -----------|
  | -------- Request --------->|
  |<--------- ACK -------------|
  |                            |
  |     Configuration Ready    |
```

### SMTP

Simple Mail Transfer Protocol is used to transfer email between mail systems and submit outgoing messages.

### IMAP and POP3

- IMAP: Supports server-side mailbox management and synchronization.
- POP3: Primarily retrieves messages from a mail server.

### SSH

Secure Shell provides encrypted remote login and command execution.

Uses:

- Remote administration.
- Secure file transfer.
- Port forwarding.
- Tunneling.
- Automation.

### FTP and SFTP

- FTP: Traditional file-transfer protocol with separate control and data connections.
- SFTP: SSH File Transfer Protocol, operating over SSH.

SFTP is not simply FTP protected by TLS.

### SNMP

Simple Network Management Protocol supports network monitoring and management.

Concepts:

- Manager.
- Agent.
- Managed objects.
- MIB.
- OID.
- GET.
- SET.
- TRAP.
- INFORM.

### NTP

Network Time Protocol synchronizes system clocks over networks.

Accurate time is important for:

- Distributed logs.
- Authentication.
- Certificates.
- Financial transactions.
- Security event correlation.

### MQTT

Message Queuing Telemetry Transport is a lightweight publish-subscribe messaging protocol.

Components:

- Publisher.
- Subscriber.
- Broker.
- Topic.
- Message.
- Quality of Service (QoS).

MQTT QoS levels:

| QoS | Delivery Semantics |
| --- | --- |
| 0 | At most once |
| 1 | At least once |
| 2 | Exactly once at the MQTT protocol exchange level |

Application-level exactly-once business effects still require suitable application design and idempotency.

### WebSocket

WebSocket provides full-duplex communication over a persistent connection, commonly established through an HTTP handshake.

Useful for:

- Real-time dashboards.
- Notifications.
- Interactive applications.
- Live telemetry.

**Recall:** Application protocols define what networked systems communicate, while transport and lower layers provide the delivery mechanisms.

---

## 12.10 Network Devices and Infrastructure

Network devices connect, forward, filter, secure, and manage network traffic.

### 1. Network Interface Card (NIC)

A NIC connects a device to a network.

Responsibilities:

- Frame transmission and reception.
- MAC addressing.
- Hardware queues.
- Checksum offload.
- Segmentation offload.
- DMA operations.

Modern NICs may support advanced features such as Receive Side Scaling, TCP offload, and hardware virtualization support.

### 2. Repeater

Regenerates or retransmits signals to extend a communication medium.

### 3. Hub

A multiport repeater that broadcasts received signals to other ports.

Hubs are largely obsolete in modern Ethernet networks.

### 4. Bridge

Connects Layer 2 network segments and forwards frames using MAC addresses.

### 5. Switch

A multiport Layer 2 forwarding device.

Common capabilities:

- MAC learning.
- VLANs.
- STP.
- Link aggregation.
- Port security.
- QoS.
- Layer 3 routing in multilayer switches.

### 6. Router

Forwards packets between IP networks.

Responsibilities:

- Routing.
- Packet forwarding.
- Network segmentation.
- Policy enforcement.
- NAT in some deployments.

### 7. Gateway

A gateway connects systems or networks that may use different protocols or architectural assumptions.

The term can also refer to a default router in common networking usage.

### 8. Modem

A modem performs modulation and demodulation for a communication medium.

Examples:

- Cable modem.
- DSL modem.
- Cellular modem.

### 9. Wireless Access Point

Provides wireless stations access to a wired or bridged network.

### 10. Firewall

Enforces traffic policies between network zones or systems.

Types:

- Stateless packet filtering.
- Stateful firewall.
- Application-layer firewall.
- Next-Generation Firewall.
- Host-based firewall.
- Cloud firewall.

### 11. Load Balancer

Distributes requests across multiple backend systems.

Common algorithms:

- Round Robin.
- Weighted Round Robin.
- Least Connections.
- Weighted Least Connections.
- Consistent Hashing.
- Resource-aware scheduling.

### 12. Proxy

A proxy acts as an intermediary for client or server communication.

Types:

- Forward proxy.
- Reverse proxy.
- Transparent proxy.
- Explicit proxy.

### 13. Intrusion Detection and Prevention Systems

- IDS: Detects suspicious activity.
- IPS: Can actively block or prevent detected activity.

### Network Infrastructure Layout

```text
                 Internet
                    |
                [Edge Router]
                    |
                 [Firewall]
                    |
               [Core Switch]
              /      |       \
             /       |        \
       [Server] [Distribution] [DMZ]
                    |
                [Access SW]
                 /       \
              [PCs]    [Access Point]
                           |
                       [Wireless]
```

**Recall:** Network infrastructure devices implement forwarding, routing, access, security, and service-delivery functions.

---

## 12.11 Wireless Networking

Wireless networking transfers data through electromagnetic waves rather than a dedicated physical cable.

### Wireless Technologies

| Technology | Typical Use |
| --- | --- |
| Wi-Fi | Local area networking |
| Bluetooth | Personal area connectivity |
| NFC | Very short-range communication |
| Zigbee | Low-power mesh and IoT |
| Thread | Low-power IPv6-based mesh networking |
| LoRaWAN | Long-range, low-power IoT |
| Cellular | Wide-area mobile connectivity |
| Satellite | Remote and global connectivity |
| UWB | Precise ranging and short-range communication |

### Wi-Fi

Wi-Fi is based on IEEE 802.11 standards.

Important generations include:

- Wi-Fi 4: 802.11n.
- Wi-Fi 5: 802.11ac.
- Wi-Fi 6: 802.11ax.
- Wi-Fi 6E: 802.11ax with 6 GHz operation where permitted.
- Wi-Fi 7: 802.11be.

Actual channel availability and permitted transmit power depend on regional regulations and hardware.

### Wi-Fi Bands

| Band | Characteristics |
| --- | --- |
| 2.4 GHz | Longer reach in many environments, more interference |
| 5 GHz | More channel capacity, generally shorter range through obstacles |
| 6 GHz | Additional spectrum where supported and permitted |

### Wi-Fi Architecture

```text
Wireless Client
      |
      | Radio Link
      |
      v
Access Point
      |
      v
Ethernet / LAN
      |
      v
Router / Internet
```

### Wi-Fi Access Modes

- Infrastructure mode.
- Ad hoc mode.
- Mesh networking.
- Enterprise-managed WLAN.

### Wireless Security

Historical and modern mechanisms:

- WEP: Insecure and obsolete.
- WPA: Transitional historical protocol.
- WPA2: Commonly uses AES-CCMP.
- WPA3: Modern security improvements.

Important enterprise mechanisms:

- IEEE 802.1X.
- EAP.
- RADIUS.
- Enterprise authentication.
- Certificate-based authentication.

### Bluetooth

Bluetooth supports short-range wireless communication.

Variants:

- Bluetooth Classic.
- Bluetooth Low Energy (BLE).

BLE is designed for low-power communication and is common in sensors, wearables, and embedded systems.

### Zigbee

Zigbee provides low-power mesh-oriented communication based on IEEE 802.15.4.

Common applications:

- Smart lighting.
- Sensors.
- Industrial monitoring.
- Home automation.

### Cellular Networks

Generational overview:

| Generation | Broad Characteristics |
| --- | --- |
| 2G | Digital cellular voice and basic data |
| 3G | Mobile broadband |
| 4G LTE | High-speed IP-based mobile broadband |
| 5G | Enhanced broadband, low-latency and massive-device capabilities |

5G concepts:

- New Radio (NR).
- Network slicing.
- Massive MIMO.
- Beamforming.
- Small cells.
- Edge computing.
- Private 5G.

### Wireless Challenges

- Interference.
- Multipath propagation.
- Signal fading.
- Mobility.
- Roaming.
- Hidden-node problem.
- Shared-medium contention.
- Security and authentication.
- Spectrum regulation.

**Recall:** Wireless networking adds radio propagation, shared-medium access, mobility, and spectrum management to conventional network design.

---

## 12.12 Network Security and Cryptography

Network security protects communication infrastructure, data, services, and connected devices.

### Security Objectives

- Confidentiality.
- Integrity.
- Availability.
- Authentication.
- Authorization.
- Non-repudiation where applicable.
- Accountability.

### Common Network Threats

- Eavesdropping.
- Man-in-the-middle attacks.
- Spoofing.
- Replay attacks.
- Session hijacking.
- DNS manipulation.
- ARP spoofing.
- Denial of Service.
- Distributed Denial of Service.
- Routing attacks.
- Rogue access points.
- Credential theft.
- Traffic analysis.

### Cryptographic Building Blocks

#### Symmetric Encryption

The same secret key is used for encryption and decryption.

Examples:

- AES.
- ChaCha20.

#### Asymmetric Cryptography

Uses mathematically related public and private keys.

Examples:

- RSA.
- Elliptic-curve cryptography.
- Ed25519 for digital signatures.

#### Hash Functions

Produce fixed-length digests.

Examples:

- SHA-256.
- SHA-3.

#### Message Authentication Codes

Provide integrity and authentication using a shared secret.

Example:

- HMAC-SHA-256.

#### Digital Signatures

Provide origin authentication and integrity, and can support non-repudiation claims under suitable legal and operational assumptions.

### TLS

Transport Layer Security protects application communication.

TLS provides:

- Encryption.
- Integrity.
- Peer authentication.
- Secure key establishment.

TLS 1.3 is the modern TLS version standardized for general deployment.

### TLS Handshake Concept

```text
Client                         Server
  |                               |
  | -------- ClientHello -------->|
  |                               |
  |<------- ServerHello ----------|
  |<------- Certificate ----------|
  |<------- Finished -------------|
  |                               |
  | -------- Finished ---------->|
  |                               |
  |       Protected Traffic       |
```

This is simplified; TLS 1.3 handshake details include key shares, transcript authentication, and optional authentication flows.

### IPsec

IPsec provides security at the IP layer.

Main protocols:

- Authentication Header (AH).
- Encapsulating Security Payload (ESP).

Modes:

- Transport mode.
- Tunnel mode.

Common use:

- Site-to-site VPNs.
- Remote-access VPNs.
- Secure network tunnels.

### VPN

A Virtual Private Network creates a protected logical communication path over an underlying network.

Common technologies:

- IPsec.
- WireGuard.
- OpenVPN.
- TLS-based VPNs.

### Firewall Security

Firewalls enforce rules based on:

- Source and destination IP.
- Protocol.
- Port.
- Connection state.
- Application identity.
- User identity.
- Network zone.

### Network Segmentation

Segmentation divides infrastructure into security zones.

Examples:

- User network.
- Server network.
- Database network.
- Management network.
- Guest network.
- Payment-card environment.
- DMZ.

### Zero Trust Networking

Zero Trust is based on the principle that access should not be granted solely because a device or user is inside a trusted network.

Important concepts:

- Explicit verification.
- Least privilege.
- Continuous evaluation.
- Device posture.
- Identity-aware access.
- Microsegmentation.

### Secure Network Design

- Use encrypted protocols.
- Disable obsolete services.
- Segment sensitive systems.
- Enforce strong authentication.
- Restrict management access.
- Monitor traffic and logs.
- Protect DNS and routing infrastructure.
- Apply secure configuration baselines.
- Maintain patching and vulnerability management.

**Recall:** Network security combines cryptography, identity, access control, segmentation, monitoring, and resilient architecture.

---

## 12.13 Network Address Translation and Network Services

NAT and related services support address allocation, connectivity, and network administration.

### Network Address Translation

NAT changes addressing information in packet headers.

Common variants:

| Type | Description |
| --- | --- |
| Static NAT | Fixed private-to-public mapping |
| Dynamic NAT | Maps addresses from a pool |
| PAT / NAPT | Maps multiple internal endpoints using transport ports |
| Destination NAT | Changes destination address or port |
| Source NAT | Changes source address or port |

### PAT Example

```text
Internal Network
+-------------------+
| 192.168.1.10:5000 |
| 192.168.1.11:5000 |
| 192.168.1.12:5000 |
+-------------------+
          |
          v
      NAT Router
          |
          v
Public IP: 203.0.113.10
Different translated ports
          |
          v
       Internet
```

### DHCP Services

DHCP automates client network configuration.

DHCP may also provide:

- DNS domain information.
- Lease time.
- NTP servers.
- Routes and other configuration options.

### DNS Services

DNS supports:

- Forward resolution.
- Reverse resolution.
- Service discovery.
- Mail routing.
- Delegation.
- Caching.

### Proxy Services

Forward proxies mediate client access to external services.

Reverse proxies mediate client access to backend services.

Common reverse-proxy functions:

- TLS termination.
- Load balancing.
- Request routing.
- Caching.
- Authentication integration.
- Rate limiting.

### CDN

A Content Delivery Network distributes content through geographically and topologically distributed edge locations.

Benefits:

- Reduced latency.
- Reduced origin load.
- Better availability.
- Efficient content delivery.

### Anycast

Anycast allows multiple nodes to advertise the same IP prefix. Routing directs traffic to one of the available nodes according to routing policy and topology.

Common uses:

- DNS.
- CDN infrastructure.
- Distributed service front ends.

### Quality of Service (QoS)

QoS manages traffic treatment to support application requirements.

Concepts:

- Classification.
- Marking.
- Queuing.
- Scheduling.
- Policing.
- Shaping.
- Congestion management.

### Traffic Shaping vs Policing

- **Shaping:** Delays traffic to conform to a desired rate.
- **Policing:** Measures traffic and may drop or remark traffic exceeding a configured rate.

### Network Time Synchronization

NTP and related time protocols help maintain consistent clocks.

In environments requiring high precision, PTP (Precision Time Protocol) may be used.

**Recall:** NAT, DHCP, DNS, proxies, CDNs, and QoS support practical network connectivity and service delivery beyond basic packet forwarding.

---

## 12.14 Network Programming and Socket APIs

Network programming allows applications to communicate using transport and application protocols.

### Socket Abstraction

A socket is an endpoint used by an application to send or receive data.

Common socket types:

- `SOCK_STREAM`: Stream-oriented communication, commonly TCP.
- `SOCK_DGRAM`: Datagram communication, commonly UDP.
- `SOCK_RAW`: Raw protocol access, subject to system permissions.

### TCP Server Lifecycle

```text
socket()
   |
   v
bind()
   |
   v
listen()
   |
   v
accept()
   |
   v
send() / recv()
   |
   v
close()
```

### TCP Client Lifecycle

```text
socket()
   |
   v
connect()
   |
   v
send() / recv()
   |
   v
close()
```

### UDP Communication

UDP applications commonly use:

- `socket()`.
- `bind()`.
- `sendto()`.
- `recvfrom()`.

A UDP socket does not require a TCP-style connection handshake.

### Blocking I/O

A blocking operation waits until the requested operation can proceed or completes according to the API semantics.

### Nonblocking I/O

A nonblocking operation returns promptly if it cannot complete immediately.

The application must handle readiness, completion, or retry conditions.

### I/O Multiplexing

Allows an application to monitor multiple sockets or file descriptors.

Common interfaces:

- `select()`.
- `poll()`.
- `epoll()` on Linux.
- `kqueue` on BSD-derived systems.
- IOCP on Windows.

### Asynchronous I/O

An asynchronous operation can be submitted and completed later, with completion reported through an event, callback, or future.

### Reactor Pattern

The reactor pattern waits for readiness events and dispatches handlers.

```text
Sockets
   |
   v
Event Demultiplexer
   |
   v
Ready Events
   |
   v
Event Dispatcher
   |
   v
Application Handlers
```

### Proactor Pattern

The proactor pattern coordinates operations submitted asynchronously and dispatches completion notifications.

### Network Programming Concerns

- Partial reads and writes.
- TCP stream framing.
- Connection timeouts.
- Retries.
- Backpressure.
- Resource limits.
- Cancellation.
- DNS resolution.
- TLS certificate validation.
- Input validation.
- Graceful shutdown.
- Idempotency.

### TCP Is a Byte Stream

TCP does not preserve application message boundaries.

If an application sends:

```text
Message A
Message B
```

The receiver may observe:

- Both messages in one read.
- One message split across multiple reads.
- A partial message followed by the rest later.

Applications must define their own framing strategy.

Common framing methods:

- Fixed-size records.
- Delimiter-based framing.
- Length-prefixed framing.
- Self-describing formats.

### Network Programming Languages and Libraries

| Language | Common APIs / Libraries |
| --- | --- |
| C | POSIX sockets, Winsock |
| C++ | Boost.Asio, standalone Asio |
| Rust | Tokio, async-std, mio |
| Python | socket, asyncio, selectors |
| Java | java.net, NIO, Netty |
| Go | net, net/http |
| JavaScript / TypeScript | Node.js net, http, WebSocket libraries |

**Recall:** Reliable network applications must handle framing, partial I/O, timeouts, cancellation, backpressure, and failure—not merely call `send()` and `recv()`.

---

## 12.15 Network Performance and Optimization

Network performance depends on the interaction of applications, operating systems, protocols, devices, and physical links.

### Main Performance Metrics

- Bandwidth.
- Throughput.
- Goodput.
- Latency.
- RTT.
- Jitter.
- Packet loss.
- Retransmission rate.
- Connection establishment time.
- Queue depth.
- Utilization.

### Latency Components

A simplified end-to-end delay model:

$$
D_{total} =
D_{processing} +
D_{queueing} +
D_{transmission} +
D_{propagation}
$$

Where:

- Processing delay: Time to process a packet.
- Queueing delay: Time waiting in a queue.
- Transmission delay: Time required to place packet bits on the link.
- Propagation delay: Time for the signal to travel through the medium.

Transmission delay:

$$
D_{transmission} = \frac{Packet\ Size}{Link\ Rate}
$$

Propagation delay:

$$
D_{propagation} = \frac{Distance}{Propagation\ Velocity}
$$

### Congestion

Network congestion occurs when offered traffic exceeds available forwarding or transmission capacity.

Symptoms:

- Increased queueing delay.
- Packet loss.
- Retransmissions.
- Reduced throughput.
- Unstable latency.

### Bufferbloat

Bufferbloat occurs when excessive buffering causes high latency under load.

Possible mitigations:

- Active Queue Management.
- Proper queue sizing.
- Fair queuing.
- Traffic shaping.
- Congestion control improvements.

### TCP Performance Factors

- RTT.
- Receive window.
- Congestion window.
- Packet loss.
- Retransmission timeout.
- MTU and MSS.
- Congestion-control algorithm.

### MTU and MSS

- MTU: Maximum packet payload size supported by a link-layer interface, depending on the definition and encapsulation.
- MSS: Maximum TCP payload size advertised by a TCP endpoint.

For a common Ethernet MTU of 1500 bytes without IP options or additional encapsulation:

- IPv4 TCP MSS is commonly 1460 bytes.
- IPv6 TCP MSS is commonly 1440 bytes.

### Path MTU Discovery

Path MTU Discovery determines an appropriate packet size along a path to avoid fragmentation or packet loss due to oversized packets.

### Network Offloading

NICs and operating systems can offload work from the CPU.

Examples:

- Checksum offload.
- TCP Segmentation Offload (TSO).
- Generic Segmentation Offload (GSO).
- Generic Receive Offload (GRO).
- Receive Side Scaling (RSS).

### Performance Optimization Strategies

- Reduce unnecessary round trips.
- Use persistent connections.
- Apply compression where beneficial.
- Use caching.
- Optimize payload sizes.
- Use efficient serialization.
- Tune socket buffers carefully.
- Avoid excessive connection creation.
- Use load balancing.
- Place services closer to users.
- Monitor retransmissions and packet loss.
- Apply congestion-aware design.

### Benchmarking

A useful network benchmark should control:

- Test duration.
- Payload size.
- Concurrent connections.
- RTT.
- Packet loss.
- CPU utilization.
- NIC capabilities.
- Background traffic.
- Test direction.
- Warm-up and measurement intervals.

### Common Tools

| Tool | Purpose |
| --- | --- |
| `ping` | Basic reachability and RTT |
| `iperf3` | Throughput testing |
| `mtr` | Route and loss analysis |
| `traceroute` | Path discovery |
| `tcpdump` | Packet capture |
| Wireshark | Protocol analysis |
| `ss` | Socket inspection |
| `ethtool` | NIC and link information |
| `nstat` | Network statistics |
| `netstat` | Legacy network statistics |
| `tc` | Linux traffic control |
| `nftables` | Linux packet filtering |
| `curl` | Application-level HTTP testing |
| `dig` | DNS diagnostics |

**Recall:** Network optimization requires identifying the actual bottleneck—capacity, latency, loss, congestion, CPU, application behavior, or protocol overhead.

---

## 12.16 Distributed Networking and Service Communication

Distributed applications rely on networks to coordinate processes running on different machines.

### Distributed Communication Models

- Request-response.
- Publish-subscribe.
- Message queues.
- Remote Procedure Calls.
- Streaming.
- Event-driven communication.
- Peer-to-peer communication.

### Client-Server Model

```text
+----------+       Request       +----------+
| Client A | ------------------> |          |
+----------+                     | Server   |
                                 |          |
+----------+       Request       |          |
| Client B | ------------------> |          |
+----------+                     +----------+
```

### Peer-to-Peer Model

Nodes communicate directly and may act as both clients and servers.

```text
      [Peer A]
       /    \
      /      \
 [Peer B]---[Peer C]
      \      /
       \    /
      [Peer D]
```

### Remote Procedure Call (RPC)

RPC allows an application to invoke an operation on a remote service through a local-looking programming interface.

Important concepts:

- Client stub.
- Server stub.
- Serialization.
- Transport.
- Request identifiers.
- Deadlines.
- Retry policy.
- Error propagation.

RPC frameworks:

- gRPC.
- Apache Thrift.
- JSON-RPC.
- XML-RPC.
- Cap'n Proto RPC.

### Serialization Formats

| Format | Characteristics |
| --- | --- |
| JSON | Human-readable, widely supported |
| XML | Structured and extensible |
| Protocol Buffers | Compact schema-based binary format |
| MessagePack | Compact binary representation |
| CBOR | Compact binary object representation |
| Avro | Schema-based data serialization |
| FlatBuffers | Efficient access to serialized data |

### Message Brokers

A message broker receives, routes, and delivers messages between producers and consumers.

Examples:

- RabbitMQ.
- Apache Kafka.
- NATS.
- ActiveMQ.
- Redis Streams.
- MQTT brokers such as Mosquitto.

### Delivery Semantics

- At-most-once.
- At-least-once.
- Effectively-once through idempotency and transactional design.
- Exactly-once claims within a defined system boundary.

End-to-end exactly-once business effects are difficult because retries, crashes, and distributed failures can cause repeated operations.

### Service Discovery

Service discovery allows applications to locate network services.

Approaches:

- DNS-based discovery.
- Registry-based discovery.
- Static configuration.
- Orchestrator-managed service discovery.

### API Gateway

An API gateway provides a controlled entry point for application APIs.

Responsibilities may include:

- Authentication.
- Authorization.
- Routing.
- Rate limiting.
- Request validation.
- TLS termination.
- Logging.
- API versioning.

### Service Mesh

A service mesh provides infrastructure-level service-to-service communication features.

Common capabilities:

- Service identity.
- Mutual TLS.
- Traffic management.
- Retries.
- Timeouts.
- Telemetry.
- Policy enforcement.

Examples:

- Istio.
- Linkerd.
- Consul service mesh.

### Distributed Network Challenges

- Partial failures.
- Variable latency.
- Packet loss.
- Network partitions.
- Duplicate requests.
- Out-of-order messages.
- Clock differences.
- Retry storms.
- Cascading failures.
- Authentication and authorization across services.

**Recall:** Distributed communication introduces failure and uncertainty that do not exist in the same way within a single process or machine.

---

## 12.17 Cloud Networking and Network Virtualization

Cloud networking provides programmable network infrastructure through software-defined resources.

### Main Components

- Virtual networks.
- Subnets.
- Route tables.
- Internet gateways.
- NAT gateways.
- Security groups.
- Network ACLs.
- Load balancers.
- Private endpoints.
- VPN gateways.
- Direct connectivity.
- DNS services.

### Virtual Private Cloud (VPC)

A VPC is a logically isolated virtual network within a cloud provider.

```text
                 Internet
                    |
              Internet Gateway
                    |
             +--------------+
             |     VPC      |
             |              |
             |  Public      |
             |  Subnet      |
             |      |       |
             |  Load        |
             |  Balancer    |
             |      |       |
             |  Private     |
             |  Subnet      |
             |      |       |
             |  Application |
             |  Servers     |
             |      |       |
             |  Database    |
             +--------------+
```

### Network Virtualization

Network virtualization abstracts physical network resources into logical networks.

Technologies:

- VLAN.
- VXLAN.
- GRE.
- Geneve.
- Virtual switches.
- Overlay networks.
- Software-defined networking.

### VXLAN

Virtual Extensible LAN provides Layer 2 overlay networking over Layer 3 infrastructure.

It uses a 24-bit VXLAN Network Identifier (VNI), enabling a large number of logical segments.

### Software-Defined Networking

SDN separates control-plane decisions from data-plane forwarding.

```text
+------------------------------+
| Network Applications         |
+------------------------------+
| SDN Controller               |
| Centralized / Logical Control|
+------------------------------+
| Southbound Interfaces        |
+------------------------------+
| Switches and Routers         |
| Data Plane                   |
+------------------------------+
```

### Network Function Virtualization

NFV implements network functions as software rather than dedicated appliances.

Examples:

- Virtual firewall.
- Virtual router.
- Virtual load balancer.
- Virtual WAN optimizer.
- Virtual packet gateway.

### Cloud Network Security

- Private subnets.
- Security groups.
- Network ACLs.
- Route restrictions.
- Private service endpoints.
- Centralized inspection.
- Identity-aware access.
- Network telemetry.
- Encryption in transit.

### Kubernetes Networking

Kubernetes networking provides communication between:

- Pods.
- Services.
- Nodes.
- External clients.
- Ingress and gateway components.

Core concepts:

- Pod IP.
- Cluster IP.
- Service.
- Ingress.
- Gateway API.
- Container Network Interface (CNI).
- NetworkPolicy.
- CoreDNS.

### CNI

The Container Network Interface defines a plugin interface for configuring container network connectivity.

Examples of CNI implementations:

- Cilium.
- Calico.
- Flannel.
- Weave Net.

### eBPF-Based Networking

eBPF can implement or accelerate:

- Packet filtering.
- Network policy.
- Load balancing.
- Observability.
- Traffic redirection.

**Recall:** Cloud networking turns network infrastructure into programmable, API-managed resources, while overlays and SDN provide logical abstraction over physical infrastructure.

---

## 12.18 Network Monitoring, Management, and Observability

Network monitoring provides visibility into infrastructure health, traffic behavior, and service performance.

### Monitoring Objectives

- Availability.
- Performance.
- Capacity planning.
- Fault detection.
- Security monitoring.
- Configuration management.
- Service-level objectives.
- Incident investigation.

### Network Telemetry

Telemetry collects and exports operational data.

Types:

- Metrics.
- Logs.
- Events.
- Flow records.
- Packet captures.
- Distributed traces.

### SNMP Monitoring

SNMP supports network-device monitoring through managed objects.

Important concepts:

- OID.
- MIB.
- Agent.
- Manager.
- Polling.
- Traps.
- Inform messages.

### NetFlow and IPFIX

Flow technologies summarize network traffic.

Common fields:

- Source IP.
- Destination IP.
- Source port.
- Destination port.
- Protocol.
- Byte count.
- Packet count.
- Start and end time.
- Interface information.

### Packet Capture

Packet capture records traffic for analysis.

Tools:

- tcpdump.
- Wireshark.
- dumpcap.
- tshark.

Packet capture can expose sensitive data, so access and retention must be controlled.

### Network Performance Monitoring

Important measurements:

- Interface utilization.
- Errors and drops.
- RTT.
- Packet loss.
- Jitter.
- Retransmissions.
- Queue occupancy.
- DNS latency.
- TLS handshake time.
- Application response time.

### Network Management Protocols and Tools

| Tool / Technology | Purpose |
| --- | --- |
| SNMP | Device monitoring and management |
| Syslog | Event and log transport |
| NetFlow | Traffic flow records |
| IPFIX | Standardized flow export |
| sFlow | Statistical traffic sampling |
| LLDP | Neighbor discovery |
| CDP | Cisco Discovery Protocol |
| NTP | Time synchronization |
| PTP | Precision time synchronization |
| Ansible | Network automation |
| NetBox | Network source of truth / IPAM |
| Prometheus | Metrics collection |
| Grafana | Visualization |
| OpenTelemetry | Telemetry instrumentation and collection |

### Network Automation

Automation reduces repetitive configuration and operational errors.

Common approaches:

- SSH-based automation.
- NETCONF.
- RESTCONF.
- REST APIs.
- Ansible.
- Python libraries.
- Infrastructure as Code.

### Configuration Management

A reliable network configuration workflow includes:

1. Maintain a source of truth.
2. Version-control configurations.
3. Validate proposed changes.
4. Review and approve.
5. Apply changes.
6. Verify behavior.
7. Record results.
8. Maintain rollback procedures.

### Site Reliability Engineering for Networks

Important concepts:

- Service Level Indicator (SLI).
- Service Level Objective (SLO).
- Service Level Agreement (SLA).
- Error budget.
- Availability.
- Mean Time to Detect.
- Mean Time to Repair.

**Recall:** Observability explains what the network is doing; automation and configuration management make network operations repeatable and auditable.

---

## 12.19 Network Troubleshooting and Diagnostics

Network troubleshooting identifies the cause of communication failures or degraded performance.

### Layered Troubleshooting

A practical approach follows the network stack from lower layers upward.

```text
Application
    |
    v
Transport
    |
    v
Network
    |
    v
Data Link
    |
    v
Physical
```

### Common Failure Categories

| Layer / Area | Example Problem |
| --- | --- |
| Physical | Cable, connector, radio, power |
| Data Link | VLAN mismatch, MAC learning |
| Network | IP, subnet, route, gateway |
| Transport | Port blocked, connection timeout |
| Application | DNS, HTTP, authentication, API |
| Security | Firewall, certificate, access policy |

### Troubleshooting Workflow

```text
Identify Symptom
      |
      v
Define Expected Behavior
      |
      v
Check Physical Connectivity
      |
      v
Verify Interface and Link
      |
      v
Verify IP Configuration
      |
      v
Test Local Gateway
      |
      v
Test Remote Reachability
      |
      v
Check DNS and Routing
      |
      v
Inspect Transport Connection
      |
      v
Inspect Application Protocol
      |
      v
Check Security Controls
      |
      v
Document Root Cause
```

### Essential Commands

#### Linux

| Command | Purpose |
| --- | --- |
| `ip addr` | Inspect IP addresses |
| `ip link` | Inspect network interfaces |
| `ip route` | Inspect routes |
| `ip neigh` | Inspect neighbor table |
| `ping` | Test reachability |
| `traceroute` | Discover path |
| `tracepath` | Path and MTU diagnostics |
| `ss` | Inspect sockets |
| `dig` | DNS queries |
| `nslookup` | DNS lookup |
| `curl` | HTTP and API testing |
| `nc` | Network connection testing |
| `tcpdump` | Packet capture |
| `ethtool` | NIC configuration and statistics |
| `resolvectl` | Resolver status and queries |

#### Windows

| Command / Tool | Purpose |
| --- | --- |
| `ipconfig` | IP configuration |
| `ping` | Reachability |
| `tracert` | Route discovery |
| `pathping` | Path and loss analysis |
| `nslookup` | DNS lookup |
| `netstat` | Network connections |
| `Get-NetIPConfiguration` | PowerShell network configuration |
| `Test-NetConnection` | Connectivity diagnostics |
| Wireshark | Packet analysis |

### Common Diagnostic Scenarios

#### Scenario 1 — DNS Failure

Symptoms:

- IP connectivity works.
- Domain names do not resolve.

Investigate:

- Resolver configuration.
- DNS server reachability.
- DNS records.
- Search domains.
- UDP/TCP port 53 filtering.
- DNS cache.

#### Scenario 2 — Connection Refused

Possible causes:

- Service not listening.
- Incorrect port.
- Host firewall rejecting the connection.
- Service binding to another interface.

#### Scenario 3 — Connection Timeout

Possible causes:

- Routing failure.
- Firewall silently dropping packets.
- Destination unavailable.
- Network congestion.
- Incorrect address or port.
- Return-path failure.

#### Scenario 4 — Intermittent Connectivity

Investigate:

- Packet loss.
- Duplex or speed mismatch.
- Wireless interference.
- Congestion.
- Unstable routes.
- DNS inconsistencies.
- Resource exhaustion.

#### Scenario 5 — API Works on a Laptop but Not on an Embedded Device

Investigate:

- DNS resolution.
- Gateway and subnet.
- TLS version and cipher support.
- Certificate trust chain.
- RTC and system time.
- Proxy requirements.
- Firewall allowlists.
- MTU and fragmentation behavior.
- Socket API implementation.
- Device-specific network stack limitations.

**Recall:** Troubleshoot systematically, verify each layer, capture evidence, and distinguish name-resolution, routing, transport, TLS, and application failures.

---

## 12.20 Network Security Testing and Defensive Engineering

Network security engineering evaluates exposure, verifies controls, and improves resilience.

### Defensive Network Controls

- Firewalls.
- Network segmentation.
- IDS/IPS.
- Secure DNS.
- TLS.
- VPN.
- NAC.
- Network access control.
- DDoS protection.
- Endpoint protection.
- Centralized logging.
- Secure configuration.
- Vulnerability management.

### Network Access Control (NAC)

NAC controls whether devices can connect to network resources based on identity, posture, and policy.

### 802.1X

IEEE 802.1X provides port-based network access control.

Common components:

- Supplicant.
- Authenticator.
- Authentication server.
- EAP.
- RADIUS.

### IDS and IPS

Detection approaches:

- Signature-based.
- Anomaly-based.
- Behavior-based.
- Protocol-aware.
- Threat-intelligence-assisted.

### Network Security Testing Areas

Within an authorized assessment:

1. Asset inventory.
2. Network architecture review.
3. Exposure mapping.
4. Service identification.
5. Configuration review.
6. Firewall-rule validation.
7. Segmentation testing.
8. TLS configuration assessment.
9. Wireless security review.
10. DNS security review.
11. Monitoring and alert validation.
12. Remediation verification.

### Defensive Tools

| Tool | Purpose |
| --- | --- |
| Nmap | Authorized host and service discovery |
| Wireshark | Packet analysis |
| tcpdump | Packet capture |
| Zeek | Network security monitoring |
| Suricata | IDS/IPS and network threat detection |
| Snort | Network intrusion detection/prevention |
| OpenVAS / Greenbone | Vulnerability management |
| Nuclei | Template-based security testing |
| OpenSSL | TLS and certificate diagnostics |
| testssl.sh | TLS configuration assessment |
| nftables | Linux firewalling |
| WireGuard | VPN connectivity |
| Wazuh | Security monitoring |
| Security Onion | Network security monitoring platform |

### Network Security Architecture

```text
                 Internet
                    |
              [Edge Firewall]
                    |
               [DMZ Network]
                /        \
          [Reverse      [Public
           Proxy]        Services]
                \        /
                 [Internal FW]
                       |
                [Core Network]
                 /     |      \
              Users  Servers  Management
                       |
                 [Sensitive Zone]
                 Payment / Database
```

### Security Principles

- Deny by default where practical.
- Least privilege.
- Explicitly permit required flows.
- Separate management traffic.
- Restrict lateral movement.
- Authenticate administrative access.
- Encrypt sensitive traffic.
- Log security-relevant events.
- Monitor unexpected egress.
- Review rules periodically.

### Network Security Testing Ethics

Testing must be limited to systems and networks for which explicit authorization exists. Production testing should use an approved scope, change window, rate limits, and rollback plan.

**Recall:** Network defense is an architectural discipline: reduce exposure, segment systems, authenticate access, monitor behavior, and verify controls continuously.

---

## 12.21 Fintech, Payment, and Transaction Networking

Payment systems depend on reliable, secure, and auditable network communication between terminals, merchants, processors, banks, and payment networks.

### Typical Payment Network Architecture

```text
+----------------------+
| POS / Payment Device |
+----------------------+
           |
           | Ethernet / Wi-Fi / Cellular
           v
+----------------------+
| Merchant Network     |
+----------------------+
           |
           v
+----------------------+
| Payment Gateway      |
+----------------------+
           |
           v
+----------------------+
| Payment Switch       |
+----------------------+
           |
           v
+----------------------+
| Acquirer / Processor |
+----------------------+
           |
           v
+----------------------+
| Card Network / Rail  |
+----------------------+
           |
           v
+----------------------+
| Issuer / Bank        |
+----------------------+
```

### Network Requirements for Payment Systems

- Reliable connectivity.
- Secure transport.
- Strong endpoint authentication.
- Certificate validation.
- Message integrity.
- Transaction correlation.
- Time synchronization.
- Retry and timeout management.
- Idempotent processing.
- Audit logging.
- Network segmentation.
- High availability.

### Payment Terminal Communication

A terminal may communicate through:

- Ethernet.
- Wi-Fi.
- Cellular networks.
- Private APN.
- VPN.
- TLS-protected public endpoints.

### Terminal-to-Host Communication

A typical request flow:

```text
Payment Terminal
      |
      | Transaction Request
      v
Network / TLS
      |
      v
Payment Gateway
      |
      v
Payment Switch
      |
      v
Acquirer / Issuer
      |
      v
Authorization Response
      |
      v
Terminal
```

### ISO 8583

ISO 8583 defines a message format commonly used in card-originated financial transaction systems.

Important concepts:

- Message Type Indicator (MTI).
- Bitmap.
- Data elements.
- Processing code.
- Transaction amount.
- Transmission date and time.
- System Trace Audit Number (STAN).
- Retrieval Reference Number (RRN).
- Terminal ID.
- Merchant ID.
- Response code.

ISO 8583 is a message standard, not a transport protocol. It can be carried over different network and transport arrangements.

### Payment Communication Reliability

Payment networks must handle:

- Request timeouts.
- Duplicate requests.
- Delayed responses.
- Connection resets.
- Partial messages.
- Host unavailability.
- Reversals.
- Advice messages.
- Reconciliation.

A timeout does not necessarily mean a transaction failed. The remote host may have processed the request even if the response was lost.

### Idempotency

Idempotency ensures repeated processing of the same logical request does not create unintended duplicate effects.

Typical mechanisms:

- Unique transaction identifiers.
- Idempotency keys.
- Duplicate detection.
- STAN/RRN correlation.
- Transaction state management.

### Payment Network Security

Relevant controls and standards may include:

- PCI DSS.
- PCI PTS.
- PCI PIN Security.
- PCI P2PE.
- PCI Secure Software.
- EMVCo specifications.
- TLS.
- Mutual TLS.
- HSM-based key management.
- Secure remote key injection.
- Network segmentation.

Applicable requirements depend on the payment architecture, roles, scope, and certification model.

### HSM Connectivity

A Hardware Security Module provides protected cryptographic operations and key management.

Network considerations:

- Authenticated client connections.
- Restricted management interfaces.
- Secure key lifecycle.
- Network isolation.
- Request auditing.
- High availability.
- Timeouts and recovery.
- Protocol-specific security.

### Payment API Networking

A terminal-to-backend API commonly requires:

```text
Terminal
   |
   | HTTPS Request
   v
DNS Resolution
   |
   v
TCP / QUIC Connection
   |
   v
TLS Handshake
   |
   v
HTTP Request
   |
   v
API Gateway
   |
   v
Backend Service
   |
   v
Response
```

Failures should be classified separately:

| Layer | Example Failure |
| --- | --- |
| DNS | Hostname cannot resolve |
| Routing | Destination network unreachable |
| TCP | Connection timeout or refusal |
| TLS | Certificate or handshake failure |
| HTTP | 4xx or 5xx response |
| Application | Business validation failure |
| Transaction | Unknown or pending transaction state |

**Recall:** Payment networking must preserve transaction identity and security across unreliable communication paths; transport success and business success are different concepts.

---

## 12.22 Embedded, IoT, and Industrial Networking

Embedded and IoT systems often operate under constraints involving power, memory, bandwidth, latency, and reliability.

### IoT Network Architecture

```text
+----------------------+
| Sensors / Actuators  |
+----------------------+
           |
           v
+----------------------+
| Edge Device / MCU    |
+----------------------+
           |
           v
+----------------------+
| Gateway              |
+----------------------+
           |
           v
+----------------------+
| IP Network / Cloud   |
+----------------------+
           |
           v
+----------------------+
| Application Platform |
+----------------------+
```

### IoT Communication Protocols

| Protocol | Characteristics |
| --- | --- |
| MQTT | Lightweight publish-subscribe |
| CoAP | Constrained REST-style protocol |
| HTTP | Widely supported request-response |
| AMQP | Message-oriented middleware |
| DDS | Data-centric real-time publish-subscribe |
| LwM2M | Device management for constrained devices |
| Modbus | Industrial communication |
| OPC UA | Industrial interoperability |
| CAN | Robust embedded vehicle and industrial bus |
| CAN FD | Higher data capacity than classical CAN |
| LIN | Lower-cost automotive subnetwork |
| RS-485 | Differential serial communication |
| SPI | Short-range synchronous peripheral bus |
| I²C | Two-wire board-level communication |
| UART | Asynchronous serial communication |

Not all listed protocols are IP networking protocols; many are local or fieldbus communication technologies.

### MQTT Architecture

```text
Publisher A ----+
                |
Publisher B ----+----> MQTT Broker ----> Subscriber X
                |                      -> Subscriber Y
Publisher C ----+                      -> Subscriber Z
```

### MQTT QoS

- QoS 0: At most once.
- QoS 1: At least once.
- QoS 2: Exactly once at the protocol exchange level.

### CoAP

Constrained Application Protocol is designed for constrained devices and networks.

Characteristics:

- REST-like interaction.
- Compact binary encoding.
- UDP-oriented design in its traditional form.
- Confirmable and non-confirmable messages.
- Observe functionality.
- Proxy support.

CoAP can also operate with other transports through defined mappings and extensions.

### Industrial Networking

Common industrial protocols:

- Modbus TCP.
- PROFINET.
- EtherNet/IP.
- EtherCAT.
- OPC UA.
- DNP3.
- IEC 61850.

### Industrial Network Requirements

- Deterministic or bounded latency.
- High availability.
- Fault tolerance.
- Time synchronization.
- Segmentation.
- Safety integration.
- Long lifecycle support.
- Secure remote access.

### Time-Sensitive Networking

IEEE 802.1 TSN standards provide mechanisms for deterministic Ethernet behavior.

Relevant concepts:

- Time-aware scheduling.
- Traffic shaping.
- Frame preemption.
- Time synchronization.
- Resource reservation.

### Embedded Network Design Considerations

- Static vs dynamic addressing.
- DNS availability.
- Watchdog integration.
- Connection recovery.
- Buffer sizing.
- Power consumption.
- TLS library footprint.
- Certificate lifecycle.
- Firmware update security.
- Network stack memory limits.

**Recall:** Embedded networking is shaped by constrained resources and physical environments, while industrial networking emphasizes predictable behavior, safety, and availability.

---

## 12.23 Network Protocol Analysis and Packet Engineering

Protocol analysis examines packet structures and communication behavior.

### Packet Analysis Objectives

- Understand protocol exchanges.
- Diagnose connectivity.
- Identify retransmissions.
- Investigate latency.
- Detect malformed traffic.
- Verify security controls.
- Validate application behavior.

### Packet Capture

A packet capture records network packets for offline or live analysis.

Common formats:

- PCAP.
- PCAPNG.

### Wireshark

Wireshark provides:

- Protocol dissection.
- Packet filtering.
- Stream reconstruction.
- Timing analysis.
- TCP analysis.
- TLS metadata inspection.
- Export and statistics.

### Display Filters

Examples:

```text
ip.addr == 192.168.1.10
tcp.port == 443
udp.port == 53
dns
http
tls
tcp.analysis.retransmission
```

### Capture Filters

Capture filters use a different syntax from Wireshark display filters.

Examples:

```text
host 192.168.1.10
port 443
tcp
udp
net 192.168.1.0/24
```

### TCP Stream Analysis

Investigate:

- SYN and SYN-ACK.
- Sequence numbers.
- Acknowledgments.
- Retransmissions.
- Duplicate ACKs.
- Window scaling.
- Zero windows.
- FIN and RST.
- RTT estimates.

### DNS Analysis

Investigate:

- Query names.
- Record types.
- Response codes.
- Query latency.
- Retries.
- Truncation.
- TCP fallback.
- Caching behavior.

### TLS Analysis

Investigate:

- ClientHello.
- ServerHello.
- Supported versions.
- Cipher suites.
- SNI.
- ALPN.
- Certificate chain.
- Handshake alerts.
- Session resumption.

Modern TLS encrypts application content, so packet captures may not expose HTTP payloads without authorized decryption material or endpoint instrumentation.

### Packet Engineering

Understanding packet construction is useful for:

- Protocol implementation.
- Embedded networking.
- Driver development.
- Network testing.
- Performance analysis.
- Security engineering.

Important details:

- Byte order.
- Header length.
- Checksums.
- Alignment.
- Padding.
- Fragmentation.
- Encapsulation.
- Extension headers.
- MTU constraints.

### Network Byte Order

Network protocols commonly use big-endian byte order for multi-byte numeric fields.

Host architectures may use different native byte orders, so conversion functions are often required.

**Recall:** Packet analysis connects protocol theory with actual wire behavior; always distinguish what the packet shows from what the application or remote system actually did.

---

## 12.24 Modern Networking Frontiers and SOTA

Networking continues to evolve around higher capacity, programmable infrastructure, edge computing, security, automation, and new transport architectures.

### 1. HTTP/3 and QUIC

QUIC changes the transport architecture of modern web communication.

Important advances:

- TLS 1.3 integration.
- Stream multiplexing.
- Reduced connection establishment latency in suitable cases.
- Connection migration.
- Better handling of independent streams.
- User-space transport implementation in many deployments.

### 2. IPv6 Adoption and Network Evolution

IPv6 enables a vastly larger address space and supports modern network architectures.

Ongoing challenges:

- Legacy IPv4 dependencies.
- Dual-stack complexity.
- Address management.
- Security policy consistency.
- Operational skills.
- Application compatibility.

### 3. Programmable Data Planes

Programmable networking allows operators to customize packet processing behavior.

Technologies:

- P4.
- eBPF.
- SmartNICs.
- Programmable switches.
- Data-plane development kits.

Potential applications:

- Custom forwarding.
- Network telemetry.
- Load balancing.
- Security enforcement.
- In-network computing.

### 4. eBPF Networking

eBPF enables verified programs to execute in selected kernel contexts.

Use cases:

- Packet filtering.
- Traffic control.
- Service load balancing.
- Network observability.
- Security policy enforcement.

Projects such as Cilium use eBPF for cloud-native networking and security.

### 5. Software-Defined Networking

SDN continues to influence:

- Enterprise networking.
- Data centers.
- WAN management.
- Cloud networking.
- Network automation.

Research and implementation challenges include controller resilience, scalability, policy correctness, and distributed control.

### 6. Network Function Virtualization

NFV replaces specialized network appliances with software-based network functions.

Applications:

- Virtual firewalls.
- Virtual routers.
- Virtual mobile-core functions.
- Software load balancers.
- Service chaining.

### 7. 5G Advanced and 6G Research

5G-Advanced and 6G research explore:

- AI-native network management.
- Integrated sensing and communication.
- Advanced spectrum use.
- Terahertz communication research.
- Satellite-terrestrial integration.
- Ultra-reliable low-latency communication.
- Network energy efficiency.
- Digital twins.

Many 6G capabilities remain research or standardization topics rather than broadly deployed services.

### 8. Wi-Fi 7 and Future WLANs

Wi-Fi 7 introduces capabilities such as:

- Multi-Link Operation.
- Wider channel bandwidths.
- Higher-order modulation.
- Improved scheduling and efficiency.

Actual performance depends on regulatory domains, channel conditions, device support, and access-point configuration.

### 9. Satellite Internet

Modern satellite networks increasingly use large constellations and inter-satellite links.

Important areas:

- Low Earth Orbit (LEO).
- Inter-satellite optical links.
- Beam steering.
- Handover.
- Spectrum coordination.
- Satellite-terrestrial integration.

### 10. Edge Computing

Edge computing places computation closer to data sources and users.

Benefits:

- Reduced latency.
- Lower backhaul traffic.
- Local autonomy.
- Improved data locality.
- Better support for real-time applications.

### 11. AI for Network Operations (AIOps)

AI can assist with:

- Anomaly detection.
- Traffic forecasting.
- Root-cause analysis.
- Capacity planning.
- Configuration recommendation.
- Predictive maintenance.
- Incident correlation.

Risks include:

- False positives.
- Model drift.
- Incomplete telemetry.
- Unsafe automated changes.
- Adversarial inputs.
- Poor explainability.

### 12. Intent-Based Networking

Intent-based networking translates high-level objectives into network configurations and continuously checks whether the desired state is maintained.

Example intent:

```text
Business Intent
      |
      v
Policy Translation
      |
      v
Network Configuration
      |
      v
Deployment
      |
      v
Telemetry and Verification
      |
      +----> Reconciliation
```

### 13. Confidential and Secure Networking

Emerging directions include:

- Post-quantum cryptography.
- Hardware-rooted network identity.
- Confidential computing connectivity.
- Secure service meshes.
- Automated certificate lifecycle management.
- Stronger supply-chain assurance.

Post-quantum migration involves cryptographic agility, hybrid key establishment, protocol compatibility, and performance considerations.

### 14. Quantum Networking

Quantum networking investigates the distribution and manipulation of quantum states between distant systems.

Research areas:

- Quantum key distribution.
- Quantum repeaters.
- Entanglement distribution.
- Quantum memories.
- Quantum network protocols.

Quantum networking is distinct from conventional encrypted IP networking and remains an emerging field.

### 15. Agentic Network Operations

Agentic systems may assist with:

- Topology discovery.
- Configuration analysis.
- Incident triage.
- Policy validation.
- Capacity planning.
- Change proposal generation.
- Controlled remediation.

Safe deployment requires:

- Explicit authorization boundaries.
- Read-only defaults.
- Human approval for high-impact changes.
- Configuration backups.
- Auditable action logs.
- Rollback mechanisms.
- Independent policy validation.
- Protection against malicious or misleading telemetry.

**Recall:** Modern networking is moving toward programmable, automated, AI-assisted, secure, and heterogeneous infrastructure while retaining the fundamental need for correct protocols and predictable failure handling.

---

## 12.25 Practical Laboratory and Mastery

Theoretical networking knowledge should be validated through packet inspection, configuration, controlled experiments, and troubleshooting.

All network testing should use systems and networks that are owned or explicitly authorized.

### Laboratory 1 — Network Interface Inspection

Explore:

- Interface names.
- MAC addresses.
- IP addresses.
- Link state.
- MTU.
- Interface counters.

Tools:

- `ip`
- `ifconfig`
- `ethtool`
- `ip link`

### Laboratory 2 — IP Addressing and Subnetting

Practice:

- IPv4 subnet calculations.
- CIDR.
- Private address ranges.
- IPv6 notation.
- Default gateways.
- Static addressing.

Tools:

- `ipcalc`
- `ip addr`
- `ip route`

### Laboratory 3 — DNS Investigation

Explore:

- A and AAAA records.
- MX records.
- CNAME.
- NS.
- TXT.
- Reverse lookups.
- Resolver behavior.

Tools:

- `dig`
- `nslookup`
- `resolvectl`

### Laboratory 4 — Routing and Connectivity

Explore:

- Routing tables.
- Default routes.
- Neighbor discovery.
- Traceroute.
- TTL behavior.
- Gateway reachability.

Tools:

- `ip route`
- `ip neigh`
- `ping`
- `traceroute`
- `mtr`

### Laboratory 5 — TCP and UDP

Explore:

- TCP handshake.
- Connection termination.
- Port states.
- UDP datagrams.
- Retransmissions.
- Socket states.

Tools:

- `ss`
- `nc`
- `tcpdump`
- Wireshark

### Laboratory 6 — HTTP and TLS

Explore:

- HTTP methods.
- Status codes.
- Headers.
- Persistent connections.
- TLS handshakes.
- Certificates.
- SNI.
- ALPN.

Tools:

- `curl`
- `openssl`
- Wireshark
- `testssl.sh`

### Laboratory 7 — Ethernet and VLANs

Explore:

- MAC learning.
- ARP.
- VLAN tagging.
- Access and trunk ports.
- STP.
- Link aggregation.

Use a managed switch or a virtual network lab.

### Laboratory 8 — Network Programming

Build or inspect:

- TCP client.
- TCP server.
- UDP client and server.
- Length-prefixed message framing.
- Timeout handling.
- Connection recovery.
- Nonblocking I/O.

Languages:

- C.
- Rust.
- Python.
- Go.

### Laboratory 9 — Packet Analysis

Capture and analyze:

- DNS query.
- TCP handshake.
- HTTP request.
- TLS handshake.
- Retransmission.
- ICMP response.

Tools:

- Wireshark.
- tcpdump.
- tshark.

### Laboratory 10 — Network Security

In a controlled lab:

- Configure firewall rules.
- Segment networks.
- Validate TLS certificates.
- Inspect security headers.
- Monitor network traffic.
- Test IDS alerts.
- Review exposed services.

Tools:

- nftables.
- Nmap.
- Zeek.
- Suricata.
- OpenSSL.

### Laboratory 11 — IoT and Embedded Networking

Explore:

- MQTT broker.
- Publisher and subscriber.
- QoS.
- TLS-enabled MQTT.
- Device reconnection.
- Message identifiers.
- Network failure recovery.
- Low-memory socket behavior.

Tools:

- Mosquitto.
- MQTT Explorer.
- Wireshark.
- Python MQTT clients.
- Embedded Linux or an MCU development board.

### Laboratory 12 — Network Automation

Explore:

- Configuration templates.
- SSH automation.
- API-based network configuration.
- Version-controlled configurations.
- Configuration validation.
- Automated backups.
- Change verification.

Tools:

- Ansible.
- Python.
- NetBox.
- Git.
- NETCONF/RESTCONF-capable lab devices.

### Laboratory 13 — Cloud Networking

Explore:

- VPC.
- Subnets.
- Route tables.
- Security groups.
- NAT.
- Load balancers.
- Private endpoints.
- Network policies.

Use a cloud sandbox or local virtualization lab.

### Laboratory 14 — Performance Analysis

Measure:

- Throughput.
- RTT.
- Packet loss.
- Jitter.
- TCP retransmissions.
- CPU utilization.
- Interface errors.

Tools:

- `iperf3`
- `ping`
- `mtr`
- `ss`
- `ethtool`
- Wireshark

### Suggested Practical Projects

1. **Network Diagnostic Toolkit:** Collect interface, IP, route, DNS, and connectivity information.
2. **TCP-Based File Transfer:** Implement framing, checksums, timeouts, and transfer recovery.
3. **MQTT IoT Telemetry Platform:** Build a publisher, broker, subscriber, and monitoring dashboard.
4. **Network Monitoring System:** Collect interface and service metrics and visualize them.
5. **Secure API Client:** Implement certificate validation, TLS, retries, and request correlation.
6. **Virtual Enterprise Network:** Design VLANs, routing, firewall zones, and monitoring.
7. **Embedded Network Gateway:** Connect serial or fieldbus devices to MQTT or HTTPS services.
8. **Network Security Monitoring Lab:** Integrate Zeek, Suricata, packet capture, and centralized logs.

### Mastery Checklist

- [ ] Explain network types and topologies.
- [ ] Compare OSI and TCP/IP models.
- [ ] Explain encapsulation and protocol data units.
- [ ] Understand physical transmission media.
- [ ] Explain Ethernet framing and MAC addressing.
- [ ] Understand switching, VLANs, and STP.
- [ ] Explain IPv4, IPv6, and CIDR.
- [ ] Perform subnetting calculations.
- [ ] Understand ARP and IPv6 Neighbor Discovery.
- [ ] Explain routing and longest-prefix matching.
- [ ] Compare static and dynamic routing.
- [ ] Understand OSPF and BGP concepts.
- [ ] Explain TCP and UDP.
- [ ] Understand TCP flow and congestion control.
- [ ] Explain QUIC and HTTP/3.
- [ ] Understand DNS, DHCP, HTTP, TLS, SSH, and MQTT.
- [ ] Identify network infrastructure devices.
- [ ] Understand Wi-Fi and wireless security.
- [ ] Explain NAT, VPN, QoS, and CDN concepts.
- [ ] Develop socket-based network applications.
- [ ] Handle partial I/O, framing, timeouts, and retries.
- [ ] Understand cloud and container networking.
- [ ] Use packet-capture and monitoring tools.
- [ ] Troubleshoot connectivity systematically.
- [ ] Understand network security architecture.
- [ ] Apply networking to payment and embedded systems.
- [ ] Understand programmable networking and modern frontiers.

---

## 12.26 Key Concepts — Quick Revision

| Concept | Essential Meaning |
| --- | --- |
| Network | Interconnected systems exchanging information |
| Protocol | Rules governing communication |
| Topology | Arrangement of network components |
| OSI | Seven-layer reference model |
| TCP/IP | Internet protocol architecture |
| Encapsulation | Adding protocol headers around data |
| Bandwidth | Communication capacity |
| Throughput | Actual transfer rate |
| Goodput | Useful application data rate |
| Latency | Communication delay |
| Jitter | Variation in delay |
| MTU | Maximum Transmission Unit |
| Ethernet | Common wired LAN technology |
| MAC Address | Link-layer interface identifier |
| Switch | Forwards frames using MAC information |
| VLAN | Logical Layer 2 network segment |
| STP | Prevents Layer 2 switching loops |
| ARP | IPv4-to-link-layer address resolution |
| IP | Logical addressing and packet forwarding |
| IPv4 | 32-bit Internet addressing |
| IPv6 | 128-bit Internet addressing |
| CIDR | Classless prefix-based addressing |
| NAT | Network Address Translation |
| Router | Forwards packets between networks |
| Routing | Determines network paths |
| OSPF | Link-state interior routing protocol |
| BGP | Interdomain path-vector routing protocol |
| ICMP | Network control and diagnostic protocol |
| TCP | Reliable ordered byte-stream transport |
| UDP | Connectionless datagram transport |
| QUIC | Secure multiplexed transport over UDP |
| Port | Transport-layer application endpoint identifier |
| DNS | Domain Name System |
| DHCP | Dynamic Host Configuration Protocol |
| HTTP | Web application protocol |
| HTTPS | HTTP protected by TLS |
| TLS | Secure transport protocol |
| SSH | Secure remote access protocol |
| MQTT | Lightweight publish-subscribe protocol |
| VPN | Protected logical network connectivity |
| Firewall | Network traffic policy enforcement |
| IDS | Intrusion Detection System |
| IPS | Intrusion Prevention System |
| QoS | Traffic classification and treatment |
| CDN | Distributed content delivery infrastructure |
| SDN | Software-Defined Networking |
| NFV | Network Function Virtualization |
| VXLAN | Layer 2 overlay over Layer 3 |
| eBPF | Programmable and verified kernel execution technology |
| CNI | Container Network Interface |
| RPC | Remote Procedure Call |
| gRPC | High-performance RPC framework |
| Socket | Application communication endpoint |
| Packet Capture | Recording network traffic for analysis |
| AIOps | AI-assisted IT and network operations |

**Core principle:** Networking enables distributed computation by defining how systems identify one another, exchange data, select paths, manage delivery, secure communication, and recover from failure.

---

## 12.27 Transition to the Next Topic

**Next: 13 · DISTRIBUTED SYSTEMS**

Networking provides the communication foundation for distributed systems. Distributed systems examine how independent computers coordinate and behave as a unified service despite latency, partial failures, concurrency, and inconsistent views of state.

The next topic will cover:

- Distributed-system foundations and architectures.
- Client-server, peer-to-peer, and microservices.
- Time, clocks, and event ordering.
- Logical clocks and vector clocks.
- Distributed coordination and consensus.
- Replication and consistency models.
- Partitioning and sharding.
- Fault tolerance and failure detection.
- Distributed transactions and sagas.
- Message delivery and idempotency.
- CAP and PACELC considerations.
- Distributed databases and storage.
- Service discovery and orchestration.
- Observability and reliability engineering.
- Modern distributed computing and agentic systems.
