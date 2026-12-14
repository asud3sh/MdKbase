# **Volume IV — Networking Engineering**

## **Chapter 04 — OSI and TCP/IP Reference Models and Protocol Architecture**



Chapter 04

Volume IV

Network Architecture · Protocol Engineering · Layered Communication



# **1. Introduction to Network Protocol Architecture**

A computer network is not a single technology. It is a coordinated system of hardware, software, communication protocols, addressing mechanisms, transmission media, and distributed services.

Consider sending an HTTP request from a laptop to a remote server.

Several different systems must cooperate:

1. The application creates an HTTP request.
2. The transport layer provides communication between application endpoints.
3. The network layer determines how packets reach the destination.
4. The data-link layer handles communication across the local link.
5. The physical layer transmits electrical, optical, or radio signals.
6. Intermediate network devices forward the information.
7. The destination reconstructs the original request.

The complexity becomes manageable when communication responsibilities are divided into layers.

This is the fundamental idea behind layered network architecture.

## **1.1 What is a network protocol?**

A network protocol is a defined set of rules governing communication between entities.

A protocol generally specifies:

- Message formats.
- Message types.
- Field meanings.
- Communication sequences.
- State transitions.
- Error handling.
- Timing requirements.
- Addressing conventions.
- Security requirements.
- Recovery behavior.

For example, TCP defines mechanisms for reliable, ordered byte-stream delivery between endpoints.

HTTP defines application-level request and response semantics.

IP defines packet addressing and forwarding behavior.

Ethernet defines link-layer framing and physical-layer technologies.

These protocols perform different responsibilities but cooperate to deliver application data.

## **1.2 Protocol versus service versus interface**

These three concepts are closely related but should not be confused.

**Protocol:** Rules governing communication between peer entities.

**Service:** Functionality that one layer provides to the layer above it.

**Interface:** The boundary through which a layer accesses the service provided by another layer.

Conceptually:

```
           HOST A                         HOST B

+----------------------+          +----------------------+
| Application Layer    |          | Application Layer    |
+----------+-----------+          +-----------+----------+
           |                                  ^
           | Service                          |
           v                                  |
+----------------------+          +----------------------+
| Transport Layer      |<-------->| Transport Layer      |
+----------+-----------+ Protocol +-----------+----------+
           |                                  ^
           v                                  |
+----------------------+          +----------------------+
| Network Layer        |<-------->| Network Layer        |
+----------+-----------+ Protocol +-----------+----------+
           |                                  ^
           v                                  |
+----------------------+          +----------------------+
| Link Layer           |<-------->| Link Layer           |
+----------+-----------+ Protocol +-----------+----------+
           |                                  ^
           v                                  |
+----------------------+          +----------------------+
| Physical Layer       |==========| Physical Layer       |
+----------------------+          +----------------------+
```

Peer layers communicate logically through their protocols.

Actual data moves downward through the sender's stack, across the communication medium, and upward through the receiver's stack.

# **2. Origins and Purpose of Layered Architecture**

Before standardized networking architectures, different manufacturers implemented incompatible communication systems.

A system developed by one organization might not communicate easily with another organization's equipment.

The industry needed:

- Common communication rules.
- Interoperable protocols.
- Standardized interfaces.
- Modular implementations.
- Independent technological evolution.
- Clear separation of responsibilities.

Layered architectures helped address these requirements.

## **2.1 Why networking needs layers**

Imagine developing a complete communication system as one enormous software and hardware component.

A change in Ethernet technology might require changes throughout the application software.

A modification to an application protocol might affect routing or physical transmission.

This would create tightly coupled systems.

Layering reduces this coupling.

For example:

```
Application
    |
Transport
    |
Network
    |
Data Link
    |
Physical
```

The application can generally operate without knowing whether the underlying network uses:

- Ethernet.
- Wi-Fi.
- Fiber.
- Cellular networking.
- Satellite communication.

Similarly, an application can use TCP or UDP without needing to implement Ethernet signaling itself.

## **2.2 Core benefits of layering**

| Benefit          | Engineering value                                                 |
| ---------------- | ----------------------------------------------------------------- |
| Modularity       | Each layer has defined responsibilities                           |
| Interoperability | Independent implementations can communicate                       |
| Abstraction      | Upper layers do not need every lower-layer detail                 |
| Maintainability  | Individual components can be modified independently               |
| Reusability      | Protocols and services can support multiple applications          |
| Troubleshooting  | Problems can be investigated layer by layer                       |
| Scalability      | New technologies can be introduced without redesigning everything |
| Standardization  | Organizations can agree on protocol boundaries                    |

## **2.3 Limitations of layered architecture**

Layering is useful, but it is not perfect.

Common limitations include:

- Additional processing overhead.
- Repeated metadata and headers.
- Duplication of certain functions.
- Difficulty optimizing across layers.
- Cross-layer dependencies.
- Security concerns involving assumptions at layer boundaries.

Modern systems sometimes use cross-layer optimization.

For example, wireless applications may need information about link conditions to adapt their transmission strategies.

However, cross-layer optimization should be designed carefully because it can weaken modularity and portability.

# **3. The OSI Reference Model**

ISO/IEC 7498-1

The Open Systems Interconnection (OSI) reference model was developed through international standardization efforts to provide a conceptual framework for communication between open systems.

It defines seven layers.

[OSI model explained: The 7 OSI Layers (Layer-by-Layer) With Real-World Examples](https://images.openai.com/static-rsc-4/06Zl5vjMDEKWTMaQ-D38YwOqpKvCbyaO9hXXiv6B4UAekKd8hTjkJUIBLkPUNCaO1Qtijlzd-zsuMi_1ktPwq8MioeAmbqRD8e9ozCIF-gR3fiW7qBIDeF2WVPTzA8mfomeXILBb7aEOfiI3IFOh3EU-CQBl5kLSbWK8JZWwkOE?purpose=inline)

[netalith.com](https://netalith.com/blogs/networking-fundamentals/osi-model-explained-layer-by-layer-real-world-examples?utm_source=chatgpt.com)

## **3.1 Overview of the seven layers**

## **OSI reference model**

## **7**

**Application**

Network services for applications

## **6**

**Presentation**

Data representation, encoding, encryption

## **5**

**Session**

Session establishment and coordination

## **4**

**Transport**

End-to-end transport and segmentation

## **3**

**Network**

Logical addressing and routing

## **2**

**Data Link**

Frames, MAC addressing and link access

## **1**

**Physical**

Bits, signals and transmission media

Each layer provides services to the layer above and relies on services from the layer below.

## **3.2 Layer 1 — Physical Layer**

The physical layer handles the transmission of raw bits across a physical communication medium.

Its responsibilities include:

- Electrical signaling.
- Optical signaling.
- Radio-frequency signaling.
- Voltage and current characteristics.
- Signal timing.
- Bit synchronization.
- Connector specifications.
- Transmission media.
- Physical data rates.
- Modulation and encoding mechanisms.

Examples of technologies and specifications:

- Ethernet PHY specifications.
- Optical fiber transmission.
- Radio interfaces.
- Physical connectors.
- Electrical signaling standards.
- Wi-Fi radio transmission.

Typical devices and components:

- Repeaters.
- Hubs.
- Transceivers.
- PHY chips.
- Cables.
- Antennas.
- Optical modules.

Example:

A 1000BASE-T Ethernet PHY converts data into electrical signaling across twisted-pair copper cable.

The physical layer does not interpret an IP address or understand an HTTP request.

Its concern is the physical representation and transmission of information.

## **3.3 Layer 2 — Data Link Layer**

The data-link layer provides communication over an individual link or link-layer network.

Its responsibilities include:

- Framing.
- Link-layer addressing.
- Medium access control.
- Frame validation.
- Error detection.
- Link-level flow control in some technologies.
- VLAN tagging.
- Switching and bridging.

Examples:

- Ethernet.
- IEEE 802.11 MAC.
- Point-to-Point Protocol (PPP).
- VLAN tagging under IEEE 802.1Q.

Important data-link concepts:

**Frame:** A data-link protocol unit containing a header, payload, and often a trailer.

**MAC address:** A link-layer address used in technologies such as Ethernet and Wi-Fi.

**Switching:** Forwarding frames between interfaces based on link-layer information.

Typical devices:

- Ethernet switches.
- Wireless access points.
- Network interface controllers.
- Bridges.

Example:

A laptop sends an Ethernet frame to the MAC address of its default gateway.

The Ethernet switch examines the destination MAC address and forwards the frame through the appropriate port.

It does not need to understand the application's HTTP request.

## **3.4 Layer 3 — Network Layer**

The network layer enables communication across interconnected networks.

Its responsibilities include:

- Logical addressing.
- Packet forwarding.
- Routing.
- Path selection.
- Packet lifetime management.
- Fragmentation behavior where supported.
- Network-level error reporting through supporting protocols.

Examples:

- IPv4.
- IPv6.
- ICMP.
- Routing protocols such as OSPF and BGP.

Important concepts:

**IP address:** A logical address associated with a network interface.

**Packet:** A network-layer protocol data unit.

**Router:** A device that forwards packets between networks.

Example:

A server at `203.0.113.20` is located on a remote network.

The sender determines that the destination is not on its local subnet and sends the packet toward its default gateway.

Routers then forward the packet toward the destination network.

## **3.5 Layer 4 — Transport Layer**

The transport layer provides communication between application processes on different hosts.

Its responsibilities may include:

- Segmentation.
- Reassembly.
- Port addressing.
- Multiplexing and demultiplexing.
- Reliability.
- Flow control.
- Congestion control.
- Connection establishment and termination.

Important protocols:

- TCP.
- UDP.
- QUIC is implemented over UDP but provides transport-like services above the UDP layer.
- SCTP.

Example:

An HTTP application establishes a TCP connection to a remote server using port 443.

TCP manages sequence numbers, acknowledgments, retransmissions, and ordered delivery.

UDP, in contrast, provides datagram delivery without TCP's built-in reliable ordered byte-stream mechanism.

## **3.6 Layer 5 — Session Layer**

The session layer concerns the establishment, management, and termination of communication sessions between applications.

Conceptual responsibilities include:

- Session establishment.
- Session coordination.
- Dialog control.
- Synchronization points.
- Session recovery concepts.

In practical modern networking, session functionality is frequently implemented within application protocols, libraries, or other layers.

Examples of systems with session-related behavior include:

- Remote Procedure Call systems.
- Application session protocols.
- Database connection sessions.
- Authentication sessions.

Important distinction:

An HTTP application session is not automatically equivalent to the OSI Session Layer.

The OSI model provides a conceptual classification, not a strict mapping of every modern implementation.

## **3.7 Layer 6 — Presentation Layer**

The presentation layer concerns the representation and interpretation of information.

Its conceptual responsibilities include:

- Character encoding.
- Data serialization.
- Data format conversion.
- Compression.
- Encryption and decryption.
- Representation compatibility.

Examples:

- UTF-8.
- JSON.
- XML.
- ASN.1.
- Protocol Buffers.
- JPEG.
- CBOR.
- Serialization formats.

For example, two systems might use different internal representations for numbers and text.

A common external representation allows them to exchange information consistently.

TLS encryption is often conceptually associated with the presentation layer in simplified OSI explanations, but actual TLS implementations operate between application protocols and transport services, with modern versions commonly integrated closely into application stacks.

## **3.8 Layer 7 — Application Layer**

The application layer provides network functionality directly used by application software.

Examples:

- HTTP.
- HTTPS.
- DNS.
- SMTP.
- IMAP.
- SSH.
- FTP.
- DHCP.
- MQTT.
- AMQP.
- NTP.
- SNMP.

Its responsibilities include:

- Application request and response semantics.
- Resource identification.
- Service discovery.
- Authentication mechanisms.
- Application-level error handling.
- Application data exchange.

Example:

An HTTP client requests:

```
GET /api/v1/transactions HTTP/1.1
Host: api.example.com
Accept: application/json
```

The application protocol defines the meaning of this request.

The transport layer provides the underlying communication mechanism.

# **4. The TCP/IP Reference Architecture**

The TCP/IP architecture is the practical foundation of the modern Internet.

It developed through the work of the United States Department of Defense's ARPANET research program and subsequent Internet engineering efforts.

Unlike the seven-layer OSI reference model, TCP/IP is commonly represented using four layers.

## **4.1 Four-layer TCP/IP model**

## **TCP/IP architecture**

## **4. Application**

HTTP · DNS · SMTP · SSH · MQTT · DHCP

## **3. Transport**

TCP · UDP · transport services over QUIC

## **2. Internet**

IPv4 · IPv6 · ICMP

## **1. Network Access**

Ethernet · Wi-Fi · PPP · Physical transmission

Different textbooks and standards discussions sometimes use a five-layer teaching model, separating the physical and data-link layers.

Both representations are useful.

## **4.2 Application layer**

The TCP/IP application layer combines the functions commonly associated with OSI:

- Application.
- Presentation.
- Session.

It includes protocols used by applications to exchange information.

Examples:

| Protocol | Purpose               |
| -------- | --------------------- |
| HTTP     | Web communication     |
| DNS      | Name resolution       |
| SMTP     | Email transmission    |
| SSH      | Secure remote access  |
| MQTT     | Lightweight messaging |
| DHCP     | Network configuration |
| NTP      | Time synchronization  |
| SNMP     | Network management    |

## **4.3 Transport layer**

Provides process-to-process communication.

The most important protocols are:

- TCP.
- UDP.

The transport layer uses port numbers to identify application endpoints.

For example:

```
Source:
IP       = 192.0.2.10
Port     = 51000

Destination:
IP       = 203.0.113.20
Port     = 443
```

The destination port identifies the service endpoint on the remote host.

## **4.4 Internet layer**

Provides logical addressing and packet delivery across interconnected networks.

Its core protocol is IP.

Important concepts:

- IP addressing.
- Routing.
- Packet forwarding.
- Time To Live (TTL) in IPv4.
- Hop Limit in IPv6.
- Fragmentation rules.
- ICMP error reporting.

## **4.5 Network access layer**

This layer provides access to the local transmission network.

It covers functions such as:

- Framing.
- MAC addressing.
- Media access.
- Physical transmission.

Examples include Ethernet and Wi-Fi.

# **5. OSI and TCP/IP Mapping**

The two models are related but not identical.

| OSI                    | TCP/IP         | Typical technologies                   |
| ---------------------- | -------------- | -------------------------------------- |
| Layer 7 — Application  | Application    | HTTP, DNS, SMTP, MQTT                  |
| Layer 6 — Presentation | Application    | UTF-8, JSON, serialization, encryption |
| Layer 5 — Session      | Application    | Session management, RPC mechanisms     |
| Layer 4 — Transport    | Transport      | TCP, UDP                               |
| Layer 3 — Network      | Internet       | IPv4, IPv6, ICMP                       |
| Layer 2 — Data Link    | Network Access | Ethernet, Wi-Fi MAC                    |
| Layer 1 — Physical     | Network Access | Copper, fiber, radio                   |

An important engineering rule:

**Do not force every protocol into exactly one OSI layer.**

Some technologies provide functions across multiple conceptual layers.

Examples:

- TLS provides cryptographic protection above TCP or another transport mechanism.
- ARP connects IPv4 addressing with link-layer addressing.
- QUIC operates over UDP while implementing substantial transport functionality.
- VPN protocols can encapsulate packets at different architectural levels.

Layer models are analytical tools, not immutable descriptions of every implementation.

# **6. Protocol Data Units (PDUs)**

A Protocol Data Unit is the unit of information exchanged or processed at a particular protocol layer.

Different layers use different terminology.

| Layer       | Common PDU                    |
| ----------- | ----------------------------- |
| Application | Message or data               |
| Transport   | Segment (TCP), datagram (UDP) |
| Network     | Packet                        |
| Data Link   | Frame                         |
| Physical    | Bits or symbols               |

Terminology can vary by protocol and educational convention.

## **6.1 PDU structure**

Consider an HTTP message sent using TCP over IPv4 and Ethernet.

The logical structure is:

```
+--------------------------------------+
| Ethernet Header                      |
+--------------------------------------+
| IPv4 Header                           |
+--------------------------------------+
| TCP Header                            |
+--------------------------------------+
| HTTP Application Data                 |
+--------------------------------------+
| Ethernet Frame Check Sequence         |
+--------------------------------------+
```

Each protocol adds its own control information.

## **6.2 Application message**

Example:

```
POST /api/v1/payments HTTP/1.1
Host: payment.example.com
Content-Type: application/json

{
  "amount": 1500,
  "currency": "NPR"
}
```

The application creates the message and gives it to the transport mechanism.

## **6.3 Transport segment**

TCP adds a header containing fields such as:

- Source port.
- Destination port.
- Sequence number.
- Acknowledgment number.
- Header length.
- Control flags.
- Receive window.
- Checksum.
- Options.

Simplified:

```
+---------------------------+
| Source Port               |
+---------------------------+
| Destination Port          |
+---------------------------+
| Sequence Number           |
+---------------------------+
| Acknowledgment Number     |
+---------------------------+
| Flags / Window / Checksum |
+---------------------------+
| Application Data          |
+---------------------------+
```

## **6.4 Network packet**

IPv4 adds information such as:

- Source IP address.
- Destination IP address.
- TTL.
- Protocol identifier.
- Header checksum.
- Fragmentation-related fields.

Simplified:

```
+---------------------------+
| IPv4 Header               |
|                           |
| Source IP                 |
| Destination IP            |
| TTL                       |
| Protocol                  |
+---------------------------+
| TCP Segment               |
+---------------------------+
```

## **6.5 Data-link frame**

Ethernet adds:

- Destination MAC address.
- Source MAC address.
- EtherType or length field.
- Optional VLAN tagging.
- Frame Check Sequence (FCS).

Simplified Ethernet II frame:

```
+---------------------------+
| Destination MAC           |
+---------------------------+
| Source MAC                |
+---------------------------+
| EtherType                 |
+---------------------------+
| Network Packet            |
+---------------------------+
| Frame Check Sequence      |
+---------------------------+
```

The preamble and Start Frame Delimiter are transmitted as part of Ethernet's physical framing process but are not generally counted as fields of the Ethernet MAC frame itself.

# **7. Encapsulation and Decapsulation**

Encapsulation is the process of adding protocol-specific information as data moves down the communication stack.

Decapsulation is the reverse process at the receiver.

## **7.1 Encapsulation**

```
Application
    |
    | HTTP Message
    v
+----------------------+
| TCP Header           |
| HTTP Message         |
+----------------------+
    |
    | TCP Segment
    v
+----------------------+
| IPv4 Header          |
| TCP Segment          |
+----------------------+
    |
    | IP Packet
    v
+----------------------+
| Ethernet Header      |
| IP Packet            |
| Ethernet FCS         |
+----------------------+
    |
    | Ethernet Frame
    v
Physical Transmission
```

Each layer adds its own header or trailer where applicable.

## **7.2 Decapsulation**

At the receiver:

```
Physical Signal
      |
      v
Ethernet Frame
      |
      v
IP Packet
      |
      v
TCP Segment
      |
      v
HTTP Message
      |
      v
Application Processing
```

Each layer interprets its corresponding protocol information and passes the remaining payload upward.

## **7.3 Header nesting**

A useful conceptual representation is:

```
+--------------------------------------------------+
| Ethernet Frame                                   |
|                                                  |
| +----------------------------------------------+ |
| | IP Packet                                    | |
| |                                              | |
| | +------------------------------------------+ | |
| | | TCP Segment                              | | |
| | |                                          | | |
| | | +--------------------------------------+ | | |
| | | | HTTP Message                         | | | |
| | | +--------------------------------------+ | | |
| | +------------------------------------------+ | |
| +----------------------------------------------+ |
+--------------------------------------------------+
```

This nested structure is one of the most important ideas in network engineering.

# **8. Addressing Across Networking Layers**

Communication requires several different forms of addressing.

A common mistake is to assume that an IP address alone identifies every communication endpoint.

In reality, different layers use different identifiers for different purposes.

## **8.1 Physical identifiers**

At the physical layer, communication uses physical signaling characteristics.

Examples:

- Voltage levels.
- Signal timing.
- Radio frequencies.
- Optical wavelengths.

There is no universal physical-layer equivalent of an IP address.

## **8.2 MAC addresses**

MAC addresses identify interfaces within link-layer technologies.

Example:

```
00:1A:2B:3C:4D:5E
```

For Ethernet, a MAC address is commonly represented as a 48-bit value.

Its scope is link-layer delivery rather than global Internet routing.

## **8.3 IP addresses**

IP addresses provide logical addressing across interconnected networks.

IPv4 example:

```
192.0.2.10
```

IPv6 example:

```
2001:db8:100::10
```

Routers use destination IP addresses and routing information to determine packet forwarding behavior.

## **8.4 Transport ports**

Ports identify transport-layer communication endpoints.

Examples:

- TCP 443: commonly used for HTTPS.
- UDP 53: commonly used for DNS queries.
- TCP 22: commonly used for SSH.

A port is not a physical connector and is not the same thing as an IP address.

## **8.5 Application identifiers**

Application protocols introduce their own identifiers.

Examples:

- HTTP hostnames.
- URL paths.
- MQTT topic names.
- Database names.
- RPC service names.
- Resource identifiers.

Example:

```
https://api.example.com/v1/payments
```

This contains several distinct elements:

| Element           | Meaning                           |
| ----------------- | --------------------------------- |
| `https`           | Application scheme                |
| `api.example.com` | Hostname                          |
| `/v1/payments`    | Resource path                     |
| TCP port 443      | Conventional HTTPS transport port |

## **8.6 Addressing hierarchy**

```
Application
    |
    | Hostname / Resource / Topic
    v
Transport
    |
    | Port Number
    v
Network
    |
    | IP Address
    v
Data Link
    |
    | MAC Address
    v
Physical
    |
    | Electrical / Optical / Radio Signal
```

These identifiers cooperate but are not interchangeable.

# **9. Connection-Oriented and Connectionless Communication**

Network communication can be classified according to how communication state is established and maintained.

## **9.1 Connection-oriented communication**

A connection-oriented protocol establishes logical communication state before or during data exchange.

TCP is the most familiar example.

Its major characteristics include:

- Connection establishment.
- Sequence numbering.
- Acknowledgments.
- Ordered byte-stream delivery.
- Retransmission.
- Flow control.
- Congestion control.
- Connection termination.

TCP does not guarantee successful delivery under every possible failure condition. It provides reliability mechanisms within the limits of the underlying network and connection lifetime.

## **9.2 TCP connection establishment**

A conventional TCP three-way handshake:

```
Client                         Server
  |                               |
  | -------- SYN ---------------->|
  |                               |
  |<------- SYN + ACK -------------|
  |                               |
  | -------- ACK ---------------->|
  |                               |
  |       Connection Ready        |
```

The handshake establishes initial connection state and sequence-number synchronization.

## **9.3 Connectionless communication**

Connectionless protocols transmit individual messages without requiring a transport-layer connection to be established first.

UDP is the standard example.

Characteristics:

- No transport handshake.
- Datagram-based communication.
- No built-in guarantee of delivery.
- No built-in ordering guarantee.
- No TCP-style retransmission.
- Lower protocol overhead.

UDP is useful for:

- Real-time communication.
- DNS.
- Streaming.
- Online gaming.
- Telemetry.
- Applications that implement their own reliability mechanisms.

## **9.4 Comparison**

| Property                 | TCP                             | UDP                                  |
| ------------------------ | ------------------------------- | ------------------------------------ |
| Connection establishment | Yes                             | No                                   |
| Data model               | Byte stream                     | Datagram                             |
| Ordering                 | Preserved for delivered data    | Not guaranteed                       |
| Built-in retransmission  | Yes                             | No                                   |
| Flow control             | Yes                             | No                                   |
| Congestion control       | Yes                             | Not built into UDP itself            |
| Message boundaries       | Not preserved                   | Preserved                            |
| Common use               | Web applications, file transfer | DNS, real-time media, QUIC transport |

## **9.5 Important exception: QUIC**

QUIC is a modern transport protocol that operates over UDP.

It implements features such as:

- Reliable streams.
- Congestion control.
- Encryption integration.
- Connection establishment.
- Multiplexed streams.
- Connection migration.

QUIC demonstrates why a protocol cannot always be classified by simply observing the protocol immediately beneath it.

Although it uses UDP packets, QUIC provides transport services beyond UDP's basic datagram behavior.

# **10. Network Devices and Their Architectural Roles**

Different networking devices primarily operate at different layers.

However, modern devices frequently implement functions across several layers.

| Device                | Typical layers       | Primary function                        |
| --------------------- | -------------------- | --------------------------------------- |
| Repeater              | Physical             | Regenerates signals                     |
| Hub                   | Physical             | Repeats signals across ports            |
| Bridge                | Data Link            | Connects link-layer segments            |
| Ethernet switch       | Data Link            | Forwards frames                         |
| Router                | Network              | Forwards IP packets                     |
| Layer 3 switch        | Data Link / Network  | Switching and routing                   |
| Firewall              | Multiple             | Enforces traffic policy                 |
| Load balancer         | Multiple             | Distributes traffic                     |
| Proxy                 | Application          | Intermediates application communication |
| Wireless access point | Physical / Data Link | Provides wireless link access           |
| Gateway               | Multiple             | Connects systems or protocols           |

## **10.1 Switch operation**

A traditional Ethernet switch learns source MAC addresses and associates them with switch ports.

Simplified forwarding logic:

```
Incoming Ethernet Frame
          |
          v
Read Source MAC Address
          |
          v
Update MAC Address Table
          |
          v
Read Destination MAC
          |
          v
+---------------------------+
| Is destination known?     |
+-------------+-------------+
              |
        +-----+-----+
        |           |
       Yes          No
        |           |
        v           v
 Forward to     Flood within
 learned port   relevant VLAN
```

Broadcast and certain multicast frames have different forwarding behavior.

## **10.2 Router operation**

A router examines the destination IP address and consults its forwarding information.

```
Incoming IP Packet
        |
        v
Read Destination IP
        |
        v
Perform Routing Lookup
        |
        v
Select Next Hop
        |
        v
Select Egress Interface
        |
        v
Update Link-Layer Encapsulation
        |
        v
Transmit Packet
```

A router normally does not preserve the same Ethernet header end-to-end.

At every routed link, a new link-layer frame is constructed for the next hop.

The IP packet generally remains logically addressed to its original destination, although some network functions such as NAT can modify addressing information.

# **11. Protocol Stacks in Real Systems**

A protocol stack is an implementation of communication protocols working together.

Modern operating systems include sophisticated protocol stacks.

## **11.1 Linux networking stack**

A simplified Linux networking architecture:

```
+---------------------------------------+
| Applications                         |
| Browser / SSH / Python / Rust / etc.  |
+------------------+--------------------+
                   |
                   v
+---------------------------------------+
| Socket API                            |
+------------------+--------------------+
                   |
                   v
+---------------------------------------+
| TCP / UDP                             |
+------------------+--------------------+
                   |
                   v
+---------------------------------------+
| IP / Routing / Netfilter              |
+------------------+--------------------+
                   |
                   v
+---------------------------------------+
| Network Device Subsystem              |
+------------------+--------------------+
                   |
                   v
+---------------------------------------+
| Device Driver                         |
+------------------+--------------------+
                   |
                   v
+---------------------------------------+
| NIC / PHY / Transmission Medium       |
+---------------------------------------+
```

This is a conceptual simplification. Actual Linux packet processing includes additional subsystems, queues, hooks, hardware offloads, and optional accelerated paths.

## **11.2 Application interaction**

A Python application might create a TCP connection:

```
import socketsock = socket.socket(    socket.AF_INET,    socket.SOCK_STREAM)sock.connect(("example.com", 443))
```

The application interacts with the socket API.

It does not manually implement Ethernet framing, IP routing, or physical signaling.

The operating system provides these services.

## **11.3 Rust networking example**

Using Rust's standard library:

```
use std::net::TcpStream;

fn main() -> std::io::Result<()> {
    let stream = TcpStream::connect(
        "example.com:443"
    )?;

    println!("Connected: {:?}", stream.peer_addr()?);

    Ok(())
}
```

This establishes a TCP connection.

It does not itself perform TLS negotiation or HTTP communication.

Those are separate protocol functions implemented through additional libraries or application code.

## **11.4 Why this abstraction matters**

Developers can build:

- HTTP clients.
- Payment gateways.
- MQTT services.
- Database drivers.
- Distributed applications.
- Microservices.

Without reimplementing the physical and network layers.

However, a systems engineer must still understand the lower layers to diagnose:

- Connection timeouts.
- MTU problems.
- Packet loss.
- DNS failures.
- Routing errors.
- TLS handshake problems.
- Network congestion.

# **12. MTU, MSS, and Packet Fragmentation**

Layered networking introduces an important issue: each layer has size constraints.

## **12.1 Maximum Transmission Unit**

The Maximum Transmission Unit (MTU) is the maximum network-layer packet size that can be carried in a particular link-layer payload.

For conventional Ethernet, the default IP MTU is commonly 1500 bytes.

The Ethernet frame itself includes additional headers and a trailer.

## **12.2 TCP Maximum Segment Size**

The Maximum Segment Size (MSS) is the maximum amount of TCP application data carried in one TCP segment, excluding the TCP and IP headers.

For a conventional IPv4 path with a 1500-byte MTU and no IP or TCP options:

\\[ MSS=1500-20-20 \\]

\\[ \boxed{MSS=1460\text{ bytes}} \\]

For conventional IPv6 with a 1500-byte MTU and a basic IPv6 and TCP header:

\\[ MSS=1500-40-20 \\]

\\[ \boxed{MSS=1440\text{ bytes}} \\]

Options and extension headers can change the available payload size.

## **12.3 IPv4 fragmentation**

IPv4 permits fragmentation under defined conditions.

A router may fragment a packet if fragmentation is permitted and the outgoing link MTU requires it.

The receiving host reassembles the fragments.

Fragmentation can increase complexity and reduce performance.

## **12.4 IPv6 fragmentation**

IPv6 routers do not fragment packets in transit.

The source uses Path MTU Discovery and can create fragments using the IPv6 Fragment extension header when required.

This distinction is important when designing IPv6 networks and troubleshooting MTU problems.

## **12.5 Path MTU Discovery**

Path MTU Discovery identifies the largest packet that can traverse a path without requiring fragmentation.

Incorrect filtering of ICMP messages can interfere with Path MTU Discovery and create difficult-to-diagnose connectivity failures.

This is one reason why indiscriminately blocking ICMP is poor network engineering.

# **13. Standards, Specifications, and Protocol Governance**

Networking depends on international and industry standards.

Different organizations develop standards for different aspects of communication.

| Organization | Primary responsibility                              |
| ------------ | --------------------------------------------------- |
| ISO          | International standards, including OSI architecture |
| ITU-T        | Telecommunications standards                        |
| IEEE         | LAN/MAN technologies and Ethernet                   |
| IETF         | Internet protocols and architecture                 |
| IANA         | Protocol parameter and identifier coordination      |
| ICANN        | Coordination of the global DNS namespace            |
| 3GPP         | Cellular telecommunications standards               |
| W3C          | Web technologies                                    |
| ETSI         | Telecommunications and digital technology standards |

## **13.1 RFC documents**

The IETF publishes many Internet-related specifications as RFC documents.

RFC stands for Request for Comments.

RFCs describe:

- Protocol specifications.
- Operational practices.
- Architectural principles.
- Experimental proposals.
- Informational documents.

Not every RFC is an Internet Standard.

Some are informational, experimental, or historic.

## **13.2 Standards-track specifications**

A protocol may progress through formal standards processes.

Engineers should understand the difference between:

- An Internet-Draft.
- A published RFC.
- A standards-track specification.
- An experimental specification.
- An implementation-specific extension.

## **13.3 Why standards matter**

Without standards, different vendors could implement incompatible networking technologies.

Standards provide common technical contracts.

For example:

- IEEE 802.3 defines Ethernet technologies.
- IEEE 802.11 defines wireless LAN technologies.
- RFC 791 originally specified IPv4.
- RFC 8200 specifies IPv6.
- RFC 9293 specifies TCP.

# **14. Practical Protocol Analysis with Wireshark**

Wireshark is a protocol analyzer used to inspect packets and understand communication behavior.

It is particularly valuable when studying encapsulation and decapsulation.

[Wireshark - Ethernet and ARP](https://images.openai.com/static-rsc-4/INHfP9ZLxmf-dKs1Mcwiv8CgGOSb8gICE3HarRSbygKsECdysVYQ7OM1HmgNxRRlWR8VVNT9vnr1MCEJxwLzNjo3oeTbQnPuA8-SDzLBR_6uN-S-3j02Wl76n02M-Ig50mgKdFAw4lUIvCPNuNABMBMPLPVf_6whhQhIIPrfyWU?purpose=inline)

[imada.sdu.dk](https://imada.sdu.dk/~jamik/dm557-19/wireshark/wireshark-arp.html?utm_source=chatgpt.com)

## **14.1 Capturing packets**

On Linux, list interfaces:

```
ip link show
```

Capture traffic with tcpdump:

```
sudo tcpdump -i eth0
```

Capture a limited number of packets:

```
sudo tcpdump -i eth0 -c 100
```

Save packets to a file:

```
sudo tcpdump -i eth0 -w capture.pcap
```

Read a capture:

```
tcpdump -r capture.pcap
```

## **14.2 Useful Wireshark display filters**

| Filter                  | Purpose                           |
| ----------------------- | --------------------------------- |
| `eth`                   | Ethernet frames                   |
| `ip`                    | IPv4 packets                      |
| `ipv6`                  | IPv6 packets                      |
| `arp`                   | ARP messages                      |
| `tcp`                   | TCP segments                      |
| `udp`                   | UDP datagrams                     |
| `dns`                   | DNS messages                      |
| `http`                  | HTTP traffic                      |
| `tls`                   | TLS protocol traffic              |
| `icmp`                  | ICMP messages                     |
| `tcp.port == 443`       | TCP traffic using port 443        |
| `ip.addr == 192.0.2.10` | Packets involving an IPv4 address |

Wireshark distinguishes capture filters from display filters.

Capture filters restrict what is recorded.

Display filters select which already captured packets are shown.

## **14.3 Inspecting encapsulation**

A typical packet details panel may display:

```
Frame
    Ethernet II
        Destination MAC
        Source MAC
        Type: IPv4

    Internet Protocol Version 4
        Source Address
        Destination Address
        TTL
        Protocol: TCP

    Transmission Control Protocol
        Source Port
        Destination Port
        Sequence Number
        Acknowledgment Number
        Flags

    Hypertext Transfer Protocol
        Request Method
        Request URI
        Host
```

This provides a practical demonstration of layered protocol architecture.

## **14.4 Important TLS limitation**

When inspecting modern HTTPS traffic, the HTTP application content is generally encrypted.

Wireshark may still expose:

- Source and destination addresses.
- Transport ports.
- TCP behavior.
- TLS handshake information.
- Certificate-related information, subject to protocol version and encryption.
- Packet timing and sizes.

Do not expect ordinary packet capture to reveal encrypted application payloads.

# **15. Troubleshooting Through the OSI Model**

The OSI model is frequently used as a troubleshooting framework.

It helps engineers classify possible failures.

## **15.1 Bottom-up troubleshooting**

Begin with the physical layer and move upward.

```
Layer 1: Physical
    |
    | Is the cable / radio link working?
    v
Layer 2: Data Link
    |
    | Is the local frame delivery functioning?
    v
Layer 3: Network
    |
    | Is IP addressing and routing correct?
    v
Layer 4: Transport
    |
    | Can the application endpoint connect?
    v
Layer 5: Session
    |
    | Is session state functioning?
    v
Layer 6: Presentation
    |
    | Is data representation / encryption working?
    v
Layer 7: Application
    |
    | Is the application service functioning?
```

## **15.2 Example troubleshooting workflow**

Suppose a payment terminal cannot reach a payment gateway.

A systematic investigation:

| Layer        | Investigation                                             |
| ------------ | --------------------------------------------------------- |
| Physical     | Check cable, link state, Wi-Fi signal                     |
| Data Link    | Check VLAN, MAC learning, local switching                 |
| Network      | Check IP, subnet, gateway, route                          |
| Transport    | Check TCP connection to gateway port                      |
| Session      | Check connection state and session handling               |
| Presentation | Check TLS configuration and certificates                  |
| Application  | Check API authentication, request format, server response |

Useful Linux commands:

```
ip addr
```

```
ip route
```

```
ip neigh
```

```
ping -c 4 192.0.2.1
```

```
traceroute 203.0.113.20
```

```
ss -tuna
```

```
dig example.com
```

```
curl -v https://example.com
```

A successful ping does not prove that an application service is functioning. Likewise, a failed ping does not necessarily mean that the destination application is unavailable because ICMP may be filtered.

## **15.3 Top-down troubleshooting**

Sometimes it is more efficient to begin with the application.

For example:

- The API returns HTTP 401: investigate authentication.
- The API returns HTTP 500: investigate server-side processing.
- DNS resolves incorrectly: investigate name resolution.
- TCP connection times out: investigate reachability and filtering.
- TLS verification fails: investigate certificates, trust, hostname, or system time.

The appropriate starting point depends on the observed failure.

# **16. Advanced Concepts: Layering in Modern Network Architectures**

Traditional networking models remain useful, but modern systems introduce additional architectural complexity.

## **16.1 Virtualization and overlays**

Virtual networks can operate over physical networks.

For example, VXLAN encapsulates Layer 2 frames within UDP packets to support Layer 2 network overlays across Layer 3 infrastructure.

Conceptually:

```
Original Ethernet Frame
          |
          v
+--------------------------+
| VXLAN Encapsulation      |
+--------------------------+
          |
          v
+--------------------------+
| UDP Header               |
+--------------------------+
          |
          v
+--------------------------+
| Outer IP Header          |
+--------------------------+
          |
          v
+--------------------------+
| Underlay Ethernet Frame  |
+--------------------------+
          |
          v
Physical Network
```

This creates a distinction between:

- Underlay network: the physical routed infrastructure.
- Overlay network: the logical virtual network.

## **16.2 Service meshes**

A service mesh introduces communication infrastructure between application services.

Common capabilities include:

- Service-to-service authentication.
- Mutual TLS.
- Traffic routing.
- Retries.
- Timeouts.
- Observability.
- Policy enforcement.

Service meshes often use proxies such as Envoy.

They do not replace the underlying TCP/IP stack.

They provide higher-level communication functionality.

## **16.3 Container networking**

Containers require network connectivity across:

- Host interfaces.
- Virtual Ethernet pairs.
- Bridges.
- Routing tables.
- Network namespaces.
- Overlay networks.
- Container network interfaces.

A Kubernetes cluster may use different network implementations to provide pod connectivity.

Examples include:

- CNI-based networking.
- Overlay networks.
- Routed pod networking.
- eBPF-based datapaths.

## **16.4 Software-Defined Networking**

Software-Defined Networking (SDN) separates aspects of network control from packet forwarding.

Conceptually:

```
+------------------------------+
| SDN Controller               |
| Centralized Control Logic    |
+---------------+--------------+
                |
                | Control Interface
                |
+---------------v--------------+
| Network Forwarding Devices   |
| Switches / Routers           |
+------------------------------+
```

The controller programs network behavior through supported interfaces.

OpenFlow is a historically important example of an SDN southbound protocol, although modern SDN architectures use several different control and management mechanisms.

## **16.5 eBPF and programmable networking**

eBPF allows verified programs to execute within the Linux kernel in defined contexts.

Networking applications include:

- Packet filtering.
- Traffic classification.
- Observability.
- Load balancing.
- Network policy enforcement.
- High-performance packet processing.

It is particularly relevant to modern Linux networking and Kubernetes infrastructure.

# **17. Practical Laboratory Exercises**

## **Lab 1 — Inspect your Linux protocol stack**

Run:

```
uname -a
```

```
ip addr
```

```
ip route
```

```
ip link
```

```
ss -tuna
```

Tasks:

1. Identify your network interfaces.
2. Identify their IP addresses.
3. Identify the default route.
4. Identify active TCP and UDP sockets.
5. Explain which networking layers each command helps investigate.

## **Lab 2 — Observe DNS and TCP communication**

Use:

```
dig example.com
```

Then:

```
curl -v https://example.com
```

Tasks:

1. Observe DNS resolution.
2. Identify the destination IP address.
3. Observe TCP connection establishment.
4. Identify the TLS handshake.
5. Explain the relationship between DNS, TCP, TLS, and HTTP.

## **Lab 3 — Capture an Ethernet packet**

Start a capture:

```
sudo tcpdump -i eth0 -nn -c 50
```

Alternatively, save a packet capture:

```
sudo tcpdump -i eth0 -nn -w networking-lab.pcap
```

Open the resulting file with Wireshark.

Tasks:

1. Identify Ethernet headers.
2. Identify source and destination MAC addresses.
3. Identify IP addresses.
4. Identify transport ports.
5. Identify protocol-specific headers.
6. Explain encapsulation.

Only capture traffic on systems and networks where you have authorization.

## **Lab 4 — Compare TCP and UDP**

Start a UDP listener using netcat:

```
nc -u -l 9000
```

Send a message from another terminal:

```
echo "Networking Lab" | nc -u 127.0.0.1 9000
```

For TCP, use:

```
nc -l 9001
```

And:

```
echo "TCP Networking Lab" | nc 127.0.0.1 9001
```

Tasks:

1. Observe the differences.
2. Capture both sessions.
3. Identify the transport protocol.
4. Explain connection establishment.
5. Discuss reliability and ordering.

## **Lab 5 — Inspect MTU and MSS**

Inspect interface MTU:

```
ip link show
```

Check routes:

```
ip route
```

Inspect TCP connections:

```
ss -ti
```

Tasks:

1. Identify the interface MTU.
2. Explain how MTU affects packet size.
3. Calculate the conventional IPv4 TCP MSS.
4. Explain Path MTU Discovery.
5. Investigate how MTU mismatch can affect application traffic.

## **Lab 6 — Build a layered networking application**

Create a simple architecture:

```
+------------------------------+
| Python / Rust Client         |
+------------------------------+
               |
               v
+------------------------------+
| HTTP Application Protocol    |
+------------------------------+
               |
               v
+------------------------------+
| TCP Transport                |
+------------------------------+
               |
               v
+------------------------------+
| IPv4 / IPv6                  |
+------------------------------+
               |
               v
+------------------------------+
| Ethernet / Wi-Fi             |
+------------------------------+
               |
               v
+------------------------------+
| Physical Medium              |
+------------------------------+
```

Tasks:

1. Implement a TCP server.
2. Implement a TCP client.
3. Add an HTTP-like request format.
4. Inspect the packets using Wireshark.
5. Identify every protocol header.
6. Document the request's complete path through the stack.

# **18. Engineering Case Study: Payment Terminal to Payment Gateway**

Consider a POS terminal communicating with a payment gateway.

The terminal must submit a transaction request to a remote service.

A simplified architecture:

```
+----------------------------------+
| POS Application                  |
| Transaction Processing           |
+----------------+-----------------+
                 |
                 v
+----------------------------------+
| Application Protocol             |
| HTTP / ISO 8583 over TCP or       |
| another specified transport      |
+----------------+-----------------+
                 |
                 v
+----------------------------------+
| Transport                        |
| TCP / UDP / QUIC where applicable|
+----------------+-----------------+
                 |
                 v
+----------------------------------+
| Network                          |
| IPv4 / IPv6                      |
+----------------+-----------------+
                 |
                 v
+----------------------------------+
| Data Link                        |
| Ethernet / Wi-Fi / Cellular      |
+----------------+-----------------+
                 |
                 v
+----------------------------------+
| Physical                         |
| Copper / Fiber / Radio           |
+----------------+-----------------+
                 |
                 v
          NETWORK PROVIDER
                 |
                 v
+----------------------------------+
| Payment Gateway Infrastructure  |
+----------------------------------+
```

The actual application protocol and security architecture depend on the payment system's integration specification.

## **18.1 Layer-by-layer responsibilities**

| Layer        | Payment-terminal example                            |
| ------------ | --------------------------------------------------- |
| Application  | Transaction request, response, ISO 8583 or HTTP API |
| Presentation | Message serialization, TLS protection               |
| Session      | Application session and authentication state        |
| Transport    | TCP connection and reliable delivery                |
| Network      | IP routing toward gateway                           |
| Data Link    | Local Ethernet, Wi-Fi, or cellular link             |
| Physical     | Copper, fiber, or radio transmission                |

## **18.2 Example failure analysis**

Suppose the terminal displays:

```
TRANSACTION TIMEOUT
```

This does not immediately identify the failure.

Possible causes:

- The physical connection is unstable.
- The terminal has incorrect VLAN configuration.
- The IP gateway is unreachable.
- DNS resolution fails.
- A firewall blocks the destination port.
- TCP establishment fails.
- TLS certificate validation fails.
- The gateway processes the request too slowly.
- The response is lost.
- The terminal's timeout configuration is incorrect.

An engineer should correlate:

- Terminal logs.
- Network interface counters.
- Firewall logs.
- Packet captures.
- Gateway logs.
- Transaction identifiers.
- Timestamps.
- Trace identifiers.

This is why understanding the entire protocol stack is essential in payment infrastructure engineering.

# **19. Knowledge Assessment**

1. What is the difference between a protocol, service, and interface?
2. Why is layered networking useful?
3. What are the seven OSI layers?
4. Which OSI layers are combined in the TCP/IP application layer?
5. What is the difference between an Ethernet frame and an IP packet?
6. What is a Protocol Data Unit?
7. Explain encapsulation and decapsulation.
8. What is the difference between MAC addresses and IP addresses?
9. Why does TCP use port numbers?
10. What is the difference between TCP and UDP?
11. Why is QUIC an interesting example of layered architecture?
12. What is the difference between MTU and MSS?
13. How does a router differ from a Layer 2 switch?
14. What is Path MTU Discovery?
15. Why might ICMP filtering create networking problems?
16. What is the difference between a capture filter and a display filter?
17. How does VXLAN use encapsulation?
18. What is an underlay network?
19. How does SDN separate control and forwarding responsibilities?
20. How would you troubleshoot a POS terminal that cannot reach its payment gateway?

# **20. Chapter Competency Checklist**

## **Architectural foundations**

- Explain the purpose of layered networking.
- Distinguish protocols, services, and interfaces.
- Explain modularity and interoperability.
- Describe limitations of layered architectures.

## **OSI and TCP/IP**

- Explain all seven OSI layers.
- Explain the TCP/IP four-layer model.
- Map OSI layers to TCP/IP.
- Identify common protocols at each layer.
- Explain why real-world protocols may cross conceptual layer boundaries.

## **Protocol engineering**

- Explain PDUs.
- Describe encapsulation and decapsulation.
- Identify Ethernet, IP, TCP, and application headers.
- Explain MAC, IP, port, and application addressing.
- Distinguish connection-oriented and connectionless communication.

## **Practical networking**

- Inspect Linux network interfaces.
- Inspect TCP and UDP sockets.
- Capture packets using tcpdump.
- Analyze packet captures using Wireshark.
- Explain MTU, MSS, and fragmentation.
- Troubleshoot using the OSI model.

## **Advanced architecture**

- Explain network overlays.
- Describe VXLAN.
- Explain container networking.
- Describe service meshes.
- Explain SDN fundamentals.
- Describe eBPF's networking applications.

# **21. Chapter Summary**

The OSI and TCP/IP models provide conceptual and practical frameworks for understanding communication systems.

The most important principles are:

1. Networking is built from cooperating protocols.
2. Layering divides complex communication responsibilities into manageable components.
3. OSI defines seven conceptual layers.
4. TCP/IP provides the architecture underlying the modern Internet.
5. Encapsulation adds protocol metadata as data travels through the stack.
6. Decapsulation reconstructs the information at the receiving endpoint.
7. MAC addresses, IP addresses, ports, and application identifiers serve different purposes.
8. TCP and UDP provide different transport services.
9. MTU and MSS constrain the size of transmitted data units.
10. Packet analysis reveals how protocols interact in actual systems.
11. Modern systems extend traditional networking through virtualization, overlays, service meshes, SDN, and programmable datapaths.

Understanding these concepts provides the foundation for studying Ethernet, switching, VLANs, MAC addressing, and local-area network engineering.

# **Volume IV — Networking Engineering Progress**

**Chapter 04 — Completed**

16.67% complete

# **4 / 24**

**Completed chapters**

1. Foundations and Intellectual Principles of Networking Engineering
2. Mathematical and Physical Foundations of Communication
3. Signals, Encoding, Bandwidth, and Transmission Media
4. OSI and TCP/IP Reference Models and Protocol Architecture

**Next — Chapter 05: Ethernet, MAC, ARP, VLANs, Switching, and Bridging**

Upcoming focus:

1. Ethernet history, architecture, and IEEE 802.3.
2. Ethernet frame structure and fields.
3. MAC address structure and addressing types.
4. MAC address learning and forwarding.
5. ARP and IPv4-to-MAC resolution.
6. IPv6 Neighbor Discovery Protocol.
7. Ethernet switching and bridging.
8. Broadcast, collision, and failure domains.
9. VLAN architecture and IEEE 802.1Q.
10. Access ports, trunk ports, and native VLANs.
11. Inter-VLAN routing.
12. Spanning Tree Protocol and loop prevention.
13. Link aggregation and LACP.
14. Ethernet troubleshooting and practical switch configuration.