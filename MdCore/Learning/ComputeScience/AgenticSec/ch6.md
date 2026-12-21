# **Volume VI — Agentic Security Engineering, Advanced OffSec & Autonomous Cyber Defense**

## **Part II — Technical Foundations for Offensive and Defensive Operations**

# **Chapter 06 — Networking and Infrastructure Security**

## **6.1. Introduction**

Networking is one of the most important foundations of cybersecurity. Applications, operating systems, databases, cloud platforms, payment terminals, identity services, and security monitoring systems communicate through networks.

A security engineer must understand not only how networks operate, but also how network trust boundaries are established, how traffic is routed, how protocols can be abused, and how to design, monitor, and defend infrastructure.

This chapter develops a foundation for:

- Network penetration testing.
- Infrastructure security assessment.
- Firewall and segmentation engineering.
- Network threat detection.
- Packet analysis and network forensics.
- Secure cloud and data-center architecture.
- VPN and remote-access security.
- Payment network and POS infrastructure security.
- Agentic network reconnaissance and defensive automation.

### **Learning objectives**

By the end of this chapter, you should be able to:

1. Explain the OSI and TCP/IP networking models.
2. Understand Ethernet, MAC addresses, ARP, IP, TCP, UDP, and ICMP.
3. Calculate IPv4 subnets and understand IPv6 addressing.
4. Explain routing, switching, VLANs, NAT, and network segmentation.
5. Understand DNS, DHCP, HTTP, TLS, SSH, and other network services.
6. Configure and evaluate firewall policies.
7. Explain VPNs, proxies, reverse proxies, and load balancers.
8. Analyze network packets and connection behavior.
9. Understand network attack surfaces and common network threats.
10. Design secure enterprise and cloud network architectures.
11. Use open-source tools for network discovery, assessment, and monitoring.

## **6.2. Network fundamentals**

A computer network is a collection of interconnected systems that exchange data using communication protocols.

A network may connect:

- Personal computers.
- Servers.
- Mobile devices.
- Payment terminals.
- Routers and switches.
- Firewalls.
- Wireless access points.
- IoT and embedded devices.
- Cloud infrastructure.
- Industrial control systems.

### **6.2.1. Basic network architecture**

```
                  INTERNET
                     |
                     v
                ISP NETWORK
                     |
                     v
              EDGE ROUTER
                     |
                     v
                 FIREWALL
                     |
                     v
               CORE SWITCH
                     |
          +----------+----------+
          |          |          |
          v          v          v
       USERS       SERVERS     WIFI
          |          |          |
          v          v          v
      Workstations  APIs     Mobile Devices
                     |
                     v
                 DATABASES
```

This is a simplified enterprise network. Production networks commonly include additional layers for identity, management, monitoring, security inspection, redundancy, and remote connectivity.

### **6.2.2. Network types**

| Network type | Description                        |
| ------------ | ---------------------------------- |
| PAN          | Personal Area Network              |
| LAN          | Local Area Network                 |
| WLAN         | Wireless Local Area Network        |
| CAN          | Campus Area Network                |
| MAN          | Metropolitan Area Network          |
| WAN          | Wide Area Network                  |
| SAN          | Storage Area Network               |
| VPN          | Virtual Private Network            |
| VLAN         | Virtual Local Area Network         |
| SD-WAN       | Software-Defined Wide Area Network |

### **6.2.3. Network communication**

A typical communication flow involves:

1. An application generates data.
2. The transport layer establishes or uses a communication channel.
3. The network layer determines addressing and routing.
4. The data-link layer prepares frames for the local network.
5. The physical medium transmits signals.
6. The receiving system reverses the process.

This layered model helps engineers isolate communication failures and identify security weaknesses at different layers.

## **6.3. OSI reference model**

The Open Systems Interconnection (OSI) model describes network communication through seven conceptual layers.

| Layer | Name         | Main responsibility                    | Examples                       |
| ----- | ------------ | -------------------------------------- | ------------------------------ |
| 7     | Application  | Network services for applications      | HTTP, DNS, SMTP                |
| 6     | Presentation | Data representation and transformation | Encoding, encryption formats   |
| 5     | Session      | Session establishment and management   | Session-oriented communication |
| 4     | Transport    | End-to-end transport                   | TCP, UDP                       |
| 3     | Network      | Logical addressing and routing         | IPv4, IPv6, ICMP               |
| 2     | Data Link    | Local frame delivery                   | Ethernet, Wi-Fi, VLAN          |
| 1     | Physical     | Physical signal transmission           | Copper, fiber, radio           |

### **6.3.1. OSI model diagram**

```
+-------------------------------+
| 7. APPLICATION                |
| HTTP, DNS, SMTP, SSH          |
+-------------------------------+
| 6. PRESENTATION               |
| Encoding, Data Representation |
+-------------------------------+
| 5. SESSION                    |
| Session Management            |
+-------------------------------+
| 4. TRANSPORT                  |
| TCP, UDP                      |
+-------------------------------+
| 3. NETWORK                    |
| IPv4, IPv6, ICMP              |
+-------------------------------+
| 2. DATA LINK                  |
| Ethernet, Wi-Fi, VLAN         |
+-------------------------------+
| 1. PHYSICAL                   |
| Copper, Fiber, Radio          |
+-------------------------------+
```

### **6.3.2. Security relevance by OSI layer**

| Layer        | Common security concerns                                       |
| ------------ | -------------------------------------------------------------- |
| Application  | Injection, authentication weaknesses, insecure APIs            |
| Presentation | Unsafe encoding and cryptographic implementation               |
| Session      | Session hijacking and session-management weaknesses            |
| Transport    | Port exposure, TCP manipulation, connection exhaustion         |
| Network      | IP spoofing, routing attacks, packet filtering failures        |
| Data Link    | ARP spoofing, MAC abuse, VLAN misconfiguration                 |
| Physical     | Unauthorized device access, cable tapping, equipment tampering |

The OSI model is a conceptual reference. Real protocols and security controls do not always fit into exactly one layer.

## **6.4. TCP/IP model**

The TCP/IP model describes the practical protocol architecture used by the Internet.

A commonly used four-layer model is:

| TCP/IP layer   | Approximate OSI mapping | Examples             |
| -------------- | ----------------------- | -------------------- |
| Application    | 5–7                     | HTTP, DNS, SSH, SMTP |
| Transport      | 4                       | TCP, UDP             |
| Internet       | 3                       | IPv4, IPv6, ICMP     |
| Network Access | 1–2                     | Ethernet, Wi-Fi      |

### **6.4.1. Encapsulation**

When an application sends information, each lower layer adds its own protocol information.

```
Application Data
       |
       v
+--------------------+
| Application Data   |
+--------------------+
       |
       v
+--------------------+
| TCP/UDP Header     |
| Application Data   |
+--------------------+
       |
       v
+--------------------+
| IP Header          |
| TCP/UDP Segment    |
+--------------------+
       |
       v
+--------------------+
| Ethernet Header    |
| IP Packet          |
| Ethernet Trailer   |
+--------------------+
       |
       v
    Network
```

At the receiving endpoint, the process is reversed through decapsulation.

### **6.4.2. Why encapsulation matters in security**

A security assessment may need to inspect:

- Application payloads.
- Transport ports and flags.
- IP addresses and fragmentation.
- Ethernet source and destination addresses.
- Packet sizes and timing.
- Protocol metadata.

Tools such as Wireshark and tcpdump expose these different layers.

## **6.5. Ethernet and MAC addressing**

Ethernet is a widely used technology for local wired networks.

It defines frame formats and mechanisms for communication across Ethernet networks.

### **6.5.1. MAC addresses**

A Media Access Control (MAC) address identifies a network interface at the data-link layer.

A typical MAC address is represented as six hexadecimal octets.

Example:

```
00:1A:2B:3C:4D:5E
```

Important concepts:

- Unicast MAC addresses identify individual destinations.
- Multicast MAC addresses represent groups.
- Broadcast MAC addresses target all devices on the local broadcast domain.
- MAC addresses may be factory-assigned, software-configured, or randomized.

A MAC address is not a strong identity or authentication mechanism. It can be changed or impersonated in many environments.

### **6.5.2. Ethernet frame structure**

```
+-----------------------------+
| Destination MAC             |
+-----------------------------+
| Source MAC                  |
+-----------------------------+
| EtherType / Length          |
+-----------------------------+
| Payload                     |
+-----------------------------+
| Frame Check Sequence        |
+-----------------------------+
```

EtherType indicates the protocol carried by the frame, such as IPv4 or IPv6.

### **6.5.3. ARP**

Address Resolution Protocol (ARP) resolves an IPv4 address to a MAC address on a local network.

Simplified process:

```
Host A wants to reach Host B
            |
            v
    Does ARP cache contain B?
            |
       +----+----+
       |         |
      Yes        No
       |         |
       v         v
    Use MAC   Broadcast ARP
                 Request
                    |
                    v
              Host B Replies
                    |
                    v
              Update ARP Cache
                    |
                    v
              Send Ethernet Frame
```

ARP is designed for local network address resolution. Traditional ARP does not authenticate replies cryptographically.

This creates opportunities for ARP spoofing and poisoning on inadequately protected local networks.

### **6.5.4. Defensive controls**

- Switch port security where appropriate.
- Dynamic ARP Inspection.
- DHCP snooping.
- Network segmentation.
- Monitoring unexpected ARP changes.
- Secure wireless authentication.
- Avoiding trust based solely on MAC addresses.

## **6.6. IP addressing and routing**

The Internet Protocol (IP) provides logical addressing and packet delivery between networks.

Two major versions are in use:

- IPv4.
- IPv6.

### **6.6.1. IPv4 addressing**

IPv4 uses a 32-bit address, normally represented as four decimal octets.

Example:

```
192.168.10.25
```

Each octet represents 8 bits, with values from 0 to 255.

Binary representation:

```
192       168       10        25
11000000.10101000.00001010.00011001
```

### **6.6.2. Public and private IPv4 addresses**

Private IPv4 address ranges are reserved for internal networks.

| Private range                 | CIDR             | Address range           |
| ----------------------------- | ---------------- | ----------------------- |
| 10.0.0.0 – 10.255.255.255     | `10.0.0.0/8`     | Large private networks  |
| 172.16.0.0 – 172.31.255.255   | `172.16.0.0/12`  | Medium private networks |
| 192.168.0.0 – 192.168.255.255 | `192.168.0.0/16` | Common small networks   |

Other important IPv4 ranges include:

| Range             | Purpose               |
| ----------------- | --------------------- |
| `127.0.0.0/8`     | Loopback              |
| `169.254.0.0/16`  | Link-local addressing |
| `0.0.0.0/0`       | Default route prefix  |
| `255.255.255.255` | Limited broadcast     |

Private addresses are not directly globally routable on the public Internet under normal Internet routing arrangements.

### **6.6.3. Subnet masks and CIDR**

A subnet mask identifies which bits of an IPv4 address represent the network prefix.

CIDR notation expresses the prefix length.

Example:

```
192.168.10.25/24
```

The `/24` indicates that 24 bits identify the network prefix.

The remaining 8 bits identify addresses within that subnet.

### **6.6.4. Common subnet sizes**

| CIDR  | Total IPv4 addresses | Traditional usable host addresses   |
| ----- | -------------------- | ----------------------------------- |
| `/8`  | 16,777,216           | 16,777,214                          |
| `/16` | 65,536               | 65,534                              |
| `/24` | 256                  | 254                                 |
| `/25` | 128                  | 126                                 |
| `/26` | 64                   | 62                                  |
| `/27` | 32                   | 30                                  |
| `/28` | 16                   | 14                                  |
| `/29` | 8                    | 6                                   |
| `/30` | 4                    | 2                                   |
| `/31` | 2                    | 2 on supported point-to-point links |
| `/32` | 1                    | Single address                      |

The traditional usable-host calculation excludes the network and broadcast addresses. Special cases such as `/31` point-to-point networks and `/32` host routes are handled differently.

### **6.6.5. Subnetting example**

Suppose an organization has:

```
Network: 192.168.10.0/24
```

It wants four equal-sized subnets.

Borrowing two host bits creates four subnets:

```
Original: /24
New:      /26
```

| Subnet | Network address   | Usable range | Broadcast |
| ------ | ----------------- | ------------ | --------- |
| 1      | 192.168.10.0/26   | .1 – .62     | .63       |
| 2      | 192.168.10.64/26  | .65 – .126   | .127      |
| 3      | 192.168.10.128/26 | .129 – .190  | .191      |
| 4      | 192.168.10.192/26 | .193 – .254  | .255      |

Each subnet has 64 total addresses and 62 traditional usable host addresses.

### **6.6.6. Why subnetting matters for security**

Subnetting enables:

- Network segmentation.
- Separation of user and server systems.
- Restriction of lateral movement.
- Dedicated management networks.
- Isolation of payment infrastructure.
- Firewall policy enforcement.
- Simplified monitoring and traffic analysis.

A flat network increases the consequences of a compromised endpoint.

## **6.7. IPv6 addressing**

IPv6 was developed to address limitations of IPv4, including its limited address space.

IPv6 uses 128-bit addresses.

Example:

```
2001:db8:100:10::25
```

IPv6 provides:

- A vastly larger address space.
- Stateless Address Autoconfiguration (SLAAC).
- Neighbor Discovery Protocol.
- Multicast support.
- Extension headers.
- Improved routing aggregation capabilities.

### **6.7.1. Important IPv6 address categories**

| Category       | Example       | Purpose                                                       |
| -------------- | ------------- | ------------------------------------------------------------- |
| Global unicast | `2001:db8::1` | Globally routable addressing; documentation prefix shown here |
| Link-local     | `fe80::1`     | Communication on a local link                                 |
| Unique local   | `fd00::1`     | Private internal addressing                                   |
| Loopback       | `::1`         | Local host communication                                      |
| Unspecified    | `::`          | Unspecified address                                           |
| Multicast      | `ff02::1`     | Multicast communication                                       |

### **6.7.2. IPv6 security considerations**

IPv6 should not be treated as automatically secure.

Potential weaknesses include:

- Insecure router advertisements.
- Neighbor Discovery attacks.
- Rogue DHCPv6 services.
- IPv6 firewall policy gaps.
- Unmonitored IPv6 tunnels.
- Dual-stack configuration inconsistencies.
- Improper extension-header handling.

An organization that filters IPv4 but ignores IPv6 may unintentionally expose internal systems.

### **6.7.3. IPv4 and IPv6 comparison**

| Feature               | IPv4                      | IPv6                      |
| --------------------- | ------------------------- | ------------------------- |
| Address length        | 32 bits                   | 128 bits                  |
| Address format        | Dotted decimal            | Hexadecimal               |
| Broadcast             | Supported                 | Not used                  |
| Local resolution      | ARP                       | Neighbor Discovery        |
| Address configuration | Static, DHCP              | Static, DHCPv6, SLAAC     |
| NAT                   | Common                    | Not inherently required   |
| Header                | Variable length           | Fixed base header         |
| Security              | Depends on implementation | Depends on implementation |

IPsec can be used with both IPv4 and IPv6. Neither version automatically makes an application or network trustworthy.

## **6.8. TCP and UDP**

The transport layer enables communication between application processes.

The two principal transport protocols are TCP and UDP.

### **6.8.1. TCP**

Transmission Control Protocol provides reliable, ordered byte-stream delivery.

Characteristics:

- Connection-oriented.
- Sequence numbers.
- Acknowledgments.
- Retransmission.
- Flow control.
- Congestion control.
- Connection-state management.

TCP is commonly used by:

- HTTPS.
- SSH.
- SMTP.
- Database connections.
- Many enterprise application protocols.

### **6.8.2. TCP three-way handshake**

```
             CLIENT                    SERVER
                |                         |
                |-------- SYN ----------->|
                |                         |
                |<------ SYN-ACK ----------|
                |                         |
                |-------- ACK ----------->|
                |                         |
                |     CONNECTION READY    |
```

The handshake establishes the initial TCP connection state.

### **6.8.3. TCP connection termination**

TCP normally uses a coordinated termination process involving FIN and ACK flags.

RST can terminate a connection abruptly.

These flags are useful when diagnosing connection behavior and investigating network anomalies.

### **6.8.4. TCP flags**

| Flag | Purpose                                              |
| ---- | ---------------------------------------------------- |
| SYN  | Synchronize sequence numbers                         |
| ACK  | Acknowledge received data                            |
| FIN  | Graceful connection termination                      |
| RST  | Reset a connection                                   |
| PSH  | Request prompt delivery to the receiving application |
| URG  | Indicates urgent data handling                       |

### **6.8.5. UDP**

User Datagram Protocol provides a connectionless datagram service.

Characteristics:

- No connection handshake.
- No built-in retransmission.
- No built-in delivery guarantee.
- No built-in ordering guarantee.
- Low protocol overhead.

Common UDP applications include:

- DNS.
- DHCP.
- NTP.
- Voice and video transport.
- QUIC transport over UDP.

### **6.8.6. TCP versus UDP**

| Property         | TCP                                         | UDP                                |
| ---------------- | ------------------------------------------- | ---------------------------------- |
| Connection model | Connection-oriented                         | Connectionless                     |
| Reliability      | Built-in retransmission and acknowledgments | No built-in delivery guarantee     |
| Ordering         | Ordered byte stream                         | Datagrams may arrive out of order  |
| Flow control     | Yes                                         | No built-in transport flow control |
| Header size      | Minimum 20 bytes                            | 8 bytes                            |
| Common use       | HTTPS, SSH, databases                       | DNS, DHCP, NTP, QUIC transport     |

### **6.8.7. Transport-layer security risks**

Common issues include:

- SYN flood.
- Connection exhaustion.
- UDP amplification.
- Port exposure.
- TCP reset injection under suitable conditions.
- Inadequate rate limiting.
- Insecure protocol services.
- Misconfigured stateful firewalls.

Defensive measures include:

- Stateful firewalling.
- Rate limiting.
- DDoS protection.
- Service minimization.
- Secure transport protocols.
- Connection and resource monitoring.

## **6.9. ICMP and network diagnostics**

Internet Control Message Protocol (ICMP) supports network-layer error reporting and diagnostic communication.

Common uses include:

- Reachability testing.
- Destination-unreachable reporting.
- Time-exceeded messages.
- Path MTU Discovery.
- Network troubleshooting.

Useful tools:

```
ping 192.168.10.1
traceroute example.com
tracepath example.com
```

On Windows:

```
ping 192.168.10.1
tracert example.com
pathping example.com
```

### **6.9.1. ICMP security considerations**

ICMP is sometimes incorrectly disabled entirely as a security measure.

A more effective approach is to apply controlled filtering.

Potential concerns include:

- ICMP-based reconnaissance.
- Flooding.
- Reflection or amplification involving certain ICMP traffic.
- Tunneling over ICMP.
- Misconfigured ICMP handling.

Blocking all ICMP indiscriminately can break useful diagnostics and interfere with legitimate network functions, including path MTU discovery.

## **6.10. Routing and switching**

### **6.10.1. Switching**

A network switch primarily forwards Ethernet frames within local network segments.

It learns MAC addresses and maintains a MAC address table.

Simplified operation:

```
             Ethernet Frame
                    |
                    v
              Switch Receives
                    |
                    v
             Read Source MAC
                    |
                    v
            Update MAC Table
                    |
                    v
          Read Destination MAC
                    |
                    v
          Find Matching MAC Entry
                    |
             +------+------+
             |             |
            Found        Unknown
             |             |
             v             v
        Forward Frame   Flood Within
                        VLAN
```

Switching is primarily associated with Layer 2, although modern multilayer switches can also perform routing.

### **6.10.2. Routing**

A router forwards IP packets between different networks.

It uses routing information to determine the next hop.

Routing information can come from:

- Connected routes.
- Static routes.
- Dynamic routing protocols.
- Default routes.

### **6.10.3. Routing table**

Example:

```
Destination       Gateway          Interface
192.168.10.0/24   Directly Connected eth0
192.168.20.0/24   192.168.10.1     eth0
10.0.0.0/8        192.168.10.254   eth0
0.0.0.0/0         192.168.10.1     eth0
```

The default route is used when no more specific matching route is available.

### **6.10.4. Dynamic routing protocols**

| Protocol | Description                               |
| -------- | ----------------------------------------- |
| RIP      | Distance-vector routing protocol          |
| OSPF     | Link-state interior gateway protocol      |
| IS-IS    | Link-state routing protocol               |
| BGP      | Inter-domain path-vector routing protocol |
| EIGRP    | Advanced distance-vector routing protocol |

Security considerations include:

- Unauthorized routing updates.
- Route leaks.
- Prefix hijacking.
- Incorrect route advertisements.
- Weak routing authentication.
- Misconfigured route redistribution.

BGP security engineering includes route filtering, prefix validation, RPKI-based Route Origin Validation, and careful peering policy.

### **6.10.5. Layer 2 versus Layer 3 switching**

A Layer 2 switch forwards frames based on MAC addresses.

A Layer 3 switch can route packets between IP networks, often using hardware acceleration.

Enterprise network design frequently uses Layer 3 switching to implement VLAN gateways and internal routing policies.

## **6.11. VLANs and network segmentation**

A Virtual LAN (VLAN) logically separates devices into different Layer 2 broadcast domains, even when they share physical switching infrastructure.

### **6.11.1. VLAN architecture**

```
                   CORE SWITCH
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
       VLAN 10       VLAN 20       VLAN 30
       USERS         SERVERS       MANAGEMENT
          |             |             |
          v             v             v
      Employees     Application    Network
      Workstations  Servers        Devices
```

Devices in different VLANs generally require Layer 3 routing to communicate.

VLAN separation alone is not a complete security boundary. Inter-VLAN access policies and management-plane protections are essential.

### **6.11.2. VLAN tagging**

IEEE 802.1Q defines VLAN tagging for Ethernet frames.

A tagged frame carries a VLAN identifier.

VLAN IDs range from 0 to 4095, with certain values reserved for protocol purposes. Common usable VLAN IDs are 1 through 4094.

### **6.11.3. Access and trunk ports**

**Access port**

Typically carries traffic for one assigned VLAN.

**Trunk port**

Carries traffic for multiple VLANs using VLAN tagging.

### **6.11.4. VLAN security weaknesses**

Potential misconfigurations include:

- Unnecessary trunk negotiation.
- Incorrect native VLAN configuration.
- VLAN hopping exposure.
- Overly permissive inter-VLAN routing.
- Unrestricted switch management access.
- Inconsistent VLAN configuration across switches.

Defensive practices:

- Explicitly configure trunk ports.
- Disable unused switch ports.
- Use dedicated management VLANs.
- Restrict management-plane access.
- Avoid relying on VLANs as the only security control.
- Monitor unauthorized switch and VLAN changes.

### **6.11.5. Zero Trust segmentation**

Traditional network security often relies on broad trusted internal zones.

Zero Trust principles instead emphasize continuous evaluation of identity, device state, resource, and access context.

```
User / Device
      |
      v
Identity Verification
      |
      v
Device Security Validation
      |
      v
Policy Decision
      |
      v
Resource-Specific Authorization
      |
      v
Monitored Access
```

Network segmentation should therefore be combined with identity-aware access controls, application authorization, endpoint protection, and monitoring.

## **6.12. NAT and network address translation**

Network Address Translation (NAT) modifies IP addressing information as packets pass through a network device.

NAT is commonly used to connect private IPv4 networks to public networks.

### **6.12.1. Source NAT**

Source NAT modifies the source address of outgoing traffic.

A common form is Port Address Translation (PAT), which allows multiple internal systems to share a public IP address using different transport-layer ports.

```
INTERNAL NETWORK

192.168.1.10:50001
192.168.1.11:50002
192.168.1.12:50003
        |
        v
    NAT ROUTER
        |
        v
203.0.113.10
        |
        v
     INTERNET
```

### **6.12.2. Destination NAT**

Destination NAT modifies the destination address of incoming traffic.

It is commonly used for port forwarding and publishing internal services.

### **6.12.3. NAT security considerations**

NAT is not equivalent to a firewall.

It may reduce direct inbound reachability in some common configurations, but it does not replace:

- Stateful firewall policies.
- Authentication.
- Network segmentation.
- Application security.
- Egress filtering.
- Monitoring.

## **6.13. DNS — Domain Name System**

DNS translates domain names into information used by network clients, including IP addresses.

Example:

```
Application Requests:
api.example.com
       |
       v
DNS Resolver
       |
       v
DNS Query
       |
       v
Authoritative DNS
       |
       v
IP Address Returned
       |
       v
Application Connects
```

### **6.13.1. DNS record types**

| Record | Purpose                                    |
| ------ | ------------------------------------------ |
| A      | IPv4 address                               |
| AAAA   | IPv6 address                               |
| CNAME  | Canonical name alias                       |
| MX     | Mail exchanger                             |
| NS     | Authoritative name server                  |
| TXT    | Text information                           |
| SOA    | Zone authority information                 |
| PTR    | Reverse DNS lookup                         |
| SRV    | Service discovery                          |
| CAA    | Certificate Authority authorization policy |

### **6.13.2. DNS resolution**

A DNS resolver may interact with:

1. Local hosts file or local cache.
2. Configured recursive resolver.
3. Root DNS servers.
4. Top-level domain servers.
5. Authoritative DNS servers.

A recursive resolver performs or coordinates the queries needed to return the requested answer.

### **6.13.3. DNS security threats**

Important DNS-related threats include:

- Cache poisoning.
- DNS spoofing.
- DNS tunneling.
- Domain hijacking.
- Unauthorized DNS changes.
- Malicious domain resolution.
- DNS amplification attacks.
- DNS rebinding.
- Misconfigured zone transfers.

### **6.13.4. DNS security controls**

- DNSSEC validation.
- Restricted zone transfers.
- Secure registrar and DNS-provider accounts.
- MFA for DNS administration.
- DNS filtering.
- Protective recursive resolvers.
- DNS logging and monitoring.
- Egress controls.
- Domain registration monitoring.

**DNSSEC** provides authenticity and integrity protection for DNS data through cryptographic signatures. It does not encrypt DNS queries.

### **6.13.5. Encrypted DNS**

Common encrypted DNS approaches include:

- DNS over TLS (DoT).
- DNS over HTTPS (DoH).
- DNS over QUIC (DoQ).

These protect DNS communication between the client and its resolver, but introduce policy and monitoring considerations for enterprise environments.

## **6.14. DHCP — Dynamic Host Configuration Protocol**

DHCP automatically provides network configuration to clients.

It can assign:

- IP addresses.
- Subnet masks or prefix information.
- Default gateways.
- DNS servers.
- Lease durations.
- Other network configuration parameters.

### **6.14.1. DHCP DORA process**

```
Client                         DHCP Server
  |                                  |
  |-------- DISCOVER --------------->|
  |                                  |
  |<------- OFFER -------------------|
  |                                  |
  |-------- REQUEST ---------------->|
  |                                  |
  |<------- ACK ---------------------|
  |                                  |
  |       IP CONFIGURATION           |
```

The process is commonly referred to as DORA:

- Discover.
- Offer.
- Request.
- Acknowledge.

### **6.14.2. DHCP security threats**

- Rogue DHCP servers.
- DHCP starvation.
- Unauthorized configuration changes.
- Incorrect gateway assignment.
- Malicious DNS assignment.

### **6.14.3. DHCP security controls**

- DHCP snooping.
- Trusted and untrusted switch-port configuration.
- Port security.
- Network access control.
- Monitoring unexpected DHCP servers.
- Restricting access to network infrastructure.

DHCP snooping can also provide information used by other Layer 2 security mechanisms, such as Dynamic ARP Inspection.

## **6.15. Common network protocols and ports**

Ports help identify the application services associated with network communication.

| Protocol        | Default port | Transport | Purpose                      |
| --------------- | ------------ | --------- | ---------------------------- |
| FTP             | 20/21        | TCP       | File transfer                |
| SSH             | 22           | TCP       | Secure remote administration |
| Telnet          | 23           | TCP       | Legacy remote terminal       |
| SMTP            | 25           | TCP       | Mail transfer                |
| DNS             | 53           | UDP/TCP   | Name resolution              |
| DHCP Server     | 67           | UDP       | Address assignment           |
| DHCP Client     | 68           | UDP       | Address assignment           |
| TFTP            | 69           | UDP       | Simple file transfer         |
| HTTP            | 80           | TCP       | Web traffic                  |
| Kerberos        | 88           | UDP/TCP   | Authentication               |
| POP3            | 110          | TCP       | Mail retrieval               |
| NTP             | 123          | UDP       | Time synchronization         |
| IMAP            | 143          | TCP       | Mail access                  |
| SNMP            | 161/162      | UDP       | Network management           |
| LDAP            | 389          | UDP/TCP   | Directory services           |
| HTTPS           | 443          | TCP       | Encrypted web traffic        |
| SMB             | 445          | TCP       | Windows file sharing         |
| SMTPS           | 465          | TCP       | SMTP over implicit TLS       |
| Syslog over TLS | 6514         | TCP       | Encrypted log transport      |
| LDAPS           | 636          | TCP       | LDAP over TLS                |
| IMAPS           | 993          | TCP       | IMAP over TLS                |
| POP3S           | 995          | TCP       | POP3 over TLS                |
| RDP             | 3389         | TCP/UDP   | Remote desktop               |
| MySQL           | 3306         | TCP       | Database                     |
| PostgreSQL      | 5432         | TCP       | Database                     |
| Redis           | 6379         | TCP       | In-memory data store         |
| MongoDB         | 27017        | TCP       | Database                     |

Ports are conventions, not guarantees of service identity. Services can operate on nonstandard ports, and traffic must be examined rather than classified by port alone.

### **6.15.1. Security assessment priorities**

Pay particular attention to:

- Unencrypted legacy services.
- Publicly exposed administrative ports.
- Databases accessible from untrusted networks.
- Insecure file-sharing services.
- Unrestricted directory services.
- Unprotected monitoring interfaces.
- Default credentials.
- Unnecessary listening services.

## **6.16. HTTP, HTTPS and web communication**

HTTP is an application-layer protocol used for communication between clients and servers.

HTTPS is HTTP protected by TLS.

### **6.16.1. HTTP request structure**

```
GET /api/v1/transactions HTTP/1.1
Host: api.example.com
Accept: application/json
Authorization: Bearer <token>
```

### **6.16.2. HTTP response structure**

```
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store
```

Response body:

```
{
  "status": "success",
  "count": 10
}
```

### **6.16.3. HTTP methods**

| Method  | Typical purpose                |
| ------- | ------------------------------ |
| GET     | Retrieve a resource            |
| POST    | Submit or create a resource    |
| PUT     | Replace a resource             |
| PATCH   | Partially update a resource    |
| DELETE  | Delete a resource              |
| HEAD    | Retrieve response headers      |
| OPTIONS | Discover communication options |

### **6.16.4. HTTP status codes**

| Code range | Meaning       |
| ---------- | ------------- |
| 1xx        | Informational |
| 2xx        | Success       |
| 3xx        | Redirection   |
| 4xx        | Client error  |
| 5xx        | Server error  |

Examples:

- `200 OK`
- `201 Created`
- `301 Moved Permanently`
- `400 Bad Request`
- `401 Unauthorized`
- `403 Forbidden`
- `404 Not Found`
- `429 Too Many Requests`
- `500 Internal Server Error`
- `503 Service Unavailable`

### **6.16.5. HTTP security concerns**

- Cleartext transmission.
- Weak authentication.
- Insecure session cookies.
- Inadequate authorization.
- Request smuggling.
- Header injection.
- Insecure CORS configuration.
- Sensitive information in URLs.
- Missing rate limits.
- Incorrect caching of sensitive data.

HTTP application security is explored in greater depth in the later web application and API security chapters.

## **6.17. TLS and encrypted network communication**

Transport Layer Security (TLS) protects communication between endpoints.

It provides:

- Confidentiality.
- Integrity.
- Server authentication.
- Optional client authentication.

### **6.17.1. Simplified TLS architecture**

```
              CLIENT
                 |
                 | ClientHello
                 v
              SERVER
                 |
                 | ServerHello
                 | Certificate
                 | Key Agreement
                 v
          Authentication / Validation
                 |
                 v
          Session Keys Established
                 |
                 v
          Encrypted Application Data
```

This is a simplified description. TLS 1.3 and TLS 1.2 have different handshake structures and cryptographic negotiation behavior.

### **6.17.2. TLS components**

Important concepts include:

- Digital certificates.
- Certificate Authorities.
- Public-key cryptography.
- Key agreement.
- Symmetric encryption.
- Message authentication.
- Certificate validation.
- Certificate revocation.
- Session resumption.

### **6.17.3. TLS versions**

Prefer modern TLS configurations, particularly TLS 1.3, while retaining TLS 1.2 where required for interoperability and configured securely.

Avoid obsolete versions such as SSL and TLS 1.0/1.1.

### **6.17.4. Certificate validation**

A client should validate:

- Certificate chain.
- Trusted issuer.
- Subject Alternative Name.
- Validity period.
- Certificate purpose and relevant constraints.
- Revocation status where the validation model supports it.

A client that accepts invalid certificates or disables verification can be vulnerable to interception.

### **6.17.5. Mutual TLS**

Mutual TLS (mTLS) authenticates both communicating endpoints using certificates.

```
       CLIENT                         SERVER
          |                              |
          |------ ClientHello ---------->|
          |                              |
          |<----- Server Certificate ----|
          |                              |
          |------ Client Certificate -->|
          |                              |
          |<---- Authentication Result -|
          |                              |
          |       Secure Session         |
```

mTLS is useful for service-to-service authentication, device identity, and controlled internal APIs.

However, certificate identity must still be mapped to appropriate application authorization.

### **6.17.6. TLS security assessment**

Evaluate:

- Supported protocol versions.
- Cipher suites.
- Certificate validity.
- Private-key protection.
- Certificate renewal.
- Hostname validation.
- mTLS identity mapping.
- Revocation handling.
- TLS termination points.
- Internal service communication.

Useful tools include OpenSSL, testssl.sh, and SSL Labs' public assessment service for eligible externally accessible endpoints.

## **6.18. Firewalls and network access control**

A firewall enforces network traffic policies between systems or network zones.

It may operate at different layers and use different inspection methods.

### **6.18.1. Firewall types**

| Type                            | Characteristics                                        |
| ------------------------------- | ------------------------------------------------------ |
| Packet-filtering firewall       | Filters based on packet headers                        |
| Stateful firewall               | Tracks connection state                                |
| Application-layer firewall      | Inspects application-level traffic                     |
| Next-Generation Firewall (NGFW) | Combines multiple inspection and security capabilities |
| Web Application Firewall (WAF)  | Protects web applications and HTTP traffic             |
| Host-based firewall             | Enforces policy on an individual endpoint              |
| Cloud firewall                  | Provides network filtering within cloud environments   |

### **6.18.2. Stateful firewall operation**

A stateful firewall maintains information about active connections.

For example, it may permit response traffic associated with an authorized outbound connection without requiring an equivalent unrestricted inbound rule.

### **6.18.3. Default-deny principle**

A secure firewall policy should generally deny traffic that is not explicitly required.

```
Incoming / Outgoing Traffic
             |
             v
       Firewall Policy
             |
       +-----+-----+
       |           |
       v           v
   Explicitly   No Matching
    Allowed       Rule
       |           |
       v           v
     Allow        Deny
```

### **6.18.4. Firewall rule design**

A firewall rule commonly considers:

- Source address.
- Destination address.
- Source port.
- Destination port.
- Protocol.
- Interface or zone.
- Connection state.
- Application identity, where supported.
- Direction.
- Logging requirements.

Example policy:

| Source          | Destination       | Port | Protocol | Action | Reason                      |
| --------------- | ----------------- | ---- | -------- | ------ | --------------------------- |
| User VLAN       | Internet gateway  | 443  | TCP      | Allow  | HTTPS access                |
| User VLAN       | Database VLAN     | 5432 | TCP      | Deny   | No direct database access   |
| API VLAN        | Database VLAN     | 5432 | TCP      | Allow  | Approved application access |
| Management VLAN | Server VLAN       | 22   | TCP      | Allow  | Restricted administration   |
| Internet        | Internal database | Any  | Any      | Deny   | Protect database            |

### **6.18.5. Linux firewall technologies**

Important technologies include:

- nftables.
- iptables compatibility tools.
- UFW.
- firewalld.

Example UFW rules for a controlled test host:

```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.10.0/24 to any port 22 proto tcp
sudo ufw enable
sudo ufw status verbose
```

Be careful when applying firewall rules remotely. An incorrect policy can lock you out of the machine. Confirm recovery access before changing remote firewall configuration.

### **6.18.6. Windows Firewall**

Windows Defender Firewall provides host-level filtering.

PowerShell inspection:

```
Get-NetFirewallProfile
Get-NetFirewallRule
Get-NetFirewallProfile | Format-List *
```

A secure configuration should include:

- Appropriate inbound restrictions.
- Controlled outbound policy where required.
- Domain, private, and public profile review.
- Logging.
- Restricted administrative access.
- Documented exceptions.

### **6.18.7. Firewall assessment checklist**

- Default-deny policy reviewed.
- Unnecessary inbound rules removed.
- Outbound access reviewed.
- Administrative ports restricted.
- Database ports restricted to application networks.
- IPv4 and IPv6 policies aligned.
- Rules have documented owners and purposes.
- Logging is enabled where useful.
- Expired exceptions removed.
- Firewall configuration changes audited.
- Firewall policy tested after changes.

## **6.19. VPNs and secure remote connectivity**

A Virtual Private Network establishes protected connectivity across an untrusted or shared network.

VPNs are commonly used for:

- Remote workforce access.
- Site-to-site connectivity.
- Cloud-to-data-center communication.
- Administrative access.
- Branch connectivity.
- Secure device management.

### **6.19.1. VPN categories**

**Remote-access VPN**

Connects an individual endpoint to an organization's network or selected resources.

**Site-to-site VPN**

Connects two or more networks through protected tunnels.

**Clientless or application-level remote access**

Provides controlled access to particular applications without necessarily granting broad network-level access.

### **6.19.2. VPN technologies**

| Technology  | Description                                         |
| ----------- | --------------------------------------------------- |
| IPsec       | Network-layer security architecture                 |
| WireGuard   | Modern VPN protocol and implementation              |
| OpenVPN     | VPN solution using TLS-based mechanisms             |
| IKEv2       | Key-management protocol commonly used with IPsec    |
| SSL/TLS VPN | Common product category for TLS-based remote access |

### **6.19.3. Site-to-site VPN architecture**

```
        ORGANIZATION A
       Internal Network
              |
              v
         VPN Gateway A
              |
              |
       Encrypted Tunnel
              |
              |
         VPN Gateway B
              |
              v
       Internal Network
        ORGANIZATION B
```

### **6.19.4. VPN security considerations**

- Strong authentication.
- MFA for remote access.
- Modern cryptographic configurations.
- Secure key and certificate management.
- Restricted network access after connection.
- Device posture validation.
- Session expiration.
- Logging and monitoring.
- Split-tunnel policy review.
- Timely VPN software updates.

A VPN should not automatically grant a remote device unrestricted access to the entire internal network.

## **6.20. Proxies, reverse proxies and load balancers**

These technologies sit between clients and backend services but have different responsibilities.

### **6.20.1. Forward proxy**

A forward proxy acts on behalf of clients.

```
Client
  |
  v
Forward Proxy
  |
  v
Internet / External Service
```

Common uses:

- Web filtering.
- Egress monitoring.
- Access control.
- Content caching.
- Centralized outbound connectivity.

### **6.20.2. Reverse proxy**

A reverse proxy acts on behalf of backend servers.

```
                Internet
                   |
                   v
              Reverse Proxy
                   |
          +--------+--------+
          |        |        |
          v        v        v
       API-1     API-2    API-3
```

Common uses:

- TLS termination.
- Request routing.
- Load distribution.
- Authentication integration.
- Rate limiting.
- Header normalization.
- Web application protection.

### **6.20.3. Load balancer**

A load balancer distributes incoming requests across backend instances.

Common algorithms include:

- Round robin.
- Weighted round robin.
- Least connections.
- Weighted least connections.
- Consistent hashing.
- Application-aware routing.

### **6.20.4. Security considerations**

- Trusting unvalidated forwarding headers.
- Exposing backend servers directly.
- Weak proxy authentication.
- Insecure TLS termination.
- Inadequate rate limiting.
- Incorrect client IP preservation.
- Misconfigured health checks.
- Inconsistent authorization across backend nodes.

If an application relies on `X-Forwarded-For` or similar headers, the trusted proxy must overwrite or securely normalize client-supplied values.

## **6.21. Network attacks and threat models**

Network security assessment requires an understanding of how attackers exploit network protocols, infrastructure configuration, and trust relationships.

The following concepts are included for defensive understanding and authorized testing.

### **6.21.1. Reconnaissance and scanning**

Attackers may identify:

- Active hosts.
- Open ports.
- Exposed services.
- Network topology.
- Operating-system characteristics.
- DNS records.
- Public infrastructure.
- Misconfigured services.

Defensive measures:

- Minimize exposed services.
- Monitor unusual scanning patterns.
- Use firewall controls.
- Maintain asset inventories.
- Review public attack surface.
- Validate authorized network ranges.

### **6.21.2. ARP spoofing and poisoning**

An attacker may attempt to provide false address-resolution information on a local network.

Potential impact:

- Traffic interception.
- Man-in-the-middle positioning.
- Traffic disruption.
- Credential exposure when insecure protocols are used.

Defensive measures:

- Dynamic ARP Inspection.
- DHCP snooping.
- Secure switching configuration.
- Network segmentation.
- Encryption.
- Monitoring unexpected MAC/IP mappings.

### **6.21.3. DNS poisoning and spoofing**

DNS manipulation can redirect users or applications to unintended destinations.

Potential impact:

- Credential theft.
- Traffic interception.
- Malware delivery.
- Service disruption.

Defensive measures:

- DNSSEC validation.
- Protected DNS administration.
- Resolver security.
- DNS monitoring.
- Certificate validation.
- Network egress controls.

### **6.21.4. Man-in-the-middle attacks**

A man-in-the-middle attack occurs when an unauthorized intermediary intercepts or manipulates communication.

```
Client
  |
  v
Unauthorized Intermediary
  |
  v
Legitimate Server
```

Defensive measures include:

- Proper TLS validation.
- Mutual authentication where appropriate.
- Secure Wi-Fi.
- Protected routing.
- Certificate management.
- Endpoint integrity.

### **6.21.5. Denial-of-service attacks**

Denial-of-service attacks aim to reduce or eliminate service availability.

Categories include:

- Volumetric attacks.
- Protocol attacks.
- Application-layer attacks.
- Resource exhaustion.
- Distributed denial-of-service (DDoS).

Defensive measures:

- Rate limiting.
- DDoS protection services.
- Connection limits.
- Load balancing.
- Capacity planning.
- Application caching.
- Traffic filtering.
- Incident response procedures.

### **6.21.6. Network service exploitation**

Exposed services can contain vulnerabilities or insecure configurations.

Examples include:

- Outdated SSH services.
- Insecure file-sharing protocols.
- Exposed databases.
- Unprotected management interfaces.
- Weak SNMP configuration.
- Insecure remote desktop services.

Defensive approach:

1. Identify the service.
2. Confirm business necessity.
3. Establish its owner.
4. Review configuration.
5. Check patch status.
6. Restrict network exposure.
7. Validate authentication.
8. Monitor activity.
9. Document remediation.

### **6.21.7. Lateral movement**

Lateral movement is the process of moving between systems after an initial compromise.

It can exploit:

- Reused credentials.
- Excessive network trust.
- Weak segmentation.
- Unrestricted administrative protocols.
- Shared service accounts.
- Insecure remote management.

A well-segmented network restricts the ability of a compromised endpoint to reach sensitive servers.

### **6.21.8. Network attack mapping**

| Threat               | Main layer or domain                | Primary defensive focus          |
| -------------------- | ----------------------------------- | -------------------------------- |
| ARP poisoning        | Data link                           | Switch security and encryption   |
| IP spoofing          | Network                             | Ingress/egress filtering         |
| SYN flood            | Transport                           | Connection and DDoS protection   |
| DNS poisoning        | Application/infrastructure          | DNS integrity                    |
| TLS interception     | Application/security infrastructure | Certificate validation           |
| VLAN hopping         | Data link                           | Switch configuration             |
| Route hijacking      | Routing infrastructure              | Route filtering and validation   |
| Service exploitation | Application/host                    | Patching and service hardening   |
| Lateral movement     | Identity/network                    | Segmentation and access control  |
| DNS tunneling        | Application                         | DNS monitoring and egress policy |

## **6.22. Packet analysis and network forensics**

Packet analysis is the examination of network traffic to understand communication, identify anomalies, troubleshoot systems, and investigate security incidents.

### **6.22.1. Packet analysis workflow**

```
Network Traffic
      |
      v
Packet Capture
      |
      v
Protocol Identification
      |
      v
Connection Reconstruction
      |
      v
Traffic Inspection
      |
      v
Anomaly Identification
      |
      v
Evidence Correlation
      |
      v
Investigation Report
```

### **6.22.2. Wireshark**

[How to Use Wireshark, the Best Packet Analyzer Around](https://images.openai.com/static-rsc-4/bFd30KMiM5FQchKoROeYkZDse7dXJVqD0w5uYFjAQdgkkN-wbmZg3Gy44Ruul0chcHz2xSp-VFY980gxOq5ajoNHnWHYPbsZT01BWFvcVH1Fj6mnuOb-wnDluSVGyA_FzQ1wFRo25a4Q1oKfunZ2WgIgCNhHzcPq4L5LhenF35Y?purpose=inline)

**Wireshark**

A graphical network protocol analyzer for inspecting captured traffic and investigating communication behavior.

[Official website](https://www.wireshark.org/?utm_source=chatgpt.com)

Important features:

- Protocol dissection.
- Packet filtering.
- TCP stream reconstruction.
- DNS analysis.
- TLS handshake inspection.
- HTTP inspection.
- Conversation statistics.
- Endpoint statistics.
- I/O graphs.

Example display filters:

```
ip.addr == 192.168.10.25
```

```
tcp.port == 443
```

```
dns
```

```
http.request
```

```
tcp.flags.syn == 1 && tcp.flags.ack == 0
```

```
icmp
```

Display filters select packets already captured; capture filters determine which packets are collected.

### **6.22.3. tcpdump**

[tcpdump command | Linux#](https://images.openai.com/static-rsc-4/nGCgpMGKVXoAzGL_FR_V-WRmi9tpkarlD1K1Ktgs-tn-DFBrZV1H70P0km0RacwvmVX-v7tJkpNsISedZpMYPXgE9fDgVI8WtVEwlgML-nntMqvVV6WM8hGc9Inr1cJEai6UMDtVW4D6TlZC7W6AoIclC4bTfy8VP6fqCVfsdO8?purpose=inline)

**tcpdump**

A command-line packet capture and analysis tool commonly available on Linux and Unix-like systems.

[Official website](https://www.tcpdump.org/?utm_source=chatgpt.com)

Examples:

```
# Display available interfaces
sudo tcpdump -D

# Capture traffic on a specific interface
sudo tcpdump -i eth0

# Capture traffic involving a specific host
sudo tcpdump -i eth0 host 192.168.10.25

# Capture TCP traffic on port 443
sudo tcpdump -i eth0 tcp port 443

# Save a capture
sudo tcpdump -i eth0 -w network-capture.pcap

# Read a saved capture
tcpdump -r network-capture.pcap
```

Capture files may contain credentials, personal information, session data, or payment-related information. Restrict capture scope, storage, access, and retention.

### **6.22.4. Connection inspection**

Linux:

```
ss -tulpn
ss -antp
ip route
ip neigh
```

Windows:

```
Get-NetTCPConnection
Get-NetUDPEndpoint
Get-NetRoute
Get-NetNeighbor
```

These commands help identify listening services, active connections, routes, and local neighbor information.

### **6.22.5. Network forensic considerations**

- Preserve original packet captures.
- Record capture interfaces and filters.
- Synchronize system clocks.
- Document capture start and end times.
- Calculate hashes of evidence files.
- Protect sensitive payloads.
- Record analysis filters and tools.
- Correlate network evidence with endpoint and application logs.
- Distinguish observed facts from inferred behavior.

## **6.23. Network discovery and security assessment tools**

The following tools form a practical network security toolkit.

[20 Awesome Nmap Command Examples in Linux](https://images.openai.com/static-rsc-4/bwKzTO4o7AyJJZZHD61LFLQUi1bXe8r1U2aGA3PosTrTxKVwLx52ysBH3X67AWMBwW5Typ7i-hHL6YAg0n66h2RZ-k7A47IzGtpU90WZzqqDqFHpXT-LTmWIiwe7erG-S3Wr-H63KOJuV-W0Dj3oRw7wBVzHbIwUN32NXQlSgHQ?purpose=inline)

**Nmap**

Host discovery, port scanning, service identification, and authorized network assessment.

[Official website](https://nmap.org/?utm_source=chatgpt.com)

**Masscan**

High-speed port discovery. Its speed requires careful rate control and strict authorization.

[Source repository](https://github.com/robertdavidgraham/masscan?utm_source=chatgpt.com)

[TryHackMe: Zeek Exercises Walkthrough (SOC Level 1)](https://images.openai.com/static-rsc-4/qAwS_NlqNk3DgBdrcWvmeGsPFBFi7lqIwLN4xdbLIdTZi1z5ydf96mEvdZcGMok_9n7rNrYxoxHXYtU953eXO-oiJJBA_tHbAerL79z2D_OOd6SpnTZMH5S3sAh2fJ-ggiSRUJ5tXG4jCXUWxMeCyQkBt2-Y7YLKr8_K-VpIk0c?purpose=inline)

**Zeek**

Network protocol analysis, event generation, and security monitoring.

[Official website](https://zeek.org/?utm_source=chatgpt.com)

**Suricata**

Intrusion detection, intrusion prevention, and network security monitoring.

[Official website](https://suricata.io/?utm_source=chatgpt.com)

[BSI  -  Federal Office for Information Security - Open Vulnerability Assessment system (OpenVAS)](https://images.openai.com/static-rsc-4/O17oY1KC2iA2yFpCyB_Ajj3hbYinocLG13hk6J8aWZn1rLJQLE4vCxWriUGVUe-t7LGiBDhlXsz5xz_wwOizVNfh3bsTdql8FHq4yRFApAW5TuckwMYdj1pIB3ceQFpvv4SN7GfDan1EfHr13aTvqD_9vVXWlD-Fh3TxI5i9I4U?purpose=inline)

**Greenbone Community Edition**

Vulnerability scanning and security assessment.

[Community Edition](https://www.greenbone.net/en/community-edition/?utm_source=chatgpt.com)

[6 Daten analysieren - OPENVAS REPORT – Version 1.3.0](https://images.openai.com/static-rsc-4/jDMq1zkve-9L56sdRv_BO1wD54Lrb4WapfQwl2RTM_viCv-u9lJs_NNXX3BQpLOM4Cu52wJ7N0SPjdywB_qR2oPmuojKFvEeA8CY999wq1TonDDiESSZ9B0If7cPhdqe8KdNgW5w13s-6EQkGNSwwyBwBj11M_iQjUBH0LCSFwY?purpose=inline)

**OpenVAS**

Vulnerability scanning within the Greenbone ecosystem.

[Documentation](https://greenbone.github.io/docs/?utm_source=chatgpt.com)

Other useful tools:

| Tool       | Main purpose                                   |
| ---------- | ---------------------------------------------- |
| Netcat     | Basic network connection testing               |
| Socat      | Advanced socket and stream relay               |
| iperf3     | Network throughput testing                     |
| mtr        | Combined route and packet-loss diagnostics     |
| Traceroute | Path discovery                                 |
| Dig        | DNS query and troubleshooting                  |
| Nslookup   | DNS lookup                                     |
| Fping      | Multiple-host reachability testing             |
| Zabbix     | Infrastructure monitoring                      |
| Prometheus | Metrics collection                             |
| Grafana    | Monitoring visualization                       |
| OpenNMS    | Network monitoring                             |
| LibreNMS   | Network monitoring                             |
| RITA       | Network traffic analysis                       |
| Arkime     | Large-scale packet capture indexing and search |

**Tool classification:** These projects have different licensing, deployment models, and editions. Check the current project documentation before selecting a tool for production use.

## **6.24. Enterprise network security architecture**

An enterprise network should be designed around business requirements, explicit trust boundaries, least privilege, and continuous monitoring.

### **6.24.1. Traditional three-tier architecture**

```
                  INTERNET
                     |
                     v
               EDGE FIREWALL
                     |
                     v
               CORE NETWORK
                     |
          +----------+----------+
          |          |          |
          v          v          v
        ACCESS    DISTRIBUTION  DATA CENTER
          |          |          |
          v          v          v
       Endpoints   VLANs      Server Zones
```

The exact number of network tiers depends on the organization and its architecture.

### **6.24.2. DMZ architecture**

A Demilitarized Zone (DMZ) is a network segment used to isolate services that must communicate with external networks.

```
                 INTERNET
                     |
                     v
               EDGE FIREWALL
                     |
                     v
                    DMZ
                     |
            +--------+--------+
            |                 |
            v                 v
        WAF / Proxy        Public DNS
            |
            v
        API Gateway
            |
            v
        INTERNAL FIREWALL
            |
            v
      APPLICATION NETWORK
            |
            v
        DATABASE ZONE
```

A DMZ should not be treated as a trusted extension of the internal network.

Public-facing systems should have only the access they need to reach internal resources.

### **6.24.3. Secure enterprise network zones**

A mature network may separate:

| Zone             | Purpose                              |
| ---------------- | ------------------------------------ |
| User zone        | Employee endpoints                   |
| Server zone      | Internal application servers         |
| Database zone    | Database infrastructure              |
| DMZ              | Public-facing services               |
| Management zone  | Infrastructure administration        |
| Security zone    | SIEM, monitoring, and security tools |
| Backup zone      | Backup and recovery systems          |
| Development zone | Development infrastructure           |
| QA/UAT zone      | Testing infrastructure               |
| Production zone  | Live business systems                |
| Payment zone     | Payment processing infrastructure    |
| IoT zone         | Connected devices and terminals      |

### **6.24.4. Network segmentation for payment systems**

Payment infrastructure requires particularly careful segmentation.

A simplified payment architecture:

```
              MERCHANT / POS TERMINALS
                         |
                         v
                  SECURE ACCESS ZONE
                         |
                         v
                    POS GATEWAY
                         |
                         v
                 PAYMENT APPLICATION
                         |
                         v
                  CORE PAYMENT SWITCH
                         |
              +----------+----------+
              |                     |
              v                     v
          HSM SERVICES          ACQUIRER LINKS
              |                     |
              v                     v
        KEY OPERATIONS          BANK / FI SYSTEMS
```

Additional infrastructure may include:

- Terminal Management System (TMS).
- Remote Key Injection (RKI).
- Merchant management.
- Transaction routing.
- Reconciliation services.
- Fraud monitoring.
- Monitoring and logging.
- Administrative consoles.

Security design principles:

1. Separate POS terminal communication from administrative interfaces.
2. Restrict terminal communication to approved gateways.
3. Restrict access to HSM interfaces.
4. Isolate key-management infrastructure.
5. Separate production and non-production payment environments.
6. Restrict database access to approved application services.
7. Monitor administrative and remote-management access.
8. Encrypt communication between trusted components.
9. Use mutual authentication for service-to-service communication where appropriate.
10. Centralize security monitoring without exposing sensitive payment data.

Network segmentation supports PCI DSS scope reduction, but it does not automatically establish compliance or remove systems from scope. Scope must be evaluated against the actual environment, data flows, and applicable PCI DSS requirements.

## **6.25. Cloud networking and infrastructure security**

Cloud networks provide software-defined networking services that resemble traditional network functions but have provider-specific behavior and control planes.

### **6.25.1. Core cloud networking concepts**

- Virtual Private Cloud (VPC).
- Virtual Network (VNet).
- Subnets.
- Route tables.
- Internet gateways.
- NAT gateways.
- Security groups.
- Network ACLs.
- Private endpoints.
- Load balancers.
- Peering.
- Transit gateways.
- VPN gateways.
- Private DNS.

### **6.25.2. Cloud network architecture**

```
                   INTERNET
                       |
                       v
               CLOUD EDGE GATEWAY
                       |
                       v
                 PUBLIC SUBNET
                       |
                       v
                LOAD BALANCER
                       |
                       v
                PRIVATE SUBNET
                       |
                +------+------+
                |             |
                v             v
             API-1          API-2
                |             |
                +------+------+
                       |
                       v
                 DATABASE SUBNET
                       |
                       v
                    DATABASE
```

### **6.25.3. Cloud network security controls**

- Private-by-default resources.
- Restricted security groups.
- Explicit route policies.
- Controlled egress.
- Private service endpoints.
- Network flow logging.
- DDoS protection.
- Network segmentation.
- Centralized firewall management.
- Administrative access restrictions.
- Infrastructure-as-code reviews.

### **6.25.4. Cloud-specific risks**

| Risk                    | Example                                                    |
| ----------------------- | ---------------------------------------------------------- |
| Public exposure         | Database accidentally exposed to the Internet              |
| Excessive permissions   | Security group permits all inbound traffic                 |
| Uncontrolled egress     | Workloads can connect to arbitrary external services       |
| Weak network boundaries | Production and development share unrestricted connectivity |
| Misconfigured peering   | Unintended cross-environment access                        |
| Insecure management     | Administrative services exposed publicly                   |
| Logging gaps            | Missing flow logs or insufficient retention                |
| DNS weaknesses          | Insecure internal DNS configuration                        |

### **6.25.5. Cloud networking tools**

- Prowler.
- ScoutSuite.
- Checkov.
- Trivy.
- Terraform.
- OpenTofu.

Their roles overlap in some areas, but they should not be treated as interchangeable. Select tools based on supported providers, policy coverage, licensing, and operational requirements.

## **6.26. Network monitoring and detection engineering**

A secure network requires continuous visibility into traffic and infrastructure changes.

### **6.26.1. Network monitoring architecture**

```
             NETWORK TRAFFIC
                    |
          +---------+---------+
          |                   |
          v                   v
       TAP/SPAN             FLOW DATA
          |                   |
          v                   v
       Zeek /             NetFlow /
       Suricata           IPFIX
          |                   |
          +---------+---------+
                    |
                    v
             LOG COLLECTION
                    |
                    v
                 SIEM
                    |
          +---------+---------+
          |                   |
          v                   v
       Detection           Alerting
          |                   |
          +---------+---------+
                    |
                    v
             SOC INVESTIGATION
```

### **6.26.2. Network telemetry types**

| Telemetry      | What it provides                     |
| -------------- | ------------------------------------ |
| Packet capture | Detailed packet-level evidence       |
| NetFlow        | Network flow metadata                |
| IPFIX          | Standardized flow information export |
| DNS logs       | Domain resolution activity           |
| Firewall logs  | Allowed and denied connections       |
| Proxy logs     | Web access activity                  |
| VPN logs       | Remote access events                 |
| IDS/IPS alerts | Detected suspicious traffic          |
| Zeek logs      | Protocol-level network metadata      |
| DHCP logs      | Address assignment activity          |

### **6.26.3. Network detection examples**

Potential detection hypotheses:

1. An endpoint contacts a domain never previously observed in the environment.
2. A workstation establishes connections to multiple internal servers outside its normal behavior.
3. A database server initiates unexpected Internet connections.
4. A device makes repeated failed connections to many ports.
5. A server generates unusual DNS query volume.
6. A remote-access account connects from an unexpected location or device.
7. A network management interface becomes accessible from a user subnet.
8. A payment terminal communicates with an unapproved destination.

These are investigation triggers, not automatic proof of compromise.

### **6.26.4. Network security monitoring tools**

| Tool           | Role                                            |
| -------------- | ----------------------------------------------- |
| Zeek           | Protocol metadata and event analysis            |
| Suricata       | Network IDS/IPS and protocol inspection         |
| Snort          | Network intrusion detection and prevention      |
| Arkime         | Packet capture indexing and investigation       |
| Security Onion | Integrated network security monitoring platform |
| Wazuh          | Endpoint and security event monitoring          |
| Grafana        | Metrics and dashboard visualization             |
| Prometheus     | Metrics collection and alerting                 |
| OpenSearch     | Search and analysis of security data            |

## **6.27. Network security hardening checklist**

### **Infrastructure**

- Maintain a current network topology.
- Maintain a network asset inventory.
- Remove unused services and interfaces.
- Restrict infrastructure management access.
- Separate management and production traffic.
- Secure switch and router configurations.
- Review routing policies.
- Monitor network configuration changes.

### **Addressing and routing**

- Maintain documented IP address allocations.
- Review IPv4 and IPv6 exposure.
- Restrict unauthorized routing advertisements.
- Apply appropriate ingress and egress filtering.
- Monitor route changes.
- Protect network management protocols.

### **Switching and segmentation**

- Use dedicated VLANs for security zones.
- Restrict trunk configuration.
- Disable unused switch ports.
- Protect switch management interfaces.
- Apply inter-VLAN access policies.
- Review native VLAN configuration.
- Enable suitable Layer 2 protections.

### **Network services**

- Disable Telnet and unnecessary cleartext services.
- Restrict SSH access.
- Restrict database ports.
- Secure DNS and DHCP.
- Protect SNMP configurations.
- Restrict RDP and remote administration.
- Review public-facing services.
- Apply secure TLS configurations.

### **Firewalls and remote access**

- Apply default-deny inbound policy where appropriate.
- Review outbound connectivity.
- Remove obsolete firewall rules.
- Require MFA for remote access.
- Restrict VPN access by role and device.
- Monitor administrative sessions.
- Review split-tunnel configurations.
- Test firewall policy changes.

### **Monitoring and response**

- Centralize firewall logs.
- Collect DNS and DHCP telemetry.
- Monitor unusual network flows.
- Deploy appropriate IDS/IPS capabilities.
- Maintain packet capture capability for investigations.
- Synchronize system clocks.
- Define network incident response procedures.
- Test network recovery and containment procedures.

## **6.28. Practical Lab 06 — Network discovery, segmentation and monitoring**



Practical laboratory

Intermediate–Advanced



**Objective:** Build a small isolated enterprise network, discover its assets, inspect traffic, implement network segmentation, and validate monitoring.

### **Laboratory architecture**

Use a virtualization platform such as VirtualBox, VMware, or an equivalent environment.

```
                   HOST MACHINE
                        |
                        v
                  VIRTUAL SWITCH
                        |
             +----------+----------+
             |          |          |
             v          v          v
          NETWORK A  NETWORK B  NETWORK C
          USERS      SERVERS    MANAGEMENT
             |          |          |
             v          v          v
          Linux VM   Web/API VM  Monitoring VM
                        |
                        v
                   Test Database
```

Suggested test network:

| Network    | Example subnet    | Purpose        |
| ---------- | ----------------- | -------------- |
| Users      | `192.168.10.0/24` | Workstation    |
| Servers    | `192.168.20.0/24` | Web and API    |
| Management | `192.168.30.0/24` | Administration |
| Monitoring | `192.168.40.0/24` | Security tools |

The networks should be isolated from production and configured so that only explicitly required communication is permitted.

### **Phase 1 — Network design**

Create:

- Network topology.
- IP address allocation.
- Subnet plan.
- Routing plan.
- Security zones.
- Firewall policy.

Document which systems are allowed to communicate.

### **Phase 2 — Network discovery**

On your own isolated test network:

```
ip addr
ip route
ip neigh
```

Use Nmap for basic host and service discovery:

```
nmap -sn 192.168.10.0/24
```

For a specific test host:

```
nmap -sV 192.168.20.10
```

These are intended for authorized lab assets. Do not scan external networks without explicit permission.

### **Phase 3 — Packet inspection**

Capture test traffic:

```
sudo tcpdump -i eth0 -w lab-network.pcap
```

Open the capture in Wireshark.

Identify:

- ARP requests and replies.
- DNS queries.
- TCP connection establishment.
- TLS handshakes.
- HTTP requests, if using a deliberately unencrypted lab service.
- ICMP traffic.

### **Phase 4 — Segmentation**

Implement firewall rules so that:

- User systems can access approved application endpoints.
- Application servers can access only their required databases.
- Management access is restricted to the management network.
- Database access from user networks is blocked.
- Monitoring systems can collect required telemetry.

Test both allowed and denied traffic.

### **Phase 5 — Monitoring**

Deploy one or more of:

- Zeek.
- Suricata.
- Wazuh.
- Wireshark.

Generate ordinary benign test traffic and verify that logs and alerts are collected.

### **Phase 6 — Security assessment**

Identify:

- Unnecessary open ports.
- Excessive network access.
- Missing firewall restrictions.
- Unprotected management services.
- Incorrect DNS configuration.
- Inadequate monitoring.
- IPv4/IPv6 policy differences.

### **Phase 7 — Final report**

Use the following Markdown template:

```
# Network Security Assessment

## 1. Assessment Details
Assessment ID:
Date:
Assessor:
Environment:
Authorization:

## 2. Network Topology

## 3. IP Addressing and Subnetting

## 4. Asset Discovery

## 5. Open Services and Ports

## 6. Routing and Switching

## 7. Firewall and Segmentation

## 8. DNS and DHCP

## 9. TLS and Secure Communication

## 10. Network Monitoring

## 11. Findings and Risk Ratings

## 12. Remediation Plan

## 13. Retest Results

## 14. Conclusion
```

### **Completion checklist**

- Network topology documented.
- IP addressing plan prepared.
- Subnet calculations verified.
- Test systems discovered.
- Open services identified.
- Packet captures collected.
- DNS and DHCP examined.
- Firewall policies implemented.
- Network segmentation validated.
- Monitoring deployed.
- Security findings documented.
- Remediation and retesting completed.

## **6.29. Advanced practical assignments**

Beyond the main laboratory, complete these exercises to strengthen your network engineering skills.

1. Design a three-tier enterprise network with a DMZ.
2. Design a segmented network for a payment-processing organization.
3. Build an IPv4 subnetting plan for a multi-department organization.
4. Develop an IPv6 addressing and security plan.
5. Compare stateful and stateless firewall architectures.
6. Design a site-to-site VPN architecture.
7. Design a remote-access architecture using MFA and device validation.
8. Analyze a PCAP containing DNS, TCP, and TLS communication.
9. Create a network detection hypothesis for suspicious DNS behavior.
10. Develop a network asset discovery procedure.
11. Design an internal network monitoring architecture using Zeek and Suricata.
12. Evaluate a cloud VPC/VNet architecture for segmentation weaknesses.
13. Develop an infrastructure firewall change-management process.
14. Design secure communication between a POS terminal, payment gateway, and HSM middleware.
15. Build an automated network configuration compliance checker.

## **6.30. Knowledge assessment**

### **Conceptual questions**

1. Explain the OSI and TCP/IP models.
2. Describe encapsulation and decapsulation.
3. Differentiate MAC addressing and IP addressing.
4. Explain ARP and its security limitations.
5. What is IPv4 subnetting?
6. Explain CIDR and subnet masks.
7. Compare IPv4 and IPv6.
8. Explain TCP connection establishment.
9. Differentiate TCP and UDP.
10. Explain ICMP and its diagnostic role.
11. Differentiate switching and routing.
12. Explain VLAN tagging and trunk ports.
13. What is network segmentation?
14. Explain NAT and why it is not equivalent to a firewall.
15. Describe recursive and authoritative DNS resolution.
16. Explain DNSSEC and encrypted DNS.
17. Describe the DHCP DORA process.
18. Explain the role of common network ports.
19. Differentiate HTTP and HTTPS.
20. Explain TLS certificates and certificate validation.
21. What is mutual TLS?
22. Differentiate packet filtering and stateful firewalls.
23. Explain remote-access and site-to-site VPNs.
24. Differentiate forward proxies and reverse proxies.
25. Explain ARP poisoning, DNS poisoning, and man-in-the-middle attacks.
26. Describe common DDoS categories.
27. Explain packet capture and network forensic evidence.
28. Differentiate IDS and IPS.
29. Explain how Zeek and Suricata complement one another.
30. Design a segmented payment-processing network.

## **6.31. Primary references and documentation**

### **Networking fundamentals**

- [RFC Editor — Internet standards and specifications](https://www.rfc-editor.org/?utm_source=chatgpt.com)
- [IANA Service Name and Transport Protocol Port Number Registry](https://www.iana.org/assignments/port-numbers/port-numbers.xhtml?utm_source=chatgpt.com)
- [RFC 9293 — Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293?utm_source=chatgpt.com)
- [RFC 8200 — IPv6 Specification](https://www.rfc-editor.org/rfc/rfc8200?utm_source=chatgpt.com)
- [RFC 1035 — Domain Names](https://www.rfc-editor.org/rfc/rfc1035?utm_source=chatgpt.com)
- [RFC 2131 — DHCP](https://www.rfc-editor.org/rfc/rfc2131?utm_source=chatgpt.com)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446?utm_source=chatgpt.com)

### **Network security**

- [CISA Secure Network Infrastructure resources](https://www.cisa.gov/resources-tools/resources/secure-network-infrastructure?utm_source=chatgpt.com)
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework?utm_source=chatgpt.com)
- [NIST SP 800-41 — Guidelines on Firewalls and Firewall Policy](https://csrc.nist.gov/pubs/sp/800/41/r1/final?utm_source=chatgpt.com)
- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks?utm_source=chatgpt.com)

### **Network tools**

- [Nmap Reference Guide](https://nmap.org/book/?utm_source=chatgpt.com)
- [Wireshark Documentation](https://www.wireshark.org/docs/?utm_source=chatgpt.com)
- [Zeek Documentation](https://docs.zeek.org/?utm_source=chatgpt.com)
- [Suricata Documentation](https://docs.suricata.io/?utm_source=chatgpt.com)
- [pfSense Documentation](https://docs.netgate.com/pfsense/en/latest/?utm_source=chatgpt.com)
- [WireGuard](https://www.wireguard.com/?utm_source=chatgpt.com)
- [OpenVPN Community Resources](https://openvpn.net/community-resources/?utm_source=chatgpt.com)

## **6.32. Chapter summary**

Networking and infrastructure security provide the foundation for understanding how systems communicate and how communication boundaries can be protected.

The key subjects covered were:

- OSI and TCP/IP models.
- Ethernet, MAC addresses, and ARP.
- IPv4, IPv6, subnetting, and CIDR.
- TCP, UDP, and ICMP.
- Switching, routing, and VLANs.
- NAT, DNS, and DHCP.
- HTTP, HTTPS, and TLS.
- Firewalls, VPNs, proxies, and load balancers.
- Network attacks and defensive controls.
- Packet analysis and network forensics.
- Enterprise, payment, and cloud network security.
- IDS, IPS, SIEM, and network monitoring.

A capable security engineer should be able to trace a communication path, identify the systems and protocols involved, understand the trust boundaries, and determine whether the communication is appropriately authenticated, authorized, encrypted, monitored, and restricted.

## **Volume VI — Learning progress**

**Part II — Technical Foundations for Offensive and Defensive Operations**

2 of 4 chapters

50% complete

Chapter 05 — Linux, Windows and Operating System Internals

Chapter 06 — Networking and Infrastructure Security

Chapter 07 — Cryptography, Identity and Trust Infrastructure

Chapter 08 — Programming and Security Automation

**Next: Chapter 07 — Cryptography, Identity and Trust Infrastructure**

The next chapter will cover cryptographic foundations, symmetric and asymmetric encryption, hashing, MACs, digital signatures, PKI, certificates, TLS trust, key management, HSMs, authentication, authorization, OAuth 2.0, OpenID Connect, SAML, Kerberos, MFA, secrets management, and payment-system cryptographic architecture.