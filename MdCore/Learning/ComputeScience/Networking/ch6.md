# **Volume IV — Networking Engineering**

## **Chapter 06 — IPv4, IPv6, Subnetting, CIDR, and Address Management**



Chapter 06

Volume IV

IP Addressing · Subnetting · Network Planning



# **1. Introduction to Internet Protocol Addressing**

Internet Protocol (IP) addressing is one of the fundamental mechanisms that makes large-scale internetwork communication possible.

Ethernet MAC addresses support delivery across a local link. IP addresses provide logical addressing that allows devices to communicate across multiple interconnected networks.

An IP address identifies a network-layer interface within an IP addressing architecture.

It enables networking systems to determine:

- Which logical network a destination belongs to.
- Whether a destination is directly reachable on a local link.
- Which router should receive traffic for a remote destination.
- Which source address should be used for communication.
- How routing systems should forward packets.

The two principal versions are:

- **IPv4:** Internet Protocol version 4, using 32-bit addresses.
- **IPv6:** Internet Protocol version 6, using 128-bit addresses.

Both remain important in modern enterprise, cloud, embedded, telecommunications, and Internet infrastructure.

## **1.1 Logical addressing versus physical addressing**

Consider a computer connected to an Ethernet LAN.

```
+--------------------------------------+
| Host A                               |
|                                      |
| IPv4: 192.168.10.10                  |
| MAC:  00:11:22:33:44:55              |
+------------------+-------------------+
                   |
                   | Ethernet
                   |
             +-----+------+
             | Switch     |
             +-----+------+
                   |
                   |
             +-----+------+
             | Router     |
             |            |
             | LAN:       |
             | 192.168.10.1
             +-----+------+
                   |
                   |
              Remote Network
```

The MAC address is used for local link delivery.

The IP address identifies the logical network-layer endpoint.

When a packet crosses a router, its link-layer encapsulation is replaced for the next link. Its source and destination IP addresses ordinarily remain unchanged, except where functions such as NAT or tunneling modify the packet.

## **1.2 IPv4 and IPv6 comparison**

| Property           | IPv4                                                   | IPv6                        |
| ------------------ | ------------------------------------------------------ | --------------------------- |
| Address size       | 32 bits                                                | 128 bits                    |
| Address notation   | Dotted decimal                                         | Colon-separated hexadecimal |
| Address space      | \\(2^{32}\\)                                           | \\(2^{128}\\)               |
| Header size        | Variable, minimum 20 bytes                             | Fixed 40-byte base header   |
| Broadcast          | Supported                                              | Not supported               |
| Multicast          | Supported                                              | Supported                   |
| Address resolution | ARP                                                    | Neighbor Discovery          |
| Fragmentation      | Source and routers may fragment, subject to conditions | Source only                 |
| Configuration      | Static or DHCP                                         | Static, SLAAC, DHCPv6       |
| IP header checksum | Present                                                | Not present                 |

IPv6 was developed primarily to address limitations in IPv4, especially the exhaustion of globally unique IPv4 addresses, while also introducing architectural improvements.

# **2. Binary Foundations of IP Addressing**

IP addressing is fundamentally based on binary numbers.

To understand subnetting, routing, and address allocation, engineers must be comfortable converting between binary and decimal representations.

## **2.1 Binary number system**

Binary uses only two digits:

\\[ 0,\ 1 \\]

Each binary position represents a power of two.

For an 8-bit value:

| Bit position | 7   | 6  | 5  | 4  | 3 | 2 | 1 | 0 |
| ------------ | --- | -- | -- | -- | - | - | - | - |
| Weight       | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

Consider:

\\[ 11000000_2 \\]

Its decimal value is:

\\[ 128+64=192 \\]

Therefore:

\\[ 11000000_2=192\_{10} \\]

## **2.2 Binary-to-decimal conversion**

Example:

\\[ 10101100_2 \\]

Expand using positional weights:

\\[ 128+0+32+0+8+4+0+0 \\]

\\[ =172 \\]

Thus:

\\[ 10101100_2=172\_{10} \\]

## **2.3 Decimal-to-binary conversion**

Convert decimal 200 into binary.

Find the powers of two that sum to 200:

\\[ 200=128+64+8 \\]

Therefore:

```
128 64 32 16 8 4 2 1
 1  1  0  0 1 0 0 0
```

\\[ 200\_{10}=11001000_2 \\]

## **2.4 IPv4 as four octets**

An IPv4 address contains 32 bits, divided into four 8-bit groups called octets.

Example:

```
192.168.10.25
```

Binary representation:

```
192       168       10        25
11000000.10101000.00001010.00011001
```

The complete address contains:

\\[ 4 \times 8=32\text{ bits} \\]

## **2.5 Hexadecimal number system**

IPv6 uses hexadecimal notation.

Hexadecimal contains sixteen symbols:

```
0 1 2 3 4 5 6 7 8 9 A B C D E F
```

Each hexadecimal digit represents four binary bits.

| Hexadecimal | Binary | Decimal |
| ----------- | ------ | ------- |
| 0           | 0000   | 0       |
| 1           | 0001   | 1       |
| 2           | 0010   | 2       |
| 7           | 0111   | 7       |
| 8           | 1000   | 8       |
| A           | 1010   | 10      |
| B           | 1011   | 11      |
| C           | 1100   | 12      |
| D           | 1101   | 13      |
| E           | 1110   | 14      |
| F           | 1111   | 15      |

Hexadecimal is useful because it represents long binary values compactly.

# **3. IPv4 Architecture**

IPv4 is a connectionless network-layer protocol specified originally in RFC 791 and subsequently updated by other specifications.

It provides:

- Logical addressing.
- Packet forwarding.
- Best-effort delivery.
- Fragmentation mechanisms.
- Protocol multiplexing.
- Packet lifetime management.

IPv4 does not guarantee packet delivery, ordering, or duplicate suppression.

These functions, where required, are implemented by higher-level protocols.

## **3.1 IPv4 address structure**

An IPv4 address is a 32-bit number.

It is normally written as four decimal octets separated by periods.

Example:

```
192.168.10.25
```

Each octet has a value from 0 to 255.

The theoretical IPv4 address space is:

\\[ 2^{32}=4,294,967,296 \\]

This is approximately 4.29 billion possible bit patterns.

Not all these addresses are available for ordinary host assignment because some are reserved for special purposes.

## **3.2 Network and host portions**

An IPv4 address is interpreted using a prefix length or subnet mask.

The prefix identifies the network portion.

The remaining bits represent the host portion within that subnet.

Example:

```
IP address: 192.168.10.25/24

Network portion:
192.168.10

Host portion:
25
```

Binary interpretation:

```
11000000.10101000.00001010.00011001
<----------- 24 bits -----------><8>
```

The `/24` prefix means the first 24 bits represent the network prefix.

## **3.3 IPv4 subnet mask**

A subnet mask identifies which address bits belong to the network prefix.

Example:

```
255.255.255.0
```

Binary:

```
11111111.11111111.11111111.00000000
```

This contains:

- 24 network bits.
- 8 host bits.

Therefore:

```
192.168.10.25/24
```

is equivalent to:

```
IP address: 192.168.10.25
Subnet mask: 255.255.255.0
```

## **3.4 Prefix notation**

CIDR prefix notation represents the number of leading network bits.

Examples:

| Prefix | Subnet mask       |
| ------ | ----------------- |
| `/8`   | `255.0.0.0`       |
| `/16`  | `255.255.0.0`     |
| `/24`  | `255.255.255.0`   |
| `/25`  | `255.255.255.128` |
| `/26`  | `255.255.255.192` |
| `/27`  | `255.255.255.224` |
| `/28`  | `255.255.255.240` |
| `/29`  | `255.255.255.248` |
| `/30`  | `255.255.255.252` |
| `/31`  | `255.255.255.254` |
| `/32`  | `255.255.255.255` |

A `/32` represents one specific IPv4 address.

A `/31` is useful for point-to-point links under RFC 3021, where both addresses can be used as endpoint addresses.

# **4. IPv4 Address Classes and Their Historical Limitations**

Early IPv4 allocation used classful addressing.

The address space was divided into classes based on leading bits.

## **4.1 Classful addressing**

| Class | First octet range | Default prefix | Historical purpose    |
| ----- | ----------------- | -------------- | --------------------- |
| A     | 1–126             | /8             | Large networks        |
| B     | 128–191           | /16            | Medium networks       |
| C     | 192–223           | /24            | Small networks        |
| D     | 224–239           | N/A            | Multicast             |
| E     | 240–255           | N/A            | Reserved/experimental |

The first octet value 127 is reserved for loopback purposes.

Classful addressing was simple but inefficient.

For example, an organization needing 500 addresses might receive a much larger allocation than necessary.

This contributed to inefficient address-space utilization.

## **4.2 Why classful addressing was replaced**

Classful addressing imposed rigid network boundaries.

CIDR introduced flexible prefix lengths.

This enabled:

- More efficient allocation.
- Variable-length subnets.
- Route aggregation.
- Better use of IPv4 address space.
- More flexible routing design.

Modern IPv4 engineering uses CIDR rather than classful assumptions.

# **5. CIDR — Classless Inter-Domain Routing**

CIDR is a method of representing IP network prefixes using arbitrary prefix lengths.

It is specified in RFC 4632 and related standards.

Example:

```
192.168.10.0/24
```

The `/24` indicates that the first 24 bits are the network prefix.

CIDR is fundamental to modern IP addressing and routing.

## **5.1 Address capacity calculation**

For an IPv4 prefix of length \\(p\\):

\\[ \text{Total addresses}=2^{32-p} \\]

For conventional subnets with separate network and broadcast addresses:

\\[ \text{Usable hosts}=2^{32-p}-2 \\]

The subtraction of two does not apply universally. In particular, `/31` point-to-point links and `/32` host routes have special semantics.

## **5.2 Common subnet sizes**

| Prefix | Total addresses | Conventional usable hosts           |
| ------ | --------------- | ----------------------------------- |
| `/24`  | 256             | 254                                 |
| `/25`  | 128             | 126                                 |
| `/26`  | 64              | 62                                  |
| `/27`  | 32              | 30                                  |
| `/28`  | 16              | 14                                  |
| `/29`  | 8               | 6                                   |
| `/30`  | 4               | 2                                   |
| `/31`  | 2               | 2 on supported point-to-point links |
| `/32`  | 1               | One specific address                |

## **5.3 Calculating subnet size**

Suppose the network is:

```
192.168.10.0/26
```

The number of host bits is:

\\[ 32-26=6 \\]

Total addresses:

\\[ 2^6=64 \\]

Conventional usable hosts:

\\[ 64-2=62 \\]

The subnet contains 64 addresses.

Its address range is:

```
192.168.10.0 - 192.168.10.63
```

For a conventional broadcast subnet:

- Network address: `192.168.10.0`
- First usable host: `192.168.10.1`
- Last usable host: `192.168.10.62`
- Broadcast address: `192.168.10.63`

## **5.4 CIDR aggregation**

CIDR allows multiple contiguous networks to be represented by a shorter common prefix when their boundaries are correctly aligned.

For example:

```
192.168.0.0/24
192.168.1.0/24
192.168.2.0/24
192.168.3.0/24
```

These four contiguous `/24` networks can be summarized as:

```
192.168.0.0/22
```

This is possible because:

\\[ 4 \times 256=1024 \\]

And:

\\[ 2^{32-22}=1024 \\]

Route aggregation reduces routing-table size and simplifies network advertisements.

# **6. Subnetting Fundamentals**

Subnetting divides a larger IP network into smaller logical networks.

It is one of the most important skills in network engineering.

Reasons for subnetting include:

- Reducing broadcast-domain size.
- Separating organizational departments.
- Improving security segmentation.
- Organizing address allocation.
- Supporting routing hierarchy.
- Isolating operational faults.
- Allocating addresses efficiently.

## **6.1 Borrowing host bits**

Suppose we have:

```
192.168.10.0/24
```

We want to divide it into four equal subnets.

A `/24` contains 8 host bits.

Four subnets require:

\\[ 2^2=4 \\]

Therefore, borrow two host bits.

New prefix:

\\[ 24+2=26 \\]

Each subnet becomes `/26`.

## **6.2 Resulting subnets**

**Original network**

# **192.168.10.0/24**

256 total addresses

**Four resulting subnets**

**Subnet 1**

## **192.168.10.0/26**

Last octet: 0–63

62 conventional hosts

**Subnet 2**

## **192.168.10.64/26**

Last octet: 64–127

62 conventional hosts

**Subnet 3**

## **192.168.10.128/26**

Last octet: 128–191

62 conventional hosts

**Subnet 4**

## **192.168.10.192/26**

Last octet: 192–255

62 conventional hosts

## **6.3 Block size method**

The block size is calculated from the subnet mask in the octet where the prefix boundary occurs.

\\[ \text{Block size}=256-\text{Mask octet} \\]

For `/26`:

```
Subnet mask: 255.255.255.192
```

Block size:

\\[ 256-192=64 \\]

Therefore, network addresses increase in increments of 64:

```
0
64
128
192
```

This method is particularly useful for manual subnet calculations.

# **7. Detailed Subnet Calculation**

Consider:

```
IP address: 192.168.50.77/27
```

We need to identify:

1. Subnet mask.
2. Network address.
3. Broadcast address.
4. First usable host.
5. Last usable host.
6. Total addresses.
7. Usable host capacity.

## **7.1 Step 1 — Determine the subnet mask**

A `/27` means:

```
11111111.11111111.11111111.11100000
```

Decimal:

```
255.255.255.224
```

## **7.2 Step 2 — Determine block size**

The last octet is the variable octet.

\\[ 256-224=32 \\]

The subnet ranges are:

```
0–31
32–63
64–95
96–127
128–159
160–191
192–223
224–255
```

## **7.3 Step 3 — Identify the correct range**

The host address ends in 77.

It belongs to:

```
64–95
```

Therefore:

- Network address: `192.168.50.64`
- Broadcast address: `192.168.50.95`

## **7.4 Step 4 — Identify usable addresses**

First usable:

```
192.168.50.65
```

Last usable:

```
192.168.50.94
```

## **7.5 Step 5 — Calculate capacity**

Host bits:

\\[ 32-27=5 \\]

Total addresses:

\\[ 2^5=32 \\]

Conventional usable addresses:

\\[ 32-2=30 \\]

**Calculated subnet**

# **192.168.50.64/27**

| Property        | Value             |
| --------------- | ----------------- |
| Subnet mask     | `255.255.255.224` |
| Network address | `192.168.50.64`   |
| First usable    | `192.168.50.65`   |
| Last usable     | `192.168.50.94`   |
| Broadcast       | `192.168.50.95`   |
| Total addresses | 32                |
| Usable hosts    | 30                |

# **8. Variable-Length Subnet Masking (VLSM)**

VLSM allows different subnet sizes within a larger address allocation.

It is more efficient than dividing every network into equal-sized subnets.

## **8.1 Why VLSM matters**

Consider an organization that needs:

- 100 addresses for office users.
- 50 addresses for development.
- 20 addresses for payment terminals.
- 10 addresses for network management.
- 2 addresses for a point-to-point link.

Assigning `/24` networks to every department would waste significant address space.

VLSM allows each department to receive a suitable prefix.

## **8.2 Allocation strategy**

A common method is to allocate the largest subnet first.

Example parent network:

```
10.10.0.0/23
```

This contains 512 addresses.

Requirements:

| Department     | Required usable hosts |
| -------------- | --------------------- |
| Office         | 100                   |
| Development    | 50                    |
| POS            | 20                    |
| Management     | 10                    |
| Point-to-point | 2                     |

Choose the smallest suitable prefix for each requirement.

| Department     | Prefix | Conventional capacity |
| -------------- | ------ | --------------------- |
| Office         | `/25`  | 126                   |
| Development    | `/26`  | 62                    |
| POS            | `/27`  | 30                    |
| Management     | `/28`  | 14                    |
| Point-to-point | `/31`  | 2 endpoints           |

## **8.3 One valid allocation**

| Department     | Network          | Address range |
| -------------- | ---------------- | ------------- |
| Office         | `10.10.0.0/25`   | `.0–.127`     |
| Development    | `10.10.0.128/26` | `.128–.191`   |
| POS            | `10.10.0.192/27` | `.192–.223`   |
| Management     | `10.10.0.224/28` | `.224–.239`   |
| Point-to-point | `10.10.0.240/31` | `.240–.241`   |

All allocations are aligned and non-overlapping.

The remaining space can be reserved for future growth.

## **8.4 VLSM design principles**

1. Identify actual host requirements.
2. Include infrastructure addresses.
3. Account for expected growth.
4. Allocate the largest subnets first.
5. Use the smallest suitable prefixes.
6. Align subnet boundaries correctly.
7. Avoid overlapping allocations.
8. Document the resulting network plan.
9. Reserve space for future expansion.

# **9. Special-Purpose IPv4 Addresses**

Not all IPv4 addresses are ordinary host addresses.

Some ranges have special purposes.

## **9.1 Private IPv4 address ranges**

RFC 1918 defines three private address ranges.

| Range                         | CIDR             | Address capacity |
| ----------------------------- | ---------------- | ---------------- |
| `10.0.0.0–10.255.255.255`     | `10.0.0.0/8`     | 16,777,216       |
| `172.16.0.0–172.31.255.255`   | `172.16.0.0/12`  | 1,048,576        |
| `192.168.0.0–192.168.255.255` | `192.168.0.0/16` | 65,536           |

These addresses are intended for private internetworks and are not globally routed as ordinary public IPv4 addresses.

They are widely used in:

- Home networks.
- Enterprise LANs.
- Private cloud networks.
- Container environments.
- Industrial networks.
- Payment-terminal networks.

## **9.2 Other important IPv4 ranges**

| Range                | Purpose                                                  |
| -------------------- | -------------------------------------------------------- |
| `127.0.0.0/8`        | Loopback                                                 |
| `169.254.0.0/16`     | IPv4 link-local                                          |
| `100.64.0.0/10`      | Shared address space, commonly used by carrier-grade NAT |
| `224.0.0.0/4`        | Multicast                                                |
| `255.255.255.255/32` | Limited broadcast                                        |
| `192.0.2.0/24`       | Documentation                                            |
| `198.51.100.0/24`    | Documentation                                            |
| `203.0.113.0/24`     | Documentation                                            |

Documentation ranges are useful in examples and training materials.

They should not be used as ordinary production public addresses.

## **9.3 Loopback addressing**

The address:

```
127.0.0.1
```

refers to the local host.

It is commonly called localhost.

Applications use loopback communication to interact with services running on the same machine.

Example:

```
ping 127.0.0.1
```

Loopback traffic does not travel across a physical Ethernet link.

## **9.4 Link-local addressing**

IPv4 link-local addresses belong to:

```
169.254.0.0/16
```

They are used for local-link communication when appropriate address configuration is unavailable.

They are not intended for ordinary routed Internet communication.

# **10. IPv4 Subnetting and Routing Decisions**

A host determines whether a destination is local or remote using its configured address and prefix.

## **10.1 Local destination**

Suppose:

```
Host IP:       192.168.10.10/24
Destination:   192.168.10.20
```

Both addresses belong to:

```
192.168.10.0/24
```

The sender attempts direct link-layer delivery.

For Ethernet, it resolves the destination MAC address using ARP.

## **10.2 Remote destination**

Suppose:

```
Host IP:       192.168.10.10/24
Destination:   203.0.113.20
Gateway:       192.168.10.1
```

The destination is outside the local subnet.

The host forwards the packet to its default gateway.

The Ethernet frame is addressed to the gateway's MAC address.

## **10.3 Subnet calculation using bitwise AND**

The network address can be calculated by applying a bitwise AND between the IP address and subnet mask.

\\[ \text{Network Address}=\text{IP Address}\ \text{AND}\ \text{Subnet Mask} \\]

Example:

```
IP:
11000000.10101000.00001010.00011001

Mask:
11111111.11111111.11111111.00000000
```

Result:

```
11000000.10101000.00001010.00000000
```

Decimal:

```
192.168.10.0
```

This is the network address.

# **11. DHCP — Dynamic Host Configuration Protocol**

DHCP automates IP configuration.

It allows hosts to obtain network parameters without requiring manual configuration for every device.

DHCP for IPv4 is specified primarily by RFC 2131.

## **11.1 DHCP configuration parameters**

A DHCP server may provide:

- IPv4 address.
- Subnet mask.
- Default gateway.
- DNS server addresses.
- Lease duration.
- Domain name.
- Additional configuration options.

## **11.2 DHCP DORA process**

A typical DHCP allocation process uses four main stages.

[Fondamenti di DHCP e DNS per gli amministratori di reti WiFi | Technical Guides — Italiano | Purple](https://images.openai.com/static-rsc-4/HFGmqmSFIc8gXKw-GBrlVPIsFTZjhP3XlC6G7yxhPo8lO8k6pNZuJAeY-mqHOjqZWeyEESXF2jeiD8A69CD_8nJRDYbw0lRoffCvGWYUGoXLUwh76FJgN349TJeCZ7eASngxS7EihZScdKFGKnIV13aWTnkKES4kS1y84G6zPXE?purpose=inline)

[purple.ai](https://www.purple.ai/it-it/guides/dhcp-dns-wifi-fundamentals?utm_source=chatgpt.com)

```
Client                         DHCP Server
  |                                  |
  | -------- DHCPDISCOVER ---------->|
  |                                  |
  |<--------- DHCPOFFER --------------|
  |                                  |
  | -------- DHCPREQUEST ----------->|
  |                                  |
  |<--------- DHCPACK ----------------|
  |                                  |
  |       Configuration Ready        |
```

The four stages are:

1. Discover.
2. Offer.
3. Request.
4. Acknowledge.

This is commonly called DORA.

## **11.3 DHCP lease**

An address is usually leased for a defined duration.

The client attempts to renew its lease before expiration.

Lease management allows addresses to be reused when devices leave the network.

## **11.4 DHCP reservation**

A DHCP reservation associates a particular client identifier, commonly a MAC address, with a predictable IP address.

This is useful for:

- Printers.
- Network devices.
- POS terminals.
- Servers.
- IoT gateways.
- Monitoring systems.

However, a reservation is not a substitute for device authentication.

## **11.5 DHCP security**

Potential DHCP-related threats include:

- Rogue DHCP servers.
- DHCP starvation.
- Incorrect address allocation.
- Unauthorized gateway or DNS configuration.

Common defenses include:

- DHCP snooping.
- Port security.
- Network access control.
- Trusted/untrusted port classification.
- Monitoring and alerting.

# **12. IPv6 Architecture**

IPv6 was developed to provide a much larger address space and modernize Internet Protocol architecture.

It is specified primarily by RFC 8200.

## **12.1 IPv6 address size**

An IPv6 address contains 128 bits.

\\[ 2^{128} \\]

The address space is approximately:

\\[ 3.4 \times 10^{38} \\]

possible addresses.

This is vastly larger than IPv4.

## **12.2 IPv6 address notation**

IPv6 uses eight groups of four hexadecimal digits separated by colons.

Example:

```
2001:0DB8:0000:0000:0000:0000:0000:0001
```

Each hexadecimal group represents 16 bits.

\\[ 8 \times 16=128\text{ bits} \\]

## **12.3 Zero compression**

IPv6 allows consecutive zero groups to be compressed using `::`.

The previous address becomes:

```
2001:DB8::1
```

The double-colon notation may appear only once in a single address.

Otherwise, the original number of omitted groups could not be determined unambiguously.

## **12.4 Leading zero suppression**

Leading zeros within an individual group may be omitted.

For example:

```
2001:0DB8:0000:0000:0000:0000:0000:0001
```

can first be written as:

```
2001:DB8:0:0:0:0:0:1
```

And then compressed as:

```
2001:DB8::1
```

## **12.5 IPv6 prefix notation**

IPv6 also uses CIDR-style prefix notation.

Example:

```
2001:DB8:100:1::/64
```

The first 64 bits represent the network prefix.

A `/64` is widely used for ordinary IPv6 LAN subnets, although different prefix lengths are used for other purposes.

# **13. IPv6 Address Types**

IPv6 defines several important address categories.

## **13.1 Unicast**

A unicast address identifies an individual interface.

Traffic is delivered to one intended destination interface.

Important unicast categories include:

- Global unicast.
- Link-local unicast.
- Unique local.
- Loopback.
- Unspecified.

## **13.2 Global unicast**

Global unicast addresses are intended for globally routable communication.

The commonly allocated global unicast range is:

```
2000::/3
```

Example documentation address:

```
2001:DB8::10
```

The `2001:DB8::/32` range is reserved for documentation and examples under RFC 3849.

## **13.3 Link-local**

IPv6 link-local addresses belong to:

```
FE80::/10
```

They are used for communication within a local link.

Routers do not forward link-local traffic to other links.

Link-local addresses are fundamental to IPv6 Neighbor Discovery and router communication.

## **13.4 Unique local addresses**

Unique Local Addresses (ULAs) belong to:

```
FC00::/7
```

They are intended for local communications and are not globally routed in the public Internet.

Locally generated ULAs are commonly drawn from the `FD00::/8` portion.

They provide a private-style addressing mechanism for IPv6 environments.

## **13.5 Loopback**

IPv6 loopback:

```
::1
```

It is equivalent in purpose to IPv4 `127.0.0.1`.

## **13.6 Unspecified address**

IPv6 unspecified address:

```
::
```

It represents the absence of an address.

It is not a normal destination address for ordinary communication.

## **13.7 Multicast**

IPv6 multicast addresses belong to:

```
FF00::/8
```

Multicast delivers traffic to a group of interested receivers.

Examples include:

- All-nodes multicast.
- All-routers multicast.
- Solicited-node multicast.

IPv6 uses multicast extensively for local network operations.

## **13.8 Anycast**

An anycast address is assigned to multiple interfaces.

Routing delivers packets to one of the associated interfaces according to routing selection.

Anycast is useful for:

- Distributed DNS infrastructure.
- Content delivery.
- Resilient service deployment.
- Geographically distributed services.

## **13.9 No broadcast in IPv6**

IPv6 does not use broadcast addresses.

Instead, it uses multicast for functions that would otherwise require broadcast behavior.

# **14. IPv6 Header Architecture**

The IPv6 base header has a fixed size of 40 bytes.

Its fields are:

| Field               | Size     |
| ------------------- | -------- |
| Version             | 4 bits   |
| Traffic Class       | 8 bits   |
| Flow Label          | 20 bits  |
| Payload Length      | 16 bits  |
| Next Header         | 8 bits   |
| Hop Limit           | 8 bits   |
| Source Address      | 128 bits |
| Destination Address | 128 bits |

Conceptually:

```
+----------------------------------+
| Version | Traffic Class | Flow   |
|          |               | Label  |
+----------------------------------+
| Payload Length                   |
+----------------------------------+
| Next Header                      |
+----------------------------------+
| Hop Limit                        |
+----------------------------------+
| Source IPv6 Address              |
| 128 bits                         |
+----------------------------------+
| Destination IPv6 Address         |
| 128 bits                         |
+----------------------------------+
| Payload / Extension Headers      |
+----------------------------------+
```

## **14.1 Version**

Identifies the IP version.

For IPv6:

```
Version = 6
```

## **14.2 Traffic Class**

Used for traffic classification and differentiated service handling.

It supports mechanisms such as differentiated services.

## **14.3 Flow Label**

Provides a mechanism to identify packets belonging to a particular flow.

It may be useful for specialized forwarding and traffic handling.

## **14.4 Payload Length**

Specifies the length of the IPv6 payload following the base header.

The base header itself is not included in this field.

Jumbograms use an extension-header mechanism for payloads larger than the normal 16-bit payload-length field can represent.

## **14.5 Next Header**

Identifies the next header following the IPv6 base header.

It may identify:

- TCP.
- UDP.
- ICMPv6.
- An IPv6 extension header.

## **14.6 Hop Limit**

The Hop Limit is decremented by routers.

When it reaches zero, the packet is discarded and an ICMPv6 error may be generated.

This prevents packets from circulating indefinitely.

# **15. IPv6 Extension Headers**

IPv6 uses extension headers to support additional functionality without placing every optional field in the base header.

Common extension headers include:

| Extension header               | Purpose                                    |
| ------------------------------ | ------------------------------------------ |
| Hop-by-Hop Options             | Options examined by nodes along the path   |
| Routing                        | Routing-related information                |
| Fragment                       | Source-generated fragmentation information |
| Destination Options            | Options processed by the destination       |
| Authentication Header          | IPsec authentication and integrity         |
| Encapsulating Security Payload | IPsec confidentiality and related security |

Not every extension header is used in every packet.

The extension-header chain is linked using Next Header fields.

```
IPv6 Base Header
       |
       v
Hop-by-Hop Options
       |
       v
Destination Options
       |
       v
TCP Header
       |
       v
Application Data
```

The order and processing of extension headers follow IPv6 specifications.

# **16. IPv6 Address Configuration**

IPv6 supports multiple configuration methods.

## **16.1 Static configuration**

An administrator manually assigns:

- IPv6 address.
- Prefix length.
- Default route.
- DNS configuration.

Static configuration is useful for infrastructure and controlled environments.

## **16.2 SLAAC**

Stateless Address Autoconfiguration allows an IPv6 host to configure addresses using router advertisements and local address-generation procedures.

It is specified in RFC 4862.

A simplified process:

```
Host                              Router
  |                                  |
  | -------- Router Solicitation --->|
  |                                  |
  |<------- Router Advertisement ----|
  |                                  |
  |      Prefix Information          |
  |                                  |
  |      Generate IPv6 Address       |
  |                                  |
  |      Duplicate Address Check     |
  |                                  |
  |      Address Configured          |
```

A host may use a received prefix to construct an IPv6 address.

## **16.3 DHCPv6**

DHCPv6 provides IPv6 configuration services.

It can allocate addresses and provide additional network configuration.

Depending on the network design, DHCPv6 may be used alongside SLAAC or as part of a managed address configuration approach.

## **16.4 Router Advertisement flags**

IPv6 Router Advertisements contain flags that help hosts determine how to configure themselves.

Two important flags are:

- M flag: Indicates managed address configuration availability through DHCPv6.
- O flag: Indicates other configuration information is available through DHCPv6.

The precise configuration behavior depends on the host implementation and network policy.

## **16.5 Privacy addresses**

IPv6 hosts may generate temporary or privacy-oriented addresses to reduce long-term correlation of device activity.

This is particularly relevant when considering address tracking and endpoint privacy.

# **17. IPv4 and IPv6 Coexistence**

IPv4 and IPv6 are not directly interchangeable protocols.

A network may need to support both during migration.

Three common approaches are:

1. Dual stack.
2. Tunneling.
3. Translation.

## **17.1 Dual stack**

A dual-stack host or network supports both IPv4 and IPv6.

```
+-------------------------+
| Application             |
+-------------------------+
| IPv4 Stack | IPv6 Stack |
+------------+------------+
| Network Interface       |
+-------------------------+
```

Advantages:

- Native communication with both protocol families.
- Flexible migration.
- Broad interoperability.

Disadvantages:

- More complex administration.
- Two addressing and routing systems.
- Expanded monitoring and security requirements.

## **17.2 Tunneling**

Tunneling encapsulates one network protocol inside another.

Example: IPv6 over an IPv4 network.

```
Original IPv6 Packet
        |
        v
+------------------------+
| Outer IPv4 Header      |
+------------------------+
| Inner IPv6 Packet      |
+------------------------+
        |
        v
IPv4 Network
```

The tunnel endpoints encapsulate and decapsulate traffic.

Tunneling is useful where the underlying infrastructure does not natively support the required protocol.

## **17.3 Translation**

Translation mechanisms allow communication between IPv4-only and IPv6-only systems.

Examples include:

- NAT64.
- DNS64.
- SIIT.

NAT64 can translate traffic between IPv6 and IPv4 environments.

DNS64 can synthesize IPv6 DNS responses for IPv4-only destinations when appropriate.

Translation introduces operational considerations around application compatibility, address visibility, logging, and troubleshooting.

# **18. Network Address Translation**

Network Address Translation (NAT) modifies IP addressing information as packets pass through a network device.

It is widely used in IPv4 networks.

## **18.1 Basic NAT**

Suppose an internal device uses:

```
192.168.10.10
```

Its public-facing router has:

```
198.51.100.10
```

The router can translate the internal source address to a public address when sending traffic outward.

```
Private Network                  Public Network
192.168.10.10
      |
      v
+----------------+
| NAT Router     |
|                |
| Private:       |
| 192.168.10.1   |
| Public:        |
| 198.51.100.10  |
+----------------+
      |
      v
  Internet
```

## **18.2 Port Address Translation**

Port Address Translation (PAT), often called NAT overload, allows multiple internal hosts to share one public IPv4 address using transport-layer port information.

Example:

| Internal endpoint     | Public translation    |
| --------------------- | --------------------- |
| `192.168.10.10:50000` | `198.51.100.10:40001` |
| `192.168.10.11:50000` | `198.51.100.10:40002` |
| `192.168.10.12:50000` | `198.51.100.10:40003` |

The NAT device maintains translation state.

## **18.3 NAT is not a firewall**

NAT and firewalling are different functions.

NAT modifies addresses or ports.

A firewall enforces traffic policy.

Many commercial routers implement both, but they should be understood separately.

## **18.4 Carrier-Grade NAT**

Carrier-Grade NAT allows service providers to share public IPv4 addresses among many subscribers.

The shared address space:

```
100.64.0.0/10
```

is reserved for this purpose.

CGNAT can affect:

- Inbound connectivity.
- Port forwarding.
- Peer-to-peer applications.
- Logging and attribution.
- Troubleshooting.
- Some VPN and real-time applications.

# **19. IP Address Management (IPAM)**

IP Address Management is the discipline of planning, allocating, documenting, monitoring, and governing IP address space.

A well-managed enterprise network should not rely on informal spreadsheets as its only source of truth.

## **19.1 IPAM responsibilities**

- Address-space planning.
- Subnet allocation.
- DHCP scope management.
- DNS integration.
- Address reservations.
- Duplicate-address detection.
- Allocation history.
- Ownership tracking.
- Network documentation.
- IPv4 and IPv6 coexistence.

## **19.2 Example enterprise address plan**

| VLAN | Department  | IPv4 subnet     | Gateway      |
| ---- | ----------- | --------------- | ------------ |
| 10   | Finance     | `10.10.10.0/24` | `10.10.10.1` |
| 20   | Development | `10.10.20.0/24` | `10.10.20.1` |
| 30   | POS         | `10.10.30.0/24` | `10.10.30.1` |
| 40   | Servers     | `10.10.40.0/24` | `10.10.40.1` |
| 50   | Guest       | `10.10.50.0/24` | `10.10.50.1` |
| 99   | Management  | `10.10.99.0/24` | `10.10.99.1` |

The corresponding IPv6 plan might use a documentation-style example prefix in a lab, but real deployments should use an appropriately assigned prefix.

## **19.3 Address allocation principles**

A robust addressing plan should:

1. Use hierarchical allocation.
2. Avoid overlapping networks.
3. Reserve space for infrastructure.
4. Separate environments where necessary.
5. Account for future growth.
6. Maintain accurate DNS records.
7. Document gateways and routing boundaries.
8. Establish ownership for each subnet.
9. Monitor utilization.
10. Apply consistent naming conventions.

## **19.4 Hierarchical addressing**

A large enterprise might receive an address allocation and divide it by location.

```
Enterprise Address Space
          |
          +-------------------+
          |                   |
          v                   v
       Kathmandu           Pokhara
          |                   |
      +---+---+           +---+---+
      |       |           |       |
      v       v           v       v
   Office   Data       Office   Data
            Center              Center
```

This can support route summarization and simplify network administration.

# **20. Subnetting with Python**

Subnet calculations should be understood mathematically and automated carefully in production.

Python provides the `ipaddress` module.

## **20.1 Inspect an IPv4 network**

```
import ipaddressnetwork = ipaddress.ip_network(    "192.168.50.64/27")print("Network:", network.network_address)print("Broadcast:", network.broadcast_address)print("Netmask:", network.netmask)print("Prefix:", network.prefixlen)print("Total addresses:", network.num_addresses)print("Usable hosts:", len(list(network.hosts())))
```

Expected conceptual output:

```
Network: 192.168.50.64
Broadcast: 192.168.50.95
Netmask: 255.255.255.224
Prefix: 27
Total addresses: 32
Usable hosts: 30
```

Python's `hosts()` method follows its address-family conventions. For example, it treats `/31` and `/32` specially.

## **20.2 Divide a network into subnets**

```
import ipaddressparent = ipaddress.ip_network(    "192.168.10.0/24")for subnet in parent.subnets(new_prefix=26):    print(subnet)
```

Output:

```
192.168.10.0/26
192.168.10.64/26
192.168.10.128/26
192.168.10.192/26
```

## **20.3 Check whether a host belongs to a network**

```
import ipaddresshost = ipaddress.ip_address("192.168.10.25")network = ipaddress.ip_network(    "192.168.10.0/24")print(host in network)
```

## **20.4 IPv6 network inspection**

```
import ipaddressnetwork = ipaddress.ip_network(    "2001:db8:100::/64")print("Network:", network.network_address)print("Prefix:", network.prefixlen)print("Total addresses:", network.num_addresses)
```

The `ipaddress` module is useful for building IPAM utilities, configuration validators, infrastructure automation, and network inventory tools.

# **21. Linux IP Address Configuration**

Linux provides the `ip` command through the iproute2 package.

## **21.1 Inspect IPv4 addresses**

```
ip -4 addr show
```

## **21.2 Inspect IPv6 addresses**

```
ip -6 addr show
```

## **21.3 Inspect routing tables**

```
ip route show
```

```
ip -6 route show
```

## **21.4 Add an IPv4 address**

```
sudo ip addr add 192.168.10.25/24 dev eth0
```

## **21.5 Remove an IPv4 address**

```
sudo ip addr del 192.168.10.25/24 dev eth0
```

## **21.6 Add a default route**

```
sudo ip route add default via 192.168.10.1
```

## **21.7 Add an IPv6 address**

```
sudo ip -6 addr add 2001:db8:100::10/64 dev eth0
```

## **21.8 Inspect routing decisions**

```
ip route get 203.0.113.20
```

This is particularly useful because it shows how the Linux kernel intends to route traffic to a destination.

The commands above generally change runtime configuration. Persistent configuration is usually managed through NetworkManager, systemd-networkd, Netplan, or distribution-specific networking tools.

# **22. Subnetting Laboratory**

The following problems should be solved manually before checking the results using Python.

## **Exercise 1 — Basic subnet calculation**

Given:

```
192.168.1.100/24
```

Determine:

1. Subnet mask.
2. Network address.
3. Broadcast address.
4. First usable host.
5. Last usable host.
6. Number of conventional usable hosts.

## **Exercise 2 — Small subnet**

Given:

```
10.10.20.77/27
```

Determine all the same values.

## **Exercise 3 — Larger subnet**

Given:

```
172.16.10.130/25
```

Determine:

- Network address.
- Broadcast address.
- Host range.
- Address capacity.

## **Exercise 4 — Divide a network**

Divide:

```
192.168.100.0/24
```

Into eight equal subnets.

Determine:

- New prefix.
- New subnet mask.
- Total addresses per subnet.
- Conventional usable hosts.
- All eight network addresses.

## **Exercise 5 — VLSM planning**

Allocate:

```
10.20.0.0/22
```

For these requirements:

| Department     | Hosts required |
| -------------- | -------------- |
| Office         | 180            |
| Development    | 90             |
| POS            | 45             |
| Management     | 20             |
| Point-to-point | 2              |

Create a non-overlapping allocation.

## **Exercise 6 — IPv6 compression**

Compress:

```
2001:0DB8:0000:0000:0000:0000:0000:0042
```

Then expand:

```
2001:db8::42
```

## **Exercise 7 — Routing decision**

Given:

```
Host IP: 192.168.20.10/24
Gateway: 192.168.20.1
```

Determine whether the following destinations are local or remote:

```
192.168.20.99
192.168.21.10
10.0.0.10
192.168.20.1
```

Explain when ARP is required.

# **23. Advanced IP Addressing and Network Engineering Considerations**

## **23.1 Longest Prefix Match**

Routers may have multiple routing-table entries matching a destination IP address.

The router selects the most specific matching prefix, known as the **Longest Prefix Match (LPM)**.

Example routing table:

| Destination prefix | Next hop        |
| ------------------ | --------------- |
| `10.0.0.0/8`       | Router A        |
| `10.10.0.0/16`     | Router B        |
| `10.10.20.0/24`    | Router C        |
| `0.0.0.0/0`        | Default gateway |

For destination:

```
10.10.20.50
```

All four prefixes match, but `/24` is the longest prefix.

Therefore, Router C is selected.

This is fundamental to IP routing and route aggregation.

## **23.2 IPv4 Address Exhaustion**

IPv4 exhaustion resulted from the limited size of its 32-bit address space and the growth of Internet-connected devices.

Several mechanisms helped extend IPv4 usability:

- CIDR.
- Private addressing.
- NAT.
- Carrier-Grade NAT.
- Address reclamation and allocation policies.

These mechanisms extend IPv4 deployment but do not eliminate its fundamental address-space limitation.

## **23.3 IPv6 Security Considerations**

IPv6 introduces different operational requirements.

Engineers must account for:

- Router Advertisement security.
- Rogue DHCPv6 servers.
- Neighbor Discovery attacks.
- Extension-header filtering.
- IPv6 firewall policies.
- Address privacy.
- Dual-stack attack surfaces.
- ICMPv6 dependencies.

A common mistake is securing IPv4 while leaving IPv6 traffic unrestricted.

IPv6 must be included in network monitoring, access control, incident response, and vulnerability assessment.

## **23.4 IPv6 Transition Planning**

A practical migration should include:

1. Inventory existing IPv4 infrastructure.
2. Obtain an appropriate IPv6 allocation.
3. Design IPv6 subnet hierarchy.
4. Update routing infrastructure.
5. Configure DNS records.
6. Update firewall policies.
7. Validate endpoint compatibility.
8. Test monitoring and logging.
9. Deploy dual stack where appropriate.
10. Gradually reduce unnecessary IPv4 dependencies.

IPv6 migration is an infrastructure engineering project, not simply an address-format change.

# **24. Chapter Knowledge Assessment**

1. What is the fundamental difference between MAC addressing and IP addressing?
2. Why does IPv4 use 32-bit addresses?
3. How many possible IPv4 bit patterns exist?
4. What is an IPv4 octet?
5. Explain binary-to-decimal conversion.
6. What is a subnet mask?
7. What does `/24` represent?
8. What is the difference between network and host portions?
9. Why was classful addressing replaced?
10. What is CIDR?
11. How do you calculate the number of addresses in a subnet?
12. What are the special considerations for `/31` and `/32`?
13. What is route aggregation?
14. What is VLSM?
15. Why should the largest subnet generally be allocated first in manual VLSM planning?
16. What is the difference between private and public IPv4 addresses?
17. What is the purpose of `127.0.0.1`?
18. What is IPv4 link-local addressing?
19. How does a host determine whether a destination is local?
20. What is the role of the default gateway?
21. Explain the DHCP DORA process.
22. What is a DHCP reservation?
23. How does DHCP snooping help protect a network?
24. Why does IPv6 use 128-bit addresses?
25. How is an IPv6 address compressed?
26. What is the difference between global unicast, link-local, and unique local addresses?
27. Why does IPv6 not use broadcast?
28. What is the purpose of the IPv6 Flow Label?
29. What is the role of IPv6 extension headers?
30. Explain SLAAC and DHCPv6.
31. What is dual-stack networking?
32. What is NAT64?
33. How does PAT differ from basic NAT?
34. What is Carrier-Grade NAT?
35. What is IPAM?
36. Explain Longest Prefix Match.
37. Why must IPv6 be included in enterprise security policies?
38. How would you design an IPv4 and IPv6 addressing plan for a multi-site organization?

# **25. Chapter Competency Checklist**

## **IPv4 foundations**

- Understand binary and hexadecimal number systems.
- Convert IPv4 addresses between decimal and binary.
- Explain network and host portions.
- Understand subnet masks and prefix notation.
- Identify private, public, and special-purpose ranges.
- Understand IPv4 packet addressing.

## **Subnetting and CIDR**

- Calculate network and broadcast addresses.
- Calculate host capacity.
- Perform `/24` through `/30` subnet calculations.
- Understand `/31` and `/32` behavior.
- Divide networks into equal-sized subnets.
- Design VLSM allocations.
- Understand CIDR route aggregation.
- Explain Longest Prefix Match.

## **DHCP and NAT**

- Explain DHCP DORA.
- Configure and inspect DHCP parameters.
- Understand reservations and leases.
- Explain NAT and PAT.
- Understand CGNAT.
- Distinguish NAT from firewalling.

## **IPv6**

- Understand 128-bit address architecture.
- Convert and compress IPv6 notation.
- Identify IPv6 address categories.
- Explain IPv6 headers and extension headers.
- Understand SLAAC and DHCPv6.
- Explain Neighbor Discovery.
- Understand IPv4/IPv6 coexistence.
- Identify IPv6 security requirements.

## **Operational engineering**

- Inspect addresses using Linux.
- Inspect routing tables.
- Calculate routes and subnet allocations using Python.
- Design an enterprise IP addressing plan.
- Document IPAM allocations.
- Troubleshoot addressing and routing problems.

# **26. Chapter Summary**

IP addressing provides the logical foundation for communication across interconnected networks.

The most important engineering concepts are:

1. IPv4 uses 32-bit addresses; IPv6 uses 128-bit addresses.
2. Subnet masks and prefixes separate network and host portions.
3. CIDR enables flexible network allocation and route aggregation.
4. Subnetting divides address space into smaller logical networks.
5. VLSM allows subnet sizes to match actual requirements.
6. Private IPv4 addressing and NAT help conserve public IPv4 space.
7. DHCP automates network configuration.
8. IPv6 introduces a substantially larger address space and a different addressing architecture.
9. SLAAC and DHCPv6 support IPv6 configuration.
10. Dual stack, tunneling, and translation enable IPv4/IPv6 coexistence.
11. IPAM provides the organizational discipline necessary for reliable address management.
12. Longest Prefix Match determines the most specific applicable routing-table entry.

A network engineer should be able to calculate subnets manually, validate calculations programmatically, and design addressing plans that remain manageable as infrastructure grows.

# **Volume IV — Networking Engineering Progress**

**Chapter 06 — Completed**

25% complete

# **6 / 24**

**Completed chapters**

1. Foundations and Intellectual Principles of Networking Engineering
2. Mathematical and Physical Foundations of Communication
3. Signals, Encoding, Bandwidth, and Transmission Media
4. OSI and TCP/IP Reference Models and Protocol Architecture
5. Ethernet, MAC, ARP, VLANs, Switching, and Bridging
6. IPv4, IPv6, Subnetting, CIDR, and Address Management

**Next — Chapter 07: Routing, Forwarding, and Network Layer Engineering**

Upcoming focus:

1. Foundations of routing and packet forwarding.
2. Routing tables and forwarding information bases.
3. Static routing and default routes.
4. Dynamic routing fundamentals.
5. Routing metrics and administrative distance.
6. Longest Prefix Match in forwarding decisions.
7. Next-hop selection and recursive routing.
8. Routing loops and convergence.
9. ICMP, TTL, and traceroute.
10. Policy-based routing.
11. ECMP and multipath forwarding.
12. NAT interactions with routing.
13. Linux routing and forwarding configuration.
14. Network-layer troubleshooting and performance engineering.