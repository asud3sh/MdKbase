# **Volume IV — Networking Engineering**

# **Chapter 09 — DNS, DHCP, ICMP, HTTP, TLS, and Application Protocols**



Chapter 09 of 24

Application and Network Services

Protocol Engineering



## **1. Introduction to Application Protocol Engineering**

Application protocols define how software systems communicate, exchange information, coordinate operations, and interpret messages across networks.

The lower networking layers provide packet delivery and transport services. Application protocols define the meaning of the information being exchanged.

For example, when a payment terminal communicates with a payment gateway, several protocols may participate:

```
+---------------------------------------+
|          Payment Application         |
|                                       |
| Authorization Request                 |
| Transaction Response                  |
| Reconciliation                        |
+---------------------------------------+
|              HTTP                     |
+---------------------------------------+
|               TLS                     |
+---------------------------------------+
|               TCP                     |
+---------------------------------------+
|                IP                     |
+---------------------------------------+
|          Ethernet / Wi-Fi             |
+---------------------------------------+
```

Other application protocols provide supporting infrastructure:

- DNS resolves service names to network addresses.
- DHCP provides network configuration.
- ICMP communicates network-layer errors and diagnostic information.
- HTTP provides request-response communication.
- TLS protects application communication.
- SSH provides secure remote access.
- SMTP and IMAP support electronic mail.
- NTP provides time synchronization.
- SNMP supports network monitoring and management.
- MQTT and CoAP support IoT communication.

Understanding these protocols requires studying both their specifications and their operational behavior.

## **2. Application Layer Architecture**

### **2.1 Application layer responsibilities**

Application protocols commonly define:

1. Message formats.
2. Request and response structures.
3. Operation semantics.
4. Data serialization.
5. Authentication mechanisms.
6. Error handling.
7. Session management.
8. Capability negotiation.
9. Version compatibility.
10. Security requirements.

For example, HTTP defines methods such as GET and POST, status codes, headers, and message semantics.

It does not itself define how a bank should authorize a card transaction. That is application and domain-specific logic built on top of HTTP or another communication protocol.

### **2.2 Application protocols versus applications**

These concepts should not be confused.

| Concept              | Example         |
| -------------------- | --------------- |
| Application          | Web browser     |
| Application service  | Payment gateway |
| Application protocol | HTTP            |
| Security protocol    | TLS             |
| Transport protocol   | TCP             |
| Network protocol     | IPv4 or IPv6    |
| Link protocol        | Ethernet        |

An application may implement several protocols simultaneously.

### **2.3 Client-server communication**

The client-server model is a common application communication pattern.

```
+----------------+             +----------------+
|     Client     |             |     Server     |
|                |             |                |
| Request Logic  | ----------> | Request Handler|
|                |             |                |
| Response Logic| <---------- | Response Logic |
+----------------+             +----------------+
```

Examples include:

- Browser and web server.
- POS terminal and payment gateway.
- Mobile application and banking API.
- IoT device and telemetry service.
- Database client and database server.

### **2.4 Request-response and event-driven communication**

Not every application protocol uses a simple request-response model.

Common communication patterns include:

| Pattern           | Description                           | Example                           |
| ----------------- | ------------------------------------- | --------------------------------- |
| Request-response  | Client requests, server responds      | HTTP                              |
| Publish-subscribe | Publishers send events to subscribers | MQTT                              |
| Streaming         | Continuous data exchange              | WebSocket, gRPC streaming         |
| Command-response  | Command followed by result            | Device management                 |
| Event-driven      | Events trigger downstream processing  | Message brokers                   |
| Peer-to-peer      | Nodes communicate directly            | Specialized distributed protocols |

The appropriate model depends on latency, coupling, scalability, delivery semantics, and application requirements.

# **Part I — Domain Name System (DNS)**

## **3. DNS Fundamentals**

The Domain Name System translates human-readable domain names into information required by networked applications.

For example:

```
www.example.com
       |
       v
      DNS
       |
       v
203.0.113.20
```

Applications use names because they are easier to remember and manage than numeric IP addresses.

DNS is a distributed, hierarchical, database-like naming system.

Its responsibilities include:

- Name-to-address resolution.
- Reverse address lookup.
- Mail-server discovery.
- Service discovery.
- Name delegation.
- DNS-based policy information.
- Distributed caching.

DNS is defined across multiple RFCs, with core protocol specifications including RFC 1034 and RFC 1035.

## **4. DNS Namespace Hierarchy**

DNS uses a hierarchical namespace organized as a tree.

```
                         .
                      Root
                        |
          +-------------+-------------+
          |             |             |
         com            org           np
          |             |             |
       example        example        example
          |             |             |
         www           docs          banking
          |             |             |
       service         portal        api
```

The root is represented by a dot (`.`).

A fully qualified domain name (FQDN) identifies a complete name within the DNS namespace.

Example:

```
api.example.com.
```

Its hierarchy is:

1. Root: `.`
2. Top-level domain: `com`
3. Second-level domain: `example`
4. Host or service label: `api`

The trailing dot represents the root explicitly. Applications commonly omit it in ordinary user-facing domain names.

### **4.1 DNS labels**

A DNS name consists of labels separated by dots.

Each label is subject to DNS length restrictions.

A label can contain up to 63 octets, and the complete wire-format domain name has a maximum length of 255 octets, including label-length fields and the terminating root label.

Internationalized domain names use standardized encoding mechanisms such as IDNA to represent non-ASCII names in DNS-compatible form.

### **4.2 Zones and delegation**

A DNS zone is an administratively managed portion of the DNS namespace.

A domain can be delegated to separate authoritative name servers.

Example:

```
                 example.com
                      |
          +-----------+-----------+
          |                       |
       DNS Zone A              DNS Zone B
          |                       |
       example.com              api.example.com
```

This allows different organizations or teams to manage different portions of a namespace.

### **4.3 Recursive and authoritative DNS servers**

A recursive resolver performs the work required to obtain an answer for a client.

An authoritative DNS server provides authoritative information for the zones it serves.

These are different roles, although one implementation can perform multiple DNS functions.

## **5. DNS Resolution Process**

Consider a client requesting:

```
api.example.com
```

A simplified iterative resolution sequence is:

```
Client
  |
  | Query: api.example.com
  v
Recursive Resolver
  |
  | Query root
  v
Root DNS Server
  |
  | Referral to .com
  v
TLD DNS Server
  |
  | Referral to example.com
  v
Authoritative DNS Server
  |
  | A / AAAA answer
  v
Recursive Resolver
  |
  | Cached answer
  v
Client
```

### **5.1 Step-by-step resolution**

**Step 1 — Client checks local information**

The operating system or application may have a cached DNS answer.

If the answer is valid, no external DNS query is needed.

**Step 2 — Client contacts a recursive resolver**

The client sends a DNS query to a configured resolver.

The resolver may be operated by:

- An ISP.
- An enterprise.
- A public DNS provider.
- A local network gateway.
- An internal infrastructure team.

**Step 3 — Resolver checks its cache**

If a valid answer exists, the resolver returns it.

**Step 4 — Root server referral**

If necessary, the resolver queries a root server.

The root server provides information about the relevant top-level domain.

**Step 5 — TLD referral**

The resolver queries the relevant TLD server, such as a `.com` server.

**Step 6 — Authoritative response**

The authoritative server provides the requested DNS record or an appropriate negative response.

**Step 7 — Caching and response**

The resolver caches the answer according to its TTL and returns the result to the client.

### **5.2 Recursive versus iterative queries**

**Recursive query:** The client asks a resolver to obtain a final answer or an error.

**Iterative query:** The queried server provides the best information it has, which may be a referral to another server.

A typical client-to-resolver interaction uses recursion, while the resolver performs iterative queries through the DNS hierarchy.

## **6. DNS Message Architecture**

DNS uses a structured message format.

```
+---------------------------------------+
|               Header                  |
+---------------------------------------+
|               Question                |
+---------------------------------------+
|               Answer                  |
+---------------------------------------+
|              Authority                |
+---------------------------------------+
|              Additional               |
+---------------------------------------+
```

### **6.1 DNS header**

The header is 12 bytes and includes:

| Field          | Purpose                               |
| -------------- | ------------------------------------- |
| Transaction ID | Associates response with query        |
| Flags          | Query/response and control indicators |
| QDCOUNT        | Number of questions                   |
| ANCOUNT        | Number of answer records              |
| NSCOUNT        | Number of authority records           |
| ARCOUNT        | Number of additional records          |

### **6.2 DNS flags**

Important flags include:

- QR: Query or response.
- OPCODE: Operation type.
- AA: Authoritative Answer.
- TC: Truncated response.
- RD: Recursion Desired.
- RA: Recursion Available.
- AD: Authenticated Data indication.
- CD: Checking Disabled.

DNSSEC validation and the meaning of AD/CD require careful interpretation. An AD bit is meaningful only within a trusted resolver relationship.

### **6.3 DNS query types**

A query specifies the record type being requested.

Examples:

```
Query:
    Name: api.example.com
    Type: A
```

The resolver returns the corresponding record if available.

## **7. DNS Resource Records**

DNS records contain structured information about names.

| Record     | Purpose                          | Example                 |
| ---------- | -------------------------------- | ----------------------- |
| A          | IPv4 address                     | `192.0.2.10`            |
| AAAA       | IPv6 address                     | `2001:db8::10`          |
| CNAME      | Canonical name alias             | `www → web.example.com` |
| MX         | Mail exchanger                   | `mail.example.com`      |
| NS         | Authoritative name server        | `ns1.example.com`       |
| SOA        | Zone authority information       | Primary zone metadata   |
| PTR        | Reverse DNS mapping              | IP to name              |
| TXT        | Text information                 | Verification or policy  |
| SRV        | Service discovery                | Host and port           |
| CAA        | Certificate issuance policy      | Permitted CA            |
| DS         | DNSSEC delegation information    | Delegation signer       |
| DNSKEY     | DNSSEC public key                | Zone signing key        |
| RRSIG      | DNSSEC signature                 | Signed record set       |
| NSEC/NSEC3 | Authenticated denial information | Nonexistence proof      |

### **7.1 A and AAAA records**

A record:

```
api.example.com. IN A 192.0.2.10
```

AAAA record:

```
api.example.com. IN AAAA 2001:db8::10
```

A domain may have both IPv4 and IPv6 records.

### **7.2 CNAME**

A CNAME maps one DNS name to another canonical name.

Example:

```
www.example.com. CNAME web.example.com.
```

The target name must then be resolved to obtain its address.

A CNAME has restrictions, particularly at a zone apex where other mandatory DNS records are needed.

### **7.3 MX**

MX records identify mail exchangers for a domain.

Example:

```
example.com. MX 10 mail1.example.com.
example.com. MX 20 mail2.example.com.
```

The numerical values are preference values, with lower numbers preferred.

### **7.4 SRV**

SRV records support service discovery.

A record includes:

- Priority.
- Weight.
- Port.
- Target hostname.

Example:

```
_service._tcp.example.com
```

SRV records can help applications discover services without hardcoding every server endpoint.

### **7.5 SOA**

The Start of Authority record contains zone-level administrative information.

It includes fields such as:

- Primary name server.
- Responsible party mailbox representation.
- Serial number.
- Refresh interval.
- Retry interval.
- Expiration interval.
- Negative-cache TTL information.

## **8. DNS Transport: UDP and TCP**

DNS traditionally uses UDP port 53 for many queries.

TCP port 53 is also an essential part of DNS operation.

DNS over TCP is used for:

- Responses that require TCP.
- Zone transfers.
- Certain large responses.
- Cases where UDP communication is unsuitable.

DNS over UDP is not limited to a single universal small packet size. EDNS(0) allows negotiation of larger UDP message sizes.

However, oversized UDP DNS responses can encounter fragmentation and path-MTU problems.

### **8.1 EDNS(0)**

Extension Mechanisms for DNS, defined in RFC 6891, allow DNS implementations to extend the protocol without changing its basic header.

EDNS(0) supports:

- Larger advertised UDP payload sizes.
- Extended response codes.
- Additional protocol options.

### **8.2 DNS zone transfer**

Zone transfer synchronizes DNS zone data between authoritative servers.

Common mechanisms include:

- AXFR: Full zone transfer.
- IXFR: Incremental zone transfer.

Zone transfers normally use TCP.

They should be restricted to authorized secondary servers.

## **9. DNS Caching and TTL**

DNS caching reduces lookup latency and infrastructure load.

Each DNS record has a Time to Live (TTL).

Example:

```
api.example.com. 300 IN A 192.0.2.10
```

A TTL of 300 seconds allows a resolver to cache the record for up to five minutes, subject to DNS caching rules.

### **9.1 Positive caching**

A successful answer is cached.

### **9.2 Negative caching**

DNS can also cache certain negative responses.

For example:

- NXDOMAIN: Name does not exist.
- NODATA: Name exists but does not have the requested record type.

Negative caching helps reduce repeated queries for nonexistent names.

### **9.3 DNS caching layers**

```
+---------------------------+
| Browser DNS Cache         |
+---------------------------+
             |
+---------------------------+
| Operating System Cache    |
+---------------------------+
             |
+---------------------------+
| Local Network Resolver    |
+---------------------------+
             |
+---------------------------+
| Recursive DNS Resolver    |
+---------------------------+
             |
+---------------------------+
| Authoritative DNS         |
+---------------------------+
```

Not every operating system or application uses every caching layer.

### **9.4 DNS propagation misconception**

When DNS records change, users may continue seeing previous values because of caching.

There is no single global DNS propagation event.

Different resolvers can have different cached data, TTLs, refresh timing, and negative-cache state.

## **10. DNS Security and DNSSEC**

DNS was originally designed without strong cryptographic authentication of DNS responses.

This created opportunities for attacks such as:

- DNS spoofing.
- Cache poisoning.
- On-path manipulation.
- Unauthorized redirection.
- Domain hijacking through compromised registrar or DNS accounts.

### **10.1 DNSSEC**

DNS Security Extensions provide cryptographic authentication of DNS data.

DNSSEC does not encrypt DNS queries or hide the requested domain names.

Its purpose is to allow validating resolvers to verify the authenticity and integrity of DNS data.

### **10.2 DNSSEC chain of trust**

```
              Root Trust Anchor
                     |
                     v
                  Root DNSKEY
                     |
                     v
                  .com DS
                     |
                     v
               example.com DNSKEY
                     |
                     v
               Signed DNS Records
```

Important record types:

- DNSKEY: Public keys used in DNSSEC.
- DS: Delegation Signer.
- RRSIG: Digital signatures over record sets.
- NSEC/NSEC3: Authenticated denial of existence.

### **10.3 DNSSEC validation**

A validating resolver checks signatures and trust relationships.

A successful validation provides confidence that DNS data is authentic and has not been modified undetectably.

DNSSEC does not protect against every DNS-related threat.

For example, an attacker who legitimately controls a domain's authoritative DNS can still publish malicious but correctly signed records.

### **10.4 DNS over TLS (DoT)**

DNS over TLS encrypts DNS traffic between a client and a resolver.

It commonly uses TCP port 853.

### **10.5 DNS over HTTPS (DoH)**

DNS over HTTPS carries DNS messages over HTTPS.

It commonly uses TCP-based HTTP/2 or HTTP/3 over QUIC, depending on implementation.

### **10.6 Comparing DNS security mechanisms**

| Mechanism      | Primary purpose                        |
| -------------- | -------------------------------------- |
| DNSSEC         | Authenticate DNS data                  |
| DoT            | Encrypt DNS transport                  |
| DoH            | Encrypt DNS transport using HTTPS      |
| TSIG           | Authenticate certain DNS operations    |
| Access control | Restrict administrative DNS operations |

DNSSEC and encrypted DNS solve different problems and can be used together.

## **11. DNS Troubleshooting**

Useful Linux tools:

```
dig example.com
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
```

Query a specific resolver:

```
dig @1.1.1.1 example.com
```

Trace iterative resolution:

```
dig +trace example.com
```

Inspect reverse DNS:

```
dig -x 192.0.2.10
```

Use `nslookup`:

```
nslookup example.com
```

Use `host`:

```
host example.com
```

Inspect local resolver configuration:

```
cat /etc/resolv.conf
```

On systems using `systemd-resolved`:

```
resolvectl status
resolvectl query example.com
```

### **11.1 Common DNS failures**

| Symptom                   | Possible cause                               |
| ------------------------- | -------------------------------------------- |
| NXDOMAIN                  | Requested name does not exist                |
| SERVFAIL                  | Resolver or authoritative processing failure |
| REFUSED                   | Server refuses the query                     |
| Timeout                   | Network or server unavailability             |
| Stale IP                  | Cached record                                |
| Intermittent resolution   | Multiple servers or inconsistent data        |
| DNSSEC validation failure | Invalid or incomplete trust chain            |
| Works by IP but not name  | DNS configuration or resolution issue        |

### **11.2 DNS operational practices**

- Use redundant authoritative DNS servers.
- Protect registrar and DNS-provider accounts.
- Use MFA for administrative access.
- Monitor DNS record changes.
- Restrict zone transfers.
- Validate DNSSEC configuration where appropriate.
- Monitor resolver latency and failure rates.
- Avoid unnecessarily long TTLs during planned migrations.
- Avoid extremely short TTLs without a clear reason.
- Use internal DNS for private service discovery where appropriate.

# **Part II — Dynamic Host Configuration Protocol (DHCP)**

## **12. DHCP Fundamentals**

The Dynamic Host Configuration Protocol automatically provides IP configuration to network devices.

Without DHCP, an administrator or device owner would need to configure network parameters manually.

DHCP can provide:

- IPv4 address.
- Subnet mask.
- Default gateway.
- DNS server addresses.
- Domain search list.
- Lease duration.
- Other network configuration options.

DHCP for IPv4 is specified primarily in RFC 2131, with options defined in RFC 2132 and subsequent standards.

DHCP for IPv6 is specified in RFC 8415.

### **12.1 Why DHCP matters**

Consider an organization with:

- 500 employee computers.
- 100 POS terminals.
- 50 printers.
- 100 IoT devices.
- Multiple wireless networks.

Manually assigning and maintaining every address would create unnecessary operational complexity.

DHCP automates address allocation and configuration.

### **12.2 DHCP architecture**

```
+--------------------+
| DHCP Client        |
|                    |
| Laptop / POS / IoT |
+---------+----------+
          |
          | DHCP Request
          |
          v
+--------------------+
| DHCP Server        |
|                    |
| Address Pool       |
| Lease Database     |
| Configuration      |
+---------+----------+
          |
          | Network Configuration
          |
          v
+--------------------+
| DHCP Client        |
|                    |
| IP Address         |
| Subnet Mask        |
| Gateway            |
| DNS Servers        |
+--------------------+
```

A DHCP server maintains information about allocated addresses and leases.

A client obtains configuration for a limited or configured period rather than receiving an address that is necessarily permanent.

## **13. DHCP Address Allocation**

DHCP supports three broad address allocation approaches.

| Method               | Description                                             |
| -------------------- | ------------------------------------------------------- |
| Automatic allocation | Server assigns a persistent address from a pool         |
| Dynamic allocation   | Server leases an address for a defined period           |
| Manual allocation    | Administrator configures a reservation or fixed mapping |

In operational networks, DHCP reservations are frequently used for infrastructure devices that benefit from predictable addressing.

For example:

```
POS-001  -> 10.20.10.101
POS-002  -> 10.20.10.102
POS-003  -> 10.20.10.103
```

The server can associate a reservation with a client identifier or hardware address, depending on configuration.

A reservation does not automatically provide authentication. MAC addresses and client identifiers can be spoofed.

## **14. DHCP DORA Process**

The most recognizable DHCPv4 exchange is DORA:

1. Discover.
2. Offer.
3. Request.
4. Acknowledge.

```
DHCP Client                           DHCP Server
     |                                      |
     | -------- DHCPDISCOVER -------------> |
     |                                      |
     | <----------- DHCPOFFER ------------- |
     |                                      |
     | -------- DHCPREQUEST --------------> |
     |                                      |
     | <----------- DHCPACK --------------- |
     |                                      |
     |         Configuration Applied       |
```

### **14.1 DHCPDISCOVER**

A client without an IPv4 address broadcasts a DHCPDISCOVER message to locate DHCP servers.

### **14.2 DHCPOFFER**

A DHCP server responds with an offer containing proposed configuration.

The offer can include:

- Proposed address.
- Lease time.
- Subnet mask.
- Router option.
- DNS server information.

### **14.3 DHCPREQUEST**

The client selects an offer and requests the proposed address.

This message also helps DHCP servers determine which offer the client selected.

### **14.4 DHCPACK**

The server confirms the allocation.

The client can then configure its network interface.

The exact message sequence can differ during lease renewal, rebinding, and other DHCP states.

## **15. DHCP Message Format and Options**

DHCPv4 uses a BOOTP-compatible message structure.

Important fields include:

| Field   | Purpose                 |
| ------- | ----------------------- |
| op      | Message operation       |
| htype   | Hardware address type   |
| hlen    | Hardware address length |
| xid     | Transaction identifier  |
| secs    | Elapsed time            |
| flags   | Control flags           |
| ciaddr  | Client IP address       |
| yiaddr  | Your/client assigned IP |
| siaddr  | Next server address     |
| giaddr  | Relay agent address     |
| chaddr  | Client hardware address |
| options | DHCP options            |

### **15.1 Important DHCP options**

| Option | Purpose                |
| ------ | ---------------------- |
| 1      | Subnet mask            |
| 3      | Router/default gateway |
| 6      | DNS servers            |
| 12     | Host name              |
| 15     | Domain name            |
| 51     | Lease time             |
| 53     | DHCP message type      |
| 54     | DHCP server identifier |
| 55     | Parameter request list |
| 58     | Renewal time           |
| 59     | Rebinding time         |
| 61     | Client identifier      |

These options allow DHCP to provide much more than an IP address.

## **16. DHCP Lease Lifecycle**

DHCP addresses are generally allocated through leases.

A lease has a validity period.

A simplified lease lifecycle:

```
           BOUND
             |
             | Renewal time reached
             v
          RENEWING
             |
       +-----+------+
       |            |
    DHCPACK      No response
       |            |
       v            v
     BOUND       REBINDING
                    |
             +------+------+
             |             |
          DHCPACK       Expiry
             |             |
             v             v
           BOUND        INIT
```

### **16.1 T1 renewal**

The client normally attempts renewal with the original DHCP server at the T1 timer.

The conventional default is 50% of the lease duration.

### **16.2 T2 rebinding**

If renewal fails, the client eventually attempts to rebind with any available DHCP server.

The conventional default is 87.5% of the lease duration.

### **16.3 Lease expiry**

If the client cannot renew or rebind before lease expiration, it must stop using the leased address according to DHCP rules and obtain valid configuration again.

### **16.4 Example**

Suppose the lease duration is 8 hours.

| Event          | Approximate elapsed time |
| -------------- | ------------------------ |
| Lease obtained | 0 hours                  |
| T1 renewal     | 4 hours                  |
| T2 rebinding   | 7 hours                  |
| Expiration     | 8 hours                  |

These are conventional defaults; actual lease timers can be configured differently.

## **17. DHCP Relay Agents**

A DHCP server may be located on a different IP subnet from the client.

Because initial DHCPv4 discovery commonly uses broadcast traffic, routers normally do not forward such broadcasts by default.

A DHCP relay agent forwards DHCP messages between the client network and a remote DHCP server.

```
+-------------+       +------------------+
| DHCP Client | ----> | Relay Agent      |
| VLAN 10     |       | Router / L3 SW   |
+-------------+       +--------+---------+
                               |
                               |
                               v
                      +------------------+
                      | DHCP Server      |
                      | Central Network  |
                      +------------------+
```

The relay agent uses the gateway address field and may add relay information.

### **17.1 DHCP Option 82**

Relay Agent Information Option, commonly called Option 82, can provide information about the client attachment point.

It may contain:

- Circuit ID.
- Remote ID.
- Other relay-specific identification.

This can support centralized address-allocation policy and network access management.

### **17.2 Enterprise use**

An enterprise can operate one centralized DHCP service for many VLANs and branch networks.

This reduces configuration duplication and simplifies address management.

## **18. DHCP Security**

DHCP itself does not provide strong cryptographic authentication of ordinary client-server exchanges.

Threats include:

- Rogue DHCP servers.
- DHCP starvation.
- Malicious gateway assignment.
- Malicious DNS assignment.
- Address conflicts.
- Client identity spoofing.

### **18.1 Rogue DHCP server**

An unauthorized DHCP server can distribute incorrect configuration.

For example, it could advertise a malicious default gateway or DNS resolver.

### **18.2 DHCP starvation**

An attacker can attempt to consume available DHCP addresses by generating many apparent client identities.

This can prevent legitimate devices from obtaining addresses.

### **18.3 DHCP snooping**

Managed switches can implement DHCP snooping.

This feature distinguishes trusted and untrusted switch ports and filters certain DHCP messages.

Typical policy:

```
Trusted Port:
    Uplink to authorized DHCP server

Untrusted Port:
    Ordinary endpoint connection
```

### **18.4 Defensive controls**

- Enable DHCP snooping where supported.
- Restrict trusted DHCP-server ports.
- Monitor DHCP allocation patterns.
- Use network access control.
- Segment infrastructure and user networks.
- Monitor duplicate addresses.
- Protect DHCP administration.
- Use appropriate IP source validation controls.

# **Part III — Internet Control Message Protocol (ICMP)**

## **19. ICMP Fundamentals**

The Internet Control Message Protocol provides error reporting and diagnostic functions for IP networks.

ICMP is not a replacement for TCP or UDP.

It operates alongside IP and communicates information about network-layer delivery and conditions.

IPv4 ICMP is specified in RFC 792.

ICMPv6 is specified in RFC 4443 and plays an especially important role in IPv6 operation.

### **19.1 Why ICMP exists**

IP provides best-effort packet delivery.

When a packet cannot be delivered, the network may need a way to communicate the problem to the source.

Examples:

- Destination unreachable.
- Time exceeded.
- Fragmentation required.
- Parameter problem.

ICMP supports these functions.

### **19.2 ICMP architecture**

```
+--------------------------+
|     TCP / UDP / Apps     |
+--------------------------+
|           IP             |
|                          |
|    +----------------+    |
|    |     ICMP       |    |
|    +----------------+    |
+--------------------------+
|     Link Layer           |
+--------------------------+
```

ICMP messages are carried inside IP packets.

They are not TCP segments or UDP datagrams.

## **20. ICMP Message Structure**

A common ICMPv4 message structure begins with:

```
+---------------------------+
| Type                      |
+---------------------------+
| Code                      |
+---------------------------+
| Checksum                  |
+---------------------------+
| Message-specific data     |
+---------------------------+
```

The meaning of the remaining fields depends on the ICMP message type.

### **20.1 Important ICMPv4 message types**

| Type | Message                          |
| ---- | -------------------------------- |
| 0    | Echo Reply                       |
| 3    | Destination Unreachable          |
| 4    | Source Quench, obsolete          |
| 5    | Redirect                         |
| 8    | Echo Request                     |
| 9    | Router Advertisement, historical |
| 10   | Router Solicitation, historical  |
| 11   | Time Exceeded                    |
| 12   | Parameter Problem                |

Some historical messages are obsolete or discouraged.

### **20.2 Echo Request and Echo Reply**

The `ping` utility commonly uses ICMP Echo Request and Echo Reply.

```
Client                         Server
  |                               |
  | ------ Echo Request --------> |
  |                               |
  | <------ Echo Reply ---------- |
  |                               |
```

The tool measures round-trip time between the endpoints.

It does not directly measure application response time.

A server may respond to ICMP while its HTTP application is unavailable.

Likewise, a server may block ICMP while continuing to serve applications normally.

## **21. ICMP Destination Unreachable**

A router or host may generate an ICMP Destination Unreachable message when it cannot deliver a packet.

Examples include:

- Network unreachable.
- Host unreachable.
- Protocol unreachable.
- Port unreachable.
- Administratively prohibited.
- Fragmentation required in relevant IPv4 contexts.

A UDP application sending to a closed port may receive an ICMP Port Unreachable response.

This is one reason UDP troubleshooting sometimes reveals network errors even though UDP itself has no connection handshake.

## **22. ICMP Time Exceeded and Traceroute**

IP packets contain a TTL field in IPv4 and a Hop Limit field in IPv6.

Every router that forwards the packet decrements this value.

When it reaches zero, the router discards the packet and may return an ICMP Time Exceeded message.

Traceroute exploits this behavior.

### **22.1 Traceroute process**

```
Source
  |
  | Probe: TTL = 1
  v
Router 1
  |
  X TTL expires
  |
  | ICMP Time Exceeded
  v
Source
  |
  | Probe: TTL = 2
  v
Router 1
  |
  v
Router 2
  |
  X TTL expires
  |
  | ICMP Time Exceeded
  v
Source
```

The process continues with increasing TTL values until the destination is reached or the maximum probe limit is reached.

### **22.2 Traceroute probe types**

Implementations may use:

- UDP probes.
- ICMP Echo probes.
- TCP SYN probes.

Different implementations and modes can produce different results because networks filter different types of traffic.

### **22.3 Interpreting traceroute**

A router that does not respond to probes may still forward normal traffic.

Therefore:

- An asterisk does not necessarily indicate packet loss.
- A hop with high response time may rate-limit diagnostic traffic.
- Asymmetric routing can affect observed paths.
- ECMP can cause different probes to follow different routes.

Traceroute is a diagnostic approximation of network path behavior, not a complete view of every packet's journey.

## **23. Path MTU Discovery**

Path MTU Discovery determines the largest packet size that can traverse a network path without fragmentation or unacceptable loss.

### **23.1 IPv4 behavior**

IPv4 Path MTU Discovery traditionally uses the Don't Fragment (DF) bit.

If a router cannot forward a packet because it exceeds the outgoing interface MTU and fragmentation is prohibited, it may return an ICMP Destination Unreachable message indicating fragmentation is needed.

The sender can then reduce packet size.

### **23.2 IPv6 behavior**

IPv6 routers do not fragment packets in transit.

If a packet is too large for the next link, the router returns an ICMPv6 Packet Too Big message.

The source adjusts packet size or performs source fragmentation where appropriate.

### **23.3 PMTU black holes**

A PMTU black hole can occur when required ICMP messages are blocked or lost.

The sender may continue transmitting packets that cannot traverse the path.

Symptoms can include:

- Small requests succeed.
- Large responses stall.
- TLS handshakes intermittently fail.
- VPN connections behave unpredictably.
- Connections appear established but application data stops progressing.

A firewall policy that blocks all ICMP indiscriminately can create serious connectivity problems.

## **24. ICMPv6 and IPv6 Neighbor Discovery**

ICMPv6 provides essential IPv6 network functions.

Neighbor Discovery uses ICMPv6 messages for tasks such as:

- Router discovery.
- Neighbor discovery.
- Address resolution.
- Duplicate Address Detection.
- Neighbor reachability detection.
- Prefix discovery.

Important ICMPv6 message types include:

| Type | Message                 |
| ---- | ----------------------- |
| 1    | Destination Unreachable |
| 2    | Packet Too Big          |
| 3    | Time Exceeded           |
| 4    | Parameter Problem       |
| 128  | Echo Request            |
| 129  | Echo Reply              |
| 133  | Router Solicitation     |
| 134  | Router Advertisement    |
| 135  | Neighbor Solicitation   |
| 136  | Neighbor Advertisement  |
| 137  | Redirect                |

### **24.1 Router Solicitation and Advertisement**

An IPv6 host can send a Router Solicitation to request router information.

A router can respond with a Router Advertisement.

The advertisement may contain:

- Network prefixes.
- Default router information.
- Address-configuration flags.
- MTU information.
- Other configuration parameters.

### **24.2 Neighbor Solicitation and Advertisement**

Neighbor Discovery performs functions that overlap with some ARP responsibilities in IPv4.

It discovers link-layer addresses associated with IPv6 neighbors.

It also supports Duplicate Address Detection.

### **24.3 Important security principle**

ICMPv6 must not be treated as optional diagnostic traffic in the same way some administrators mistakenly treat all ICMPv4 traffic.

Blocking essential ICMPv6 messages can break IPv6 connectivity and network configuration.

Firewall policies should follow the required IPv6 behavior and standards.

## **25. ICMP Troubleshooting**

Useful commands:

```
ping 8.8.8.8
ping -c 5 example.com
```

Traceroute:

```
traceroute example.com
```

TCP-oriented traceroute:

```
traceroute -T -p 443 example.com
```

Path MTU testing on Linux:

```
tracepath example.com
```

Capture ICMP:

```
sudo tcpdump -ni eth0 icmp
```

Capture ICMPv6:

```
sudo tcpdump -ni eth0 icmp6
```

Common diagnostic distinctions:

| Test                       | What it establishes                           |
| -------------------------- | --------------------------------------------- |
| Ping IP address            | Some IP-level reachability                    |
| Ping domain name           | Name resolution plus ICMP reachability        |
| TCP connect to port        | TCP endpoint reachability                     |
| TLS handshake              | Secure transport negotiation                  |
| HTTP request               | Application-level response                    |
| Payment authorization test | Application and transaction workflow behavior |

A successful ping is not proof that a service is healthy. A failed ping is not proof that a service is unavailable.

# **Part IV — Hypertext Transfer Protocol (HTTP)**

## **26. HTTP Fundamentals**

HTTP is an application-layer protocol for transferring representations of resources between clients and servers.

It is widely used for:

- Websites.
- REST APIs.
- Banking applications.
- Payment gateways.
- Microservices.
- Cloud services.
- Device-management APIs.
- Software update services.

HTTP is a stateless application protocol: each request can be understood independently at the protocol level, although applications can maintain sessions and other state.

HTTP's core semantics are specified in RFC 9110, while HTTP/1.1, HTTP/2, and HTTP/3 have their own protocol specifications.

### **26.1 HTTP communication model**

```
+----------------------+          +----------------------+
| HTTP Client          |          | HTTP Server          |
|                      |          |                      |
| Browser / POS / API  |          | Web / Payment API    |
+----------+-----------+          +-----------+----------+
           |                                  |
           | -------- HTTP Request -------->  |
           |                                  |
           | <------- HTTP Response --------  |
           |                                  |
```

A client requests a resource or operation, and the server returns a response.

### **26.2 HTTP resource identification**

A resource is commonly identified by a URI.

Example:

```
https://api.example.com/v1/payments/123
```

Its components are:

| Component      | Value              |
| -------------- | ------------------ |
| Scheme         | `https`            |
| Authority/host | `api.example.com`  |
| Path           | `/v1/payments/123` |
| Query          | None               |
| Fragment       | None               |

A URI identifies a resource. A URL is a URI that provides a means of locating it.

### **26.3 HTTP request structure**

A traditional HTTP/1.1 request contains:

```
POST /api/v1/payments HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer <token>
Content-Length: 72

{
  "transactionId": "TXN-1001",
  "amount": 1250,
  "currency": "NPR"
}
```

The major components are:

1. Request method.
2. Request target.
3. HTTP version.
4. Headers.
5. Optional message body.

The exact wire representation differs in HTTP/2 and HTTP/3.

### **26.4 HTTP response structure**

```
HTTP/1.1 201 Created
Content-Type: application/json
Cache-Control: no-store

{
  "paymentId": "PAY-1001",
  "status": "accepted"
}
```

A response contains:

1. Status code.
2. Headers.
3. Optional response body.

An HTTP response status is not necessarily the final business outcome of a payment. For example, `202 Accepted` means a request was accepted for processing, not necessarily that the financial operation completed.

## **27. HTTP Methods**

HTTP methods describe the intended operation.

| Method  | Typical purpose                           |
| ------- | ----------------------------------------- |
| GET     | Retrieve a representation                 |
| HEAD    | Retrieve headers without response content |
| POST    | Submit data or perform an operation       |
| PUT     | Create or replace a resource              |
| PATCH   | Partially modify a resource               |
| DELETE  | Remove a resource                         |
| OPTIONS | Discover communication options            |
| TRACE   | Diagnostic loopback; often disabled       |
| CONNECT | Establish a tunnel                        |

### **27.1 Safe methods**

A safe method is intended to be read-only in terms of requested semantics.

GET and HEAD are safe.

An application should not use GET for an operation that transfers money or changes important business state.

### **27.2 Idempotent methods**

An operation is idempotent when repeating it has the same intended effect as performing it once.

PUT and DELETE are defined as idempotent methods.

POST is not inherently idempotent.

However, applications can implement idempotency keys for POST-based operations.

Example:

```
POST /api/v1/transfers
Idempotency-Key: transfer-2026-10001
```

The server must implement the associated persistence, conflict handling, and result-reuse logic correctly.

### **27.3 Method selection in payment APIs**

| Operation                     | Possible method                            |
| ----------------------------- | ------------------------------------------ |
| Retrieve payment              | GET                                        |
| Submit authorization          | POST                                       |
| Cancel a payment resource     | DELETE or POST, depending on API semantics |
| Update merchant configuration | PUT or PATCH                               |
| Check API capabilities        | OPTIONS                                    |
| Retrieve transaction status   | GET                                        |

Method selection must reflect actual business semantics and should be documented consistently.

## **28. HTTP Status Codes**

HTTP status codes are grouped into five classes.

| Class | Range   | Meaning                    |
| ----- | ------- | -------------------------- |
| 1xx   | 100–199 | Informational              |
| 2xx   | 200–299 | Successful HTTP processing |
| 3xx   | 300–399 | Redirection                |
| 4xx   | 400–499 | Client-side request issue  |
| 5xx   | 500–599 | Server-side failure        |

Important examples:

| Code | Meaning                |
| ---- | ---------------------- |
| 200  | OK                     |
| 201  | Created                |
| 202  | Accepted               |
| 204  | No Content             |
| 301  | Moved Permanently      |
| 302  | Found                  |
| 304  | Not Modified           |
| 307  | Temporary Redirect     |
| 308  | Permanent Redirect     |
| 400  | Bad Request            |
| 401  | Unauthorized           |
| 403  | Forbidden              |
| 404  | Not Found              |
| 405  | Method Not Allowed     |
| 408  | Request Timeout        |
| 409  | Conflict               |
| 413  | Content Too Large      |
| 415  | Unsupported Media Type |
| 422  | Unprocessable Content  |
| 429  | Too Many Requests      |
| 500  | Internal Server Error  |
| 502  | Bad Gateway            |
| 503  | Service Unavailable    |
| 504  | Gateway Timeout        |

### **28.1 401 versus 403**

- 401 indicates that valid authentication credentials are missing or not accepted.
- 403 indicates that the server understood the request but refuses to authorize it.

A client may be authenticated and still receive 403 because it lacks the required permission.

### **28.2 502 versus 504**

- 502 indicates that a gateway or proxy received an invalid response from an upstream server.
- 504 indicates that a gateway or proxy did not receive a timely upstream response.

These are particularly important when diagnosing microservice architectures.

## **29. HTTP Headers**

HTTP headers carry metadata about requests and responses.

### **29.1 General headers and message metadata**

Examples include:

```
Date
Cache-Control
Connection
Content-Length
Content-Type
Content-Encoding
```

The precise set and behavior depend on HTTP version.

### **29.2 Content negotiation**

Clients can express preferred content types and encodings.

Examples:

```
Accept: application/json
Accept-Encoding: gzip, br
Accept-Language: en
```

Servers may use these values to select an appropriate representation.

### **29.3 Authentication headers**

Examples:

```
Authorization: Bearer <token>
```

Other authentication mechanisms may use different headers or challenge-response exchanges.

Credentials and access tokens should not be logged indiscriminately.

### **29.4 Caching headers**

Important fields include:

- Cache-Control.
- ETag.
- Last-Modified.
- If-None-Match.
- If-Modified-Since.
- Expires.

Caching can improve performance and reduce server load.

However, financial and sensitive personal data often require strict caching policies.

For example:

```
Cache-Control: no-store
```

is appropriate when a response should not be stored by caches.

## **30. HTTP/1.1**

HTTP/1.1 uses a textual message format and commonly operates over TCP.

It supports persistent connections through connection reuse.

### **30.1 Persistent connections**

HTTP/1.1 allows multiple requests to use an established connection under the protocol's connection-management rules.

This reduces repeated TCP and TLS handshake overhead.

### **30.2 Pipelining**

HTTP/1.1 supports pipelining in principle, but responses must be returned in request order on the connection.

Head-of-line blocking and implementation complexity limited its practical adoption.

### **30.3 Chunked transfer encoding**

HTTP/1.1 can transmit a message body in chunks without knowing the complete body length in advance.

This is useful for streaming and generated responses.

Chunked transfer encoding is an HTTP/1.1 framing mechanism and is not used in HTTP/2 or HTTP/3.

## **31. HTTP/2**

HTTP/2 introduces a binary framing layer and multiplexed streams.

It is specified in RFC 9113.

Important features include:

- Binary framing.
- Multiplexing.
- Header compression using HPACK.
- Stream prioritization mechanisms.
- Persistent connections.
- Flow control.

### **31.1 HTTP/2 architecture**

```
              HTTP/2 Connection
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
    Stream 1       Stream 3       Stream 5
       |              |              |
     Request        Request        Request
       |              |              |
       +--------------+--------------+
                      |
                     TCP
                      |
                     IP
```

### **31.2 HPACK**

HPACK compresses HTTP/2 header fields.

It uses static and dynamic tables and Huffman coding.

This reduces repetitive header transmission.

### **31.3 HTTP/2 flow control**

HTTP/2 provides flow control at:

- Stream level.
- Connection level.

This is separate from TCP flow control.

The TCP receiver window protects the receiving TCP stack, while HTTP/2 flow control manages the flow of application data within HTTP/2 streams.

### **31.4 HTTP/2 head-of-line blocking**

HTTP/2 multiplexes streams at the application layer, but they share one TCP byte stream.

If TCP loses data, later bytes cannot be delivered in order until the missing bytes are recovered.

Therefore, TCP-level head-of-line blocking can still affect HTTP/2 streams.

## **32. HTTP/3**

HTTP/3 maps HTTP semantics onto QUIC.

It is specified in RFC 9114.

Its architecture is:

```
+------------------------------+
|            HTTP/3            |
+------------------------------+
|            QUIC              |
|                              |
|  Independent Streams         |
|  TLS 1.3 Security            |
|  Flow Control                |
|  Congestion Control          |
+------------------------------+
|             UDP              |
+------------------------------+
|              IP              |
+------------------------------+
```

HTTP/3 uses QPACK for header compression.

QPACK is designed to support header compression over independently progressing QUIC streams while controlling dependencies between encoder and decoder state.

### **32.1 HTTP version comparison**

| Feature                | HTTP/1.1                     | HTTP/2                       | HTTP/3                      |
| ---------------------- | ---------------------------- | ---------------------------- | --------------------------- |
| Framing                | Textual                      | Binary                       | Binary                      |
| Transport              | TCP                          | TCP                          | QUIC/UDP                    |
| Multiplexing           | Limited                      | Yes                          | Yes                         |
| Header compression     | None as core framing feature | HPACK                        | QPACK                       |
| Transport HOL blocking | TCP behavior                 | TCP behavior                 | Avoids cross-stream TCP HOL |
| TLS                    | Common for HTTPS             | Common for HTTPS             | Integrated with QUIC        |
| Connection migration   | No general transport support | No general transport support | QUIC supports it            |

## **33. HTTP Caching and Performance**

HTTP caching can reduce latency and network utilization.

### **33.1 Cache types**

- Browser cache.
- Reverse proxy cache.
- CDN cache.
- Application cache.
- Shared intermediary cache.

### **33.2 Cache-Control directives**

| Directive         | Meaning                                |
| ----------------- | -------------------------------------- |
| `no-store`        | Do not store the response              |
| `no-cache`        | Revalidate before reuse                |
| `public`          | May be stored by shared caches         |
| `private`         | Intended for private caches            |
| `max-age`         | Freshness lifetime                     |
| `s-maxage`        | Shared-cache freshness lifetime        |
| `must-revalidate` | Revalidation required after expiration |

### **33.3 Conditional requests**

Example:

```
If-None-Match: "v123"
```

If the representation has not changed, the server may return:

```
304 Not Modified
```

This allows the client to reuse its cached representation.

### **33.4 CDN architecture**

```
             User
               |
               v
          CDN Edge Node
               |
       +-------+-------+
       |               |
    Cache Hit       Cache Miss
       |               |
       v               v
    Response       Origin Server
                       |
                       v
                   Response
```

CDNs improve global content delivery by serving content from geographically distributed edge locations.

Dynamic financial operations generally require more careful caching than static content.

# **Part V — Transport Layer Security (TLS)**

## **34. TLS Fundamentals**

Transport Layer Security protects communication between applications over a network.

TLS provides:

1. Confidentiality.
2. Integrity.
3. Authentication.
4. Secure session-key establishment.

TLS is widely used with TCP-based protocols such as HTTPS, SMTP, and IMAP.

QUIC integrates TLS 1.3 into its handshake and transport architecture.

TLS 1.3 is specified in RFC 8446.

### **34.1 TLS architecture**

```
+--------------------------------+
| Application Protocol           |
| HTTP / SMTP / IMAP / API       |
+--------------------------------+
| TLS                            |
|                                |
| Handshake                      |
| Authentication                 |
| Key Establishment              |
| Record Protection              |
+--------------------------------+
| TCP                            |
+--------------------------------+
| IP                             |
+--------------------------------+
```

### **34.2 What TLS does not provide**

TLS does not automatically provide:

- User authorization.
- Business-level access control.
- Transaction correctness.
- Exactly-once processing.
- Protection against compromised endpoints.
- Secure storage of application secrets.
- Protection against every denial-of-service attack.

TLS protects communication, not the complete application lifecycle.

## **35. Cryptographic Foundations of TLS**

TLS combines asymmetric cryptography, symmetric encryption, hashing, and message authentication.

### **35.1 Asymmetric cryptography**

Public-key cryptography uses related public and private keys.

Examples include:

- RSA.
- Elliptic Curve Cryptography.
- ECDSA.
- EdDSA.

Modern TLS commonly uses elliptic-curve-based mechanisms for authentication and key establishment, depending on the negotiated configuration.

### **35.2 Key exchange**

TLS 1.3 commonly uses ephemeral Diffie-Hellman key exchange.

For example, with elliptic-curve Diffie-Hellman:

- Client generates an ephemeral key pair.
- Server generates an ephemeral key pair.
- Both exchange public key shares.
- Both derive the same shared secret.

Conceptually:

\\[ K = ECDH(a,B)=ECDH(b,A) \\]

Where:

- \\(a\\) and \\(b\\) are private ephemeral keys.
- \\(A\\) and \\(B\\) are corresponding public keys.

The resulting shared secret is passed through the TLS key schedule.

### **35.3 Symmetric cryptography**

Once keys are established, symmetric authenticated encryption protects application data.

Common TLS 1.3 cipher suites use AEAD algorithms such as:

- AES-128-GCM.
- AES-256-GCM.
- ChaCha20-Poly1305.

AEAD provides encryption and integrity protection together.

### **35.4 Hash functions**

Hash functions support:

- Transcript hashing.
- Key derivation.
- Authentication structures.
- Integrity-related cryptographic operations.

TLS 1.3 uses HKDF for key derivation.

## **36. Public Key Infrastructure (PKI)**

PKI provides mechanisms for managing public-key identities and certificates.

### **36.1 Digital certificates**

A digital certificate binds a public key to an identity according to a certificate issuer's validation procedures.

A certificate commonly includes:

- Subject.
- Subject public key.
- Issuer.
- Serial number.
- Validity period.
- Subject Alternative Name.
- Key usage.
- Extended key usage.
- Signature algorithm.
- Issuer signature.

### **36.2 Certificate Authority**

A Certificate Authority (CA) issues and signs certificates.

A simplified hierarchy:

```
              Root CA
                 |
                 v
           Intermediate CA
                 |
                 v
             Server CA
                 |
                 v
         api.example.com
```

The root certificate is generally trusted through the client's configured trust store.

### **36.3 Certificate validation**

A TLS client should validate:

1. Certificate-chain signatures.
2. Certificate validity period.
3. Hostname or service identity.
4. Appropriate key usage.
5. Extended key usage where applicable.
6. Trust-anchor validity.
7. Relevant revocation policy.

Disabling certificate validation to solve a connectivity problem removes an important security control.

### **36.4 SAN**

Subject Alternative Name is the primary certificate extension used to identify DNS names and other supported identities.

A certificate for:

```
api.example.com
```

should be valid for the hostname the client is connecting to.

A certificate for a different hostname should not be accepted merely because its issuing CA is trusted.

## **37. TLS 1.2 and TLS 1.3**

TLS 1.2 is specified in RFC 5246, while TLS 1.3 is specified in RFC 8446.

TLS 1.3 simplifies the handshake and removes many older cryptographic mechanisms.

| Feature                 | TLS 1.2                                | TLS 1.3                                  |
| ----------------------- | -------------------------------------- | ---------------------------------------- |
| Handshake               | More negotiation paths                 | Simplified                               |
| Key exchange            | Multiple historical options            | Modern ephemeral key exchange            |
| Static RSA key exchange | Supported in historical configurations | Removed                                  |
| Legacy cipher suites    | Broad historical support               | Restricted modern suite design           |
| 0-RTT                   | Not standard TLS 1.2 behavior          | Supported with replay considerations     |
| Forward secrecy         | Depends on key exchange                | Standard key-exchange design supports it |
| Record protection       | AEAD and older mechanisms              | AEAD-only cipher suites                  |

TLS 1.3 does not mean every connection is automatically secure. Certificate validation, implementation quality, configuration, and endpoint security remain important.

## **38. TLS 1.3 Handshake**

A simplified TLS 1.3 handshake:

```
Client                               Server
  |                                      |
  | -------- ClientHello --------------> |
  |                                      |
  | <------- ServerHello --------------- |
  | <------- EncryptedExtensions ------- |
  | <------- Certificate --------------- |
  | <------- CertificateVerify --------- |
  | <------- Finished ------------------ |
  |                                      |
  | -------- Finished -----------------> |
  |                                      |
  |        Secure Application Data       |
```

### **38.1 ClientHello**

The client proposes:

- Supported TLS versions.
- Cipher suites.
- Key shares.
- Extensions.
- Server Name Indication (SNI), where used.
- Application-Layer Protocol Negotiation (ALPN), where used.

### **38.2 ServerHello**

The server selects supported parameters and provides its key share.

### **38.3 Certificate**

The server sends its certificate chain when certificate authentication is required.

### **38.4 CertificateVerify**

The server proves possession of the private key corresponding to its certificate.

### **38.5 Finished**

Both sides verify the handshake transcript using derived cryptographic keys.

After the handshake, application data is protected.

## **39. SNI and ALPN**

### **39.1 Server Name Indication**

SNI allows a client to indicate the intended server hostname during TLS negotiation.

This is useful when multiple domains share the same IP address.

Example:

```
Client
  |
  | SNI: api.example.com
  v
Reverse Proxy
  |
  +---- api.example.com
  |
  +---- banking.example.com
  |
  +---- merchant.example.com
```

Traditional SNI is visible in the ClientHello. Encrypted ClientHello (ECH), where supported, aims to protect sensitive ClientHello information.

### **39.2 Application-Layer Protocol Negotiation**

ALPN allows client and server to negotiate the application protocol used over TLS.

Examples:

- `http/1.1`
- `h2`
- `h3` in the relevant QUIC/TLS context

ALPN helps avoid guessing the application protocol from the port number.

## **40. Mutual TLS (mTLS)**

In ordinary server-authenticated TLS, the client validates the server's certificate.

In mutual TLS, both parties authenticate using certificates.

```
+-----------------------+       +-----------------------+
| POS Terminal          |       | Payment Gateway       |
|                       |       |                       |
| Client Certificate    |       | Server Certificate    |
| Private Key           |       | Private Key           |
+-----------+-----------+       +-----------+-----------+
            |                               |
            | <------ TLS Handshake ------> |
            |                               |
            |     Mutual Authentication     |
            |                               |
            +---------- Secure ------------+
```

### **40.1 mTLS use cases**

- POS-to-gateway communication.
- Device-to-IoT-platform communication.
- Service-to-service authentication.
- Enterprise internal APIs.
- Secure administrative interfaces.
- Certificate-based workload identity.

### **40.2 Certificate lifecycle management**

A production mTLS deployment requires:

1. Device identity provisioning.
2. Private-key generation or secure import.
3. Certificate issuance.
4. Certificate renewal.
5. Expiration monitoring.
6. Revocation or equivalent deauthorization.
7. Device replacement handling.
8. Secure decommissioning.
9. Trust-store management.

For payment terminals, private keys should be protected using appropriate secure hardware and approved device-security mechanisms.

## **41. TLS Operational Troubleshooting**

Useful OpenSSL commands:

Inspect a TLS connection:

```
openssl s_client -connect example.com:443 \
  -servername example.com
```

Display certificate information:

```
openssl s_client -connect example.com:443 \
  -servername example.com </dev/null
```

Inspect a certificate:

```
openssl x509 -in certificate.pem -text -noout
```

Check certificate dates:

```
openssl x509 -in certificate.pem -noout -dates
```

Inspect certificate subject and issuer:

```
openssl x509 -in certificate.pem \
  -noout -subject -issuer
```

Test a particular TLS version:

```
openssl s_client -connect example.com:443 \
  -tls1_3 -servername example.com
```

Common problems:

| Symptom                        | Possible cause                                               |
| ------------------------------ | ------------------------------------------------------------ |
| Certificate expired            | Certificate lifecycle failure                                |
| Hostname mismatch              | Incorrect certificate identity                               |
| Unknown CA                     | Missing trust anchor                                         |
| Handshake failure              | Version, cipher, certificate, or parameter incompatibility   |
| Certificate required           | mTLS client certificate missing                              |
| Certificate revoked            | Revocation or trust-policy failure                           |
| TLS alert                      | Peer rejected a handshake or record operation                |
| Intermittent handshake failure | Network, server load, or inconsistent endpoint configuration |

Never solve certificate errors by permanently disabling certificate validation.

# **Part VI — Essential Internet and Enterprise Application Protocols**

## **42. Secure Shell (SSH)**

SSH provides secure remote access and command execution over an insecure network.

It is specified in RFC 4251 and related documents.

SSH commonly uses TCP port 22.

### **42.1 SSH architecture**

```
+-------------------------+
| SSH Client              |
|                         |
| Terminal / Automation   |
+------------+------------+
             |
             | Encrypted SSH
             |
             v
+-------------------------+
| SSH Server              |
|                         |
| Authentication          |
| Session Management      |
| Command Execution       |
+-------------------------+
```

SSH supports:

- Remote shell access.
- Remote command execution.
- File transfer.
- Port forwarding.
- Tunneling.
- Administrative automation.

### **42.2 SSH authentication**

Common methods include:

- Password authentication.
- Public-key authentication.
- Certificate-based authentication.
- Keyboard-interactive authentication.

Public-key authentication is widely used for server administration.

### **42.3 SSH key architecture**

An SSH key pair consists of:

- Private key: retained securely by the owner.
- Public key: installed on authorized systems.

```
Administrator
     |
     | Private Key
     v
SSH Client
     |
     | Authentication
     v
SSH Server
     |
     | Authorized Public Key
     v
Access Granted
```

Private keys should be protected using appropriate file permissions, passphrases, and hardware-backed key storage where suitable.

### **42.4 SSH commands**

Connect:

```
ssh user@server.example.com
```

Specify a private key:

```
ssh -i ~/.ssh/id_ed25519 user@server.example.com
```

Copy a file:

```
scp report.txt user@server.example.com:/tmp/
```

Use SFTP:

```
sftp user@server.example.com
```

Create a local port forward:

```
ssh -L 5433:127.0.0.1:5432 user@server.example.com
```

This forwards local port 5433 to the remote server's PostgreSQL endpoint.

### **42.5 SSH operational security**

- Disable direct root login where appropriate.
- Prefer key-based authentication.
- Protect private keys.
- Restrict administrative access.
- Monitor authentication failures.
- Use MFA where appropriate.
- Disable unnecessary forwarding capabilities.
- Maintain host-key verification.
- Keep SSH implementations updated.

## **43. Simple Mail Transfer Protocol (SMTP)**

SMTP is used for sending and relaying electronic mail.

It is specified in RFC 5321, with message formats defined in related email standards.

### **43.1 SMTP architecture**

```
+-------------+        +-------------+
| Mail Client | -----> | Mail Server |
+-------------+        +------+------+
                              |
                              | SMTP Relay
                              |
                              v
                       +-------------+
                       | Destination |
                       | Mail Server |
                       +------+------+
                              |
                              v
                       +-------------+
                       | Recipient   |
                       | Mailbox     |
                       +-------------+
```

### **43.2 Common SMTP ports**

| Port | Purpose                                    |
| ---- | ------------------------------------------ |
| 25   | Server-to-server SMTP relay                |
| 587  | Message submission, commonly with STARTTLS |
| 465  | Message submission over implicit TLS       |

### **43.3 SMTP conversation**

A simplified SMTP session:

```
Client:  EHLO mail.example.com
Server:  250 Hello

Client:  MAIL FROM:<sender@example.com>
Server:  250 OK

Client:  RCPT TO:<receiver@example.com>
Server:  250 OK

Client:  DATA
Server:  354 Start mail input

Client:  Message content
Client:  .

Server:  250 Message accepted

Client:  QUIT
```

### **43.4 Email delivery architecture**

SMTP handles message submission and relay, while other protocols are commonly used to retrieve or synchronize mail.

Important supporting standards include:

- MIME: Multipurpose Internet Mail Extensions.
- SPF: Sender Policy Framework.
- DKIM: DomainKeys Identified Mail.
- DMARC: Domain-based Message Authentication, Reporting, and Conformance.

These help support structured messages and email authentication.

## **44. Internet Message Access Protocol (IMAP)**

IMAP enables users to access and synchronize messages stored on a mail server.

It is specified in RFC 9051.

Common ports:

| Port | Purpose                |
| ---- | ---------------------- |
| 143  | IMAP                   |
| 993  | IMAP over implicit TLS |

IMAP supports:

- Mailbox folders.
- Message synchronization.
- Message flags.
- Server-side message storage.
- Partial message retrieval.
- Multiple-client access.

### **44.1 IMAP versus POP3**

| Feature           | IMAP                   | POP3              |
| ----------------- | ---------------------- | ----------------- |
| Primary model     | Server synchronization | Mailbox retrieval |
| Folders           | Supported              | Limited           |
| Multiple devices  | Strong support         | Less capable      |
| Server-side state | Yes                    | More limited      |
| Synchronization   | Yes                    | Limited           |

POP3 is specified in RFC 1939.

## **45. Network Time Protocol (NTP)**

NTP synchronizes clocks across networked systems.

It is specified in RFC 5905 for NTPv4.

Accurate time is important for:

- Distributed systems.
- Transaction timestamps.
- Audit trails.
- Certificate validation.
- Log correlation.
- Fraud investigation.
- Authentication systems.
- Financial reconciliation.

NTP commonly uses UDP port 123.

### **45.1 NTP architecture**

```
           Reference Clock
                 |
                 v
             NTP Server
                 |
        +--------+--------+
        |                 |
        v                 v
     Server A          Server B
        |                 |
        v                 v
     Client A          Client B
```

### **45.2 NTP stratum**

NTP uses stratum values to represent synchronization distance from a reference clock.

| Stratum | Meaning                                            |
| ------- | -------------------------------------------------- |
| 0       | Reference clocks, not ordinary network servers     |
| 1       | Servers directly synchronized to stratum 0 sources |
| 2       | Servers synchronized to stratum 1                  |
| 3+      | Further levels of synchronization                  |

Stratum is not a complete measurement of clock accuracy.

### **45.3 NTP security**

Time manipulation can affect security and transaction processing.

Important protections include:

- Authenticated time synchronization.
- Secure network paths.
- Multiple trustworthy time sources.
- Monitoring clock drift.
- Monitoring synchronization state.
- Access control for time services.

Network Time Security (NTS) provides a standardized mechanism for securing NTP client-server communication.

For payment and audit systems, timestamps should be generated and validated carefully, with a distinction between wall-clock time and monotonic time.

## **46. Simple Network Management Protocol (SNMP)**

SNMP supports network-device monitoring and management.

It is commonly used with:

- Routers.
- Switches.
- Firewalls.
- Servers.
- Printers.
- UPS systems.
- Network appliances.

### **46.1 SNMP architecture**

```
+---------------------+
| Network Management  |
| System              |
|                     |
| SNMP Manager        |
+----------+----------+
           |
           | SNMP
           |
    +------+------+
    |             |
    v             v
+---------+   +---------+
| Router  |   | Switch  |
| Agent   |   | Agent   |
+---------+   +---------+
```

### **46.2 SNMP components**

- Manager: central monitoring system.
- Agent: software on the managed device.
- Managed object: a monitored or configurable value.
- MIB: Management Information Base.
- OID: Object Identifier.

### **46.3 SNMP operations**

Common operations include:

- GET.
- GETNEXT.
- GETBULK.
- SET.
- RESPONSE.
- TRAP.
- INFORM.

### **46.4 SNMP versions**

| Version | Security characteristics                               |
| ------- | ------------------------------------------------------ |
| SNMPv1  | Basic community-based access                           |
| SNMPv2c | Improved protocol operations, community-based security |
| SNMPv3  | Authentication, integrity, and privacy mechanisms      |

SNMPv3 is generally preferred for security-sensitive management environments.

## **47. MQTT — Message Queuing Telemetry Transport**

MQTT is a lightweight publish-subscribe messaging protocol widely used in IoT.

It is standardized by OASIS and also published as ISO/IEC 20922.

MQTT is especially useful when devices need to exchange telemetry and commands through a message broker.

### **47.1 MQTT architecture**

```
+-------------+        +----------------+
| Publisher   | -----> |                |
|             |        | MQTT Broker    |
+-------------+        |                |
                       +--------+-------+
                                |
                         Publish Routing
                                |
                     +----------+----------+
                     |                     |
                     v                     v
               +-----------+         +-----------+
               | Subscriber|         | Subscriber|
               | Dashboard |         | Analytics |
               +-----------+         +-----------+
```

### **47.2 MQTT concepts**

**Broker:** Receives messages and distributes them to subscribers.

**Publisher:** Sends messages to topics.

**Subscriber:** Receives messages from subscribed topics.

**Topic:** Hierarchical message-routing name.

Example:

```
payment/terminal/1001/status
payment/terminal/1001/telemetry
payment/terminal/1001/voice
```

### **47.3 MQTT message flow**

```
Terminal
   |
   | PUBLISH
   | Topic: payment/terminal/1001/status
   v
MQTT Broker
   |
   | Subscription Match
   v
Monitoring Service
```

### **47.4 MQTT QoS**

MQTT supports three delivery quality levels.

| QoS | Semantics                                        |
| --- | ------------------------------------------------ |
| 0   | At most once                                     |
| 1   | At least once                                    |
| 2   | Exactly once at the MQTT protocol delivery level |

QoS 2 does not guarantee exactly-once execution of a financial business operation.

The application must still implement transaction identifiers, deduplication, persistence, and business-level idempotency.

### **47.5 MQTT retained messages**

A retained message allows a broker to store the latest retained message for a topic and provide it to future subscribers.

This can be useful for current device status.

### **47.6 MQTT Last Will and Testament**

A Last Will and Testament message allows a broker to publish a configured message if a client disconnects unexpectedly under applicable protocol conditions.

This is useful for device-presence monitoring.

### **47.7 MQTT ports**

| Port | Typical use                                                   |
| ---- | ------------------------------------------------------------- |
| 1883 | MQTT without TLS                                              |
| 8883 | MQTT over TLS                                                 |
| 9001 | Common WebSocket deployment example; implementation-dependent |

### **47.8 MQTT security**

- TLS encryption.
- Certificate-based authentication.
- Username/password authentication where appropriate.
- Topic-level authorization.
- Client identity management.
- Broker access control.
- Rate limiting.
- Message-size limits.
- Secure credential provisioning.

## **48. Constrained Application Protocol (CoAP)**

CoAP is a specialized web-transfer protocol for constrained devices and networks.

It is specified in RFC 7252.

CoAP is designed for devices with limited memory, CPU, bandwidth, or power.

It has REST-like semantics and commonly operates over UDP.

### **48.1 CoAP architecture**

```
+----------------------+
| Constrained Device   |
|                      |
| CoAP Client          |
+----------+-----------+
           |
           | CoAP
           |
           v
+----------------------+
| CoAP Server          |
|                      |
| Resource Handlers    |
+----------------------+
```

### **48.2 CoAP methods**

CoAP includes familiar operations:

- GET.
- POST.
- PUT.
- DELETE.

### **48.3 CoAP message types**

Traditional CoAP defines:

| Type | Meaning         |
| ---- | --------------- |
| CON  | Confirmable     |
| NON  | Non-confirmable |
| ACK  | Acknowledgment  |
| RST  | Reset           |

Confirmable messages require acknowledgment behavior, while non-confirmable messages do not require the same exchange.

### **48.4 CoAP security**

CoAP can use:

- DTLS.
- Object Security for Constrained RESTful Environments (OSCORE).

OSCORE protects application messages end-to-end in relevant CoAP architectures, including certain proxy scenarios.

## **49. WebSocket**

WebSocket enables full-duplex communication between a client and server over a persistent connection.

It is specified in RFC 6455.

Unlike conventional HTTP request-response exchanges, WebSocket allows either endpoint to send messages at any time after the connection is established.

### **49.1 WebSocket architecture**

```
+-------------------+
| Browser / Client  |
+---------+---------+
          |
          | HTTP Upgrade
          |
          v
+-------------------+
| WebSocket Server  |
+---------+---------+
          |
          | Persistent
          | Full-Duplex
          |
          v
    Bidirectional
    Message Exchange
```

### **49.2 WebSocket handshake**

A WebSocket connection begins with an HTTP upgrade exchange in the traditional WebSocket-over-HTTP/1.1 model.

After successful negotiation, communication uses WebSocket framing.

### **49.3 Common use cases**

- Live dashboards.
- Trading interfaces.
- Transaction status updates.
- Device monitoring.
- Collaborative applications.
- Interactive web applications.

WebSocket is not inherently a durable message queue. If a connection breaks, the application needs reconnection, message sequencing, and state-recovery mechanisms where required.

# **Part VII — API and Distributed Application Protocols**

## **50. REST Architecture**

Representational State Transfer (REST) is an architectural style for distributed systems.

It is associated with the work of Roy Fielding.

REST is not simply a synonym for JSON over HTTP.

Its architectural constraints include:

1. Client-server separation.
2. Stateless interaction.
3. Cacheability.
4. Uniform interface.
5. Layered system.
6. Code-on-demand as an optional constraint.

### **50.1 Resource-oriented API design**

A resource-oriented API models entities as addressable resources.

Example:

```
GET    /api/v1/merchants
GET    /api/v1/merchants/1001
POST   /api/v1/merchants
PUT    /api/v1/merchants/1001
PATCH  /api/v1/merchants/1001
DELETE /api/v1/merchants/1001
```

### **50.2 REST response design**

A structured response might contain:

```
{
  "transactionId": "TXN-1001",
  "status": "APPROVED",
  "amount": 1250,
  "currency": "NPR",
  "reference": "ACQ-98765"
}
```

The schema should specify:

- Required fields.
- Data types.
- Constraints.
- Enumerated values.
- Error structures.
- Versioning rules.

### **50.3 API versioning**

Common strategies include:

- URI versioning.
- Header versioning.
- Media-type versioning.

Example:

```
/api/v1/payments
/api/v2/payments
```

Versioning should avoid unnecessary duplication and support controlled migration.

### **50.4 Pagination**

Large collections should not be returned without bounds.

Common approaches include:

- Offset pagination.
- Page-number pagination.
- Cursor pagination.

Cursor pagination is often preferable for large, frequently changing datasets.

### **50.5 API error design**

A consistent error response might contain:

```
{
  "error": {
    "code": "INVALID_TRANSACTION",
    "message": "The transaction request is invalid",
    "traceId": "trace-1001"
  }
}
```

Sensitive implementation details should not be exposed in client-facing errors.

## **51. Remote Procedure Call (RPC)**

RPC allows a client to invoke an operation provided by another service.

Conceptually:

```
Client
  |
  | Invoke remote operation
  v
RPC Framework
  |
  | Serialize request
  v
Network
  |
  | Deserialize request
  v
Server Procedure
  |
  | Execute operation
  v
Response
```

RPC frameworks often provide:

- Interface definitions.
- Serialization.
- Client stubs.
- Server dispatch.
- Error handling.
- Service discovery integration.
- Streaming.

RPC is an interaction model, not a single transport protocol.

## **52. gRPC**

gRPC is a high-performance RPC framework originally developed at Google.

It commonly uses HTTP/2 and Protocol Buffers.

### **52.1 gRPC architecture**

```
+--------------------------+
| Client Application       |
+--------------------------+
            |
            v
+--------------------------+
| Generated Client Stub    |
+--------------------------+
            |
            v
+--------------------------+
| HTTP/2 + Protobuf        |
+--------------------------+
            |
            v
+--------------------------+
| Generated Server Stub    |
+--------------------------+
            |
            v
+--------------------------+
| Service Implementation  |
+--------------------------+
```

### **52.2 Protocol Buffers**

Protocol Buffers provide a schema-based binary serialization mechanism.

Example:

```

syntax = "proto3";

package payment;

service PaymentService {
  rpc GetPayment(GetPaymentRequest)
      returns (GetPaymentResponse);
}

message GetPaymentRequest {
  string transaction_id = 1;
}

message GetPaymentResponse {
  string transaction_id = 1;
  string status = 2;
  int64 amount_minor_units = 3;
  string currency = 4;
}

```

The schema can generate client and server interfaces in supported programming languages.

### **52.3 gRPC communication patterns**

| Pattern                 | Description                     |
| ----------------------- | ------------------------------- |
| Unary                   | One request, one response       |
| Server streaming        | One request, multiple responses |
| Client streaming        | Multiple requests, one response |
| Bidirectional streaming | Multiple requests and responses |

### **52.4 gRPC and REST comparison**

| Property                       | REST-style HTTP API                                     | gRPC                                     |
| ------------------------------ | ------------------------------------------------------- | ---------------------------------------- |
| Common representation          | JSON                                                    | Protocol Buffers                         |
| Interface definition           | OpenAPI commonly used                                   | Protobuf                                 |
| Transport                      | HTTP/1.1, HTTP/2, or HTTP/3 depending on implementation | Commonly HTTP/2                          |
| Browser support                | Broad                                                   | Requires appropriate browser integration |
| Streaming                      | Possible                                                | Built-in streaming patterns              |
| Human readability              | High with JSON                                          | Lower with binary Protobuf               |
| Internal service communication | Common                                                  | Particularly useful                      |

### **52.5 gRPC engineering considerations**

- Define backward-compatible schemas.
- Set explicit deadlines.
- Propagate cancellation.
- Handle retries carefully.
- Use TLS or mTLS.
- Set message-size limits.
- Implement authorization.
- Instrument RPC latency and errors.

## **53. API Serialization Formats**

Distributed applications need a way to represent structured data.

Common formats include:

| Format           | Characteristics                        |
| ---------------- | -------------------------------------- |
| JSON             | Human-readable, widely supported       |
| XML              | Structured markup, namespaces, schemas |
| Protocol Buffers | Compact binary schema-based format     |
| ASN.1            | Formal data-description notation       |
| CBOR             | Compact binary JSON-like data model    |
| MessagePack      | Compact binary serialization           |
| FlatBuffers      | Efficient structured access            |
| Avro             | Schema-based data serialization        |

### **53.1 JSON**

JSON is widely used in REST APIs.

Advantages:

- Human-readable.
- Easy to debug.
- Broad language support.
- Simple tooling.

Disadvantages:

- Larger payloads than many binary formats.
- No native schema enforcement.
- Numeric and date handling require conventions.
- Duplicate object keys and malformed data need careful handling.

### **53.2 XML**

XML supports structured documents, namespaces, and schemas.

It remains important in:

- Enterprise integration.
- SOAP services.
- Financial messaging.
- Legacy systems.

Security-sensitive XML processing must guard against XML External Entity (XXE) vulnerabilities.

### **53.3 Protocol Buffers**

Protocol Buffers provide compact, typed, schema-driven serialization.

They are useful for high-volume service communication and strongly defined interfaces.

### **53.4 CBOR**

CBOR is useful in constrained environments because it provides compact binary representations.

It is relevant to IoT, constrained RESTful environments, and certain security protocols.

# **Part VIII — Application Protocol Security and Operations**

## **54. Application Protocol Threats**

Application-layer communication introduces security risks beyond basic network reachability.

| Threat                       | Description                                        |
| ---------------------------- | -------------------------------------------------- |
| DNS spoofing                 | Manipulated DNS answers                            |
| DNS cache poisoning          | Incorrect data inserted into a resolver cache      |
| HTTP request smuggling       | Inconsistent request parsing across intermediaries |
| HTTP header injection        | Malicious data inserted into headers               |
| Credential exposure          | Sensitive authentication information leaked        |
| Replay attacks               | Previously valid requests are reused               |
| XML external entity attacks  | Unsafe XML entity processing                       |
| MQTT topic abuse             | Unauthorized publication or subscription           |
| API abuse                    | Excessive or unauthorized API operations           |
| Protocol downgrade           | Weaker protocol or security negotiation            |
| Certificate misconfiguration | Invalid identity or trust relationships            |

### **54.1 HTTP request smuggling**

Request smuggling can occur when a frontend proxy and backend server interpret HTTP message boundaries differently.

It is associated with inconsistent parsing of message framing.

Defenses include:

- Consistent HTTP implementations.
- Strict request validation.
- Correct intermediary configuration.
- Avoiding ambiguous message framing.
- Keeping proxy and backend software updated.

### **54.2 Replay attacks**

An attacker may attempt to resend a previously valid request.

Defenses depend on the protocol and application:

- Nonces.
- Timestamps.
- Request identifiers.
- Replay windows.
- Idempotency keys.
- Cryptographic request authentication.
- Server-side duplicate detection.

### **54.3 Protocol downgrade**

A downgrade attack attempts to force communication to use weaker protocol capabilities.

Defenses include:

- Secure version configuration.
- Correct negotiation validation.
- Removing obsolete protocol support.
- Secure certificate validation.
- Monitoring failed and unusual negotiations.

## **55. Protocol Observability**

Application protocol monitoring should correlate network events with application behavior.

A useful observability model:

```
+---------------------------+
| Application Metrics       |
| Request rate / Errors     |
+---------------------------+
             |
+---------------------------+
| Distributed Tracing       |
| Trace ID / Span ID        |
+---------------------------+
             |
+---------------------------+
| Application Logs          |
| Events / Outcomes         |
+---------------------------+
             |
+---------------------------+
| Protocol Metrics          |
| DNS / TCP / TLS / HTTP    |
+---------------------------+
             |
+---------------------------+
| Network Telemetry         |
| Packets / Interfaces      |
+---------------------------+
```

Important measurements include:

- DNS lookup latency.
- DNS failure rate.
- DHCP allocation failures.
- ICMP error rates.
- HTTP request latency.
- HTTP status distribution.
- TLS handshake duration.
- Certificate expiration.
- gRPC status codes.
- MQTT delivery and connection metrics.
- NTP offset.
- SMTP delivery failures.

### **55.1 Distributed tracing**

A trace identifier can correlate activity across services.

Example:

```
POS Terminal
    |
    | trace_id = abc123
    v
API Gateway
    |
    | trace_id = abc123
    v
Payment Router
    |
    | trace_id = abc123
    v
Acquirer Connector
```

Sensitive payment information must not be placed indiscriminately into trace attributes or logs.

Observability systems should use appropriate data minimization, access control, and retention policies.

## **56. Protocol Selection in Enterprise and IoT Systems**

| Requirement                    | Suitable protocol family |
| ------------------------------ | ------------------------ |
| Human-facing web application   | HTTP                     |
| Secure web API                 | HTTPS                    |
| Internal typed RPC             | gRPC                     |
| Device telemetry               | MQTT                     |
| Constrained device interaction | CoAP                     |
| Remote administration          | SSH                      |
| Email delivery                 | SMTP                     |
| Mail synchronization           | IMAP                     |
| Network monitoring             | SNMP                     |
| Time synchronization           | NTP                      |
| Name resolution                | DNS                      |
| Automatic IPv4 configuration   | DHCP                     |
| Network error reporting        | ICMP                     |
| Secure transport               | TLS / DTLS / QUIC        |

No single protocol solves every communication problem.

Selection should account for:

- Message semantics.
- Delivery requirements.
- Latency.
- Bandwidth.
- Power consumption.
- Security.
- Interoperability.
- Operational tooling.
- Failure recovery.
- Long-term maintainability.

# **Part IX — Integrated Architecture Case Studies**

## **57. Case Study A: Enterprise Network Bootstrap**

Consider a newly connected workstation.

```
          Workstation
               |
               | Link Up
               v
          DHCP Discover
               |
               v
          DHCP Server
               |
               | IP Configuration
               v
          DNS Resolver
               |
               | Resolve internal service
               v
          Internal API
               |
               | TLS Handshake
               v
          Application Login
```

The workstation requires several protocols before a user can access an internal application:

1. Ethernet or Wi-Fi link establishment.
2. DHCP configuration.
3. DNS resolution.
4. TCP or QUIC connectivity.
5. TLS security.
6. HTTP application communication.
7. Application authentication.

A failure at any stage can prevent successful access.

The correct troubleshooting method is to identify the first failing stage rather than repeatedly changing application settings.

## **58. Case Study B: POS Terminal Communication**

Consider a POS terminal connecting to a payment gateway.

```
+----------------------------+
| POS Terminal               |
|                            |
| Payment Application        |
| Device Identity            |
| Transaction State          |
+-------------+--------------+
              |
              | DNS
              v
+----------------------------+
| Internal / Public Resolver |
+----------------------------+
              |
              | Gateway Address
              v
+----------------------------+
| Payment Gateway            |
|                            |
| HTTPS API                  |
| TLS / mTLS                 |
| Authentication             |
+-------------+--------------+
              |
              v
+----------------------------+
| Payment Switch             |
|                            |
| Transaction Routing        |
| Idempotency                |
| Reconciliation             |
+----------------------------+
```

Relevant engineering requirements:

- Reliable DNS configuration.
- Secure device identity.
- Correct TLS certificate validation.
- Defined HTTP API semantics.
- Transaction identifiers.
- Request deadlines.
- Idempotent retry behavior.
- Audit logging.
- Accurate time synchronization.
- Secure certificate lifecycle management.

## **59. Case Study C: FEWA-Style IoT Voice Notification**

Consider an IoT notification architecture in which a financial institution sends transaction information to a server, which forwards it to a payment terminal.

```
+---------------------------+
| Bank / Financial          |
| Institution               |
+-------------+-------------+
              |
              | HTTPS REST
              v
+---------------------------+
| IoT Notification Server   |
|                           |
| Authentication            |
| Payload Validation        |
| Message Tracking          |
+-------------+-------------+
              |
              | MQTT over TLS
              v
+---------------------------+
| MQTT Broker               |
+-------------+-------------+
              |
              | Topic Delivery
              v
+---------------------------+
| Payment Terminal          |
|                           |
| MQTT Client               |
| Message Validation        |
| Voice Confirmation       |
+---------------------------+
```

Protocol responsibilities:

| Component                | Protocol          | Responsibility        |
| ------------------------ | ----------------- | --------------------- |
| Bank to IoT server       | HTTPS             | Secure API submission |
| Server to broker         | MQTT over TLS     | Message publication   |
| Broker to terminal       | MQTT over TLS     | Message delivery      |
| Terminal to DNS          | DNS               | Broker resolution     |
| Terminal to time service | NTP or equivalent | Clock synchronization |

Important application-level concerns:

- Unique message IDs.
- Transaction reference validation.
- Duplicate notification detection.
- Message expiration.
- Terminal availability.
- MQTT session persistence.
- Topic authorization.
- Delivery acknowledgments.
- Sensitive-data minimization.
- Message ordering where required.

An MQTT delivery acknowledgment does not prove that the terminal successfully played the voice notification. That requires application-level processing confirmation.

# **Part X — Practical Laboratory Program**

## **60. Laboratory 1: DNS Resolution**

Commands:

```
dig example.com
dig example.com A
dig example.com AAAA
dig example.com MX
dig +trace example.com
```

Tasks:

1. Identify the recursive resolver.
2. Inspect DNS answer records.
3. Record TTL values.
4. Compare IPv4 and IPv6 resolution.
5. Investigate NXDOMAIN behavior.
6. Compare results from two resolvers.

## **61. Laboratory 2: DHCP Inspection**

On Linux:

```
ip address
ip route
resolvectl status
```

Depending on the DHCP client and Linux distribution, inspect:

```
journalctl -u NetworkManager
```

or:

```
journalctl -u systemd-networkd
```

Tasks:

1. Identify the assigned address.
2. Identify the default gateway.
3. Identify DNS servers.
4. Inspect DHCP lease information.
5. Investigate a controlled lease renewal.
6. Explain the DORA exchange.

## **62. Laboratory 3: ICMP and Traceroute**

Run:

```
ping -c 5 example.com
traceroute example.com
tracepath example.com
```

Tasks:

1. Compare IP-based and hostname-based ping.
2. Identify responding routers.
3. Explain nonresponding hops.
4. Investigate path MTU information.
5. Compare UDP and TCP traceroute.

## **63. Laboratory 4: HTTP Request Analysis**

Use `curl`:

```
curl -v https://example.com
```

Inspect headers:

```
curl -I https://example.com
```

Submit JSON:

```
curl -X POST https://httpbin.org/post \
  -H "Content-Type: application/json" \
  -d '{"message":"network engineering"}'
```

Tasks:

1. Inspect HTTP request headers.
2. Identify response status.
3. Observe TLS negotiation.
4. Compare GET and POST.
5. Investigate redirects.
6. Inspect response caching headers.

Use test services only for non-sensitive experimental data.

## **64. Laboratory 5: TLS Certificate Inspection**

Run:

```
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

Tasks:

1. Identify the certificate subject.
2. Inspect issuer.
3. Verify expiration dates.
4. Examine the certificate chain.
5. Identify negotiated TLS version.
6. Identify the cipher suite.
7. Explain why hostname validation matters.

## **65. Laboratory 6: MQTT Communication**

Use a local test broker or a controlled MQTT environment.

Subscribe:

```
mosquitto_sub \
  -h localhost \
  -t 'lab/device/status'
```

Publish:

```
mosquitto_pub \
  -h localhost \
  -t 'lab/device/status' \
  -m 'ONLINE'
```

Tasks:

1. Publish a message.
2. Subscribe to multiple topics.
3. Compare QoS 0, 1, and 2.
4. Test retained messages.
5. Test Last Will and Testament.
6. Introduce authentication.
7. Configure TLS.

Do not expose an unauthenticated MQTT broker to an untrusted network.

## **66. Laboratory 7: REST and gRPC Comparison**

Build a small service with:

- A REST endpoint.
- A gRPC endpoint.
- A shared business operation.
- Structured request validation.
- Consistent error responses.

Compare:

- Serialization.
- Payload size.
- Latency.
- Interface definition.
- Error propagation.
- Client generation.
- Observability.

## **67. Laboratory 8: Integrated Protocol Troubleshooting**

Simulate the following failure sequence:

```
Client
  |
  | DNS lookup
  X DNS failure
  |
  | No valid destination
  X Application cannot connect
```

Then investigate a separate TLS failure:

```
Client
  |
  | DNS succeeds
  v
Server IP
  |
  | TCP succeeds
  v
TLS Handshake
  |
  X Certificate validation fails
```

Finally, investigate an HTTP failure:

```
DNS succeeds
    |
TCP succeeds
    |
TLS succeeds
    |
HTTP request returns 503
```

The goal is to distinguish failures by layer and avoid treating all network errors as equivalent.

# **Part XI — Chapter Consolidation**

## **68. Essential Engineering Principles**

1. DNS provides distributed name resolution.
2. Recursive resolvers and authoritative servers perform different roles.
3. DNS records represent addresses, aliases, mail routing, service discovery, and other information.
4. TTL controls DNS cache lifetime.
5. DNSSEC authenticates DNS data; DoT and DoH encrypt DNS transport.
6. DHCP automatically distributes network configuration.
7. DORA represents the common DHCPv4 allocation sequence.
8. DHCP relay agents support centralized services across routed networks.
9. DHCP snooping can help defend against rogue DHCP servers.
10. ICMP communicates IP-layer errors and diagnostics.
11. ICMPv6 is essential to normal IPv6 operation.
12. Traceroute uses TTL/Hop Limit expiration behavior.
13. PMTU problems can cause seemingly unexplained application stalls.
14. HTTP defines application request-response semantics.
15. HTTP methods should reflect operation semantics.
16. HTTP status codes describe HTTP processing outcomes, not necessarily financial outcomes.
17. HTTP/2 uses multiplexed streams over TCP.
18. HTTP/3 uses QUIC and supports independent transport streams.
19. TLS provides encryption, integrity, and authentication.
20. PKI provides certificate-based identity and trust.
21. mTLS authenticates both communicating endpoints.
22. SSH provides secure remote administration.
23. SMTP supports email submission and relay.
24. IMAP supports server-side mailbox synchronization.
25. NTP supports accurate distributed time.
26. SNMP supports network monitoring and management.
27. MQTT provides lightweight publish-subscribe messaging.
28. CoAP supports constrained application environments.
29. WebSocket provides persistent full-duplex communication.
30. REST and gRPC provide different approaches to distributed application communication.
31. Application-level reliability and business correctness must be designed independently of transport reliability.

## **69. Knowledge Assessment**

### **Conceptual questions**

1. Explain the hierarchical structure of DNS.
2. Differentiate recursive and authoritative DNS servers.
3. Explain A, AAAA, CNAME, MX, NS, PTR, and SRV records.
4. What is the purpose of DNSSEC?
5. How does DNS over HTTPS differ from DNSSEC?
6. Explain the DHCP DORA process.
7. What are DHCP T1 and T2 timers?
8. Why are DHCP relay agents necessary?
9. What is DHCP snooping?
10. What is the purpose of ICMP?
11. How does traceroute identify network hops?
12. Why is ICMPv6 essential for IPv6?
13. What is Path MTU Discovery?
14. Explain HTTP safe and idempotent methods.
15. Differentiate HTTP 401 and 403.
16. Explain HTTP/1.1, HTTP/2, and HTTP/3.
17. What is the role of TLS?
18. What is the purpose of a Certificate Authority?
19. Explain the TLS 1.3 handshake.
20. What is the difference between TLS and mTLS?
21. Explain SMTP and IMAP.
22. What is the role of NTP?
23. Explain MQTT's publish-subscribe architecture.
24. What are MQTT QoS levels?
25. Compare REST and gRPC.

### **Analytical questions**

1. Why can a DNS record change take time to become visible across different resolvers?
2. Why can blocking all ICMP traffic break IPv6?
3. Why might ping succeed while HTTPS fails?
4. Why can HTTP/2 still experience TCP-level head-of-line blocking?
5. Why is a successful TLS handshake insufficient to prove that a payment operation is authorized?
6. Why does MQTT QoS 2 not guarantee exactly-once financial transaction execution?
7. How can incorrect NTP synchronization affect audit trails?
8. Why should a POS terminal validate the hostname in a TLS certificate?
9. How can an incorrect DHCP server compromise an enterprise network?
10. Why should internal service discovery avoid relying exclusively on hardcoded IP addresses?

### **Practical competency checklist**

- Perform DNS queries using `dig`.
- Explain recursive DNS resolution.
- Inspect DHCP configuration.
- Explain DHCP lease renewal.
- Interpret ICMP errors.
- Use traceroute and tracepath.
- Diagnose MTU-related problems.
- Analyze HTTP requests with curl.
- Inspect HTTP status codes and headers.
- Compare HTTP versions.
- Inspect TLS certificates using OpenSSL.
- Explain certificate-chain validation.
- Configure and test mTLS conceptually.
- Use SSH securely.
- Explain SMTP and IMAP.
- Inspect NTP synchronization.
- Understand SNMP architecture.
- Publish and subscribe using MQTT.
- Compare MQTT and CoAP.
- Implement a REST endpoint.
- Define a gRPC service.
- Diagnose DNS, TLS, and HTTP failures independently.

## **70. Recommended Standards and References**

| Standard | Subject                              |
| -------- | ------------------------------------ |
| RFC 1034 | DNS concepts and facilities          |
| RFC 1035 | DNS implementation and specification |
| RFC 2131 | DHCP                                 |
| RFC 2132 | DHCP options                         |
| RFC 8415 | DHCPv6                               |
| RFC 792  | ICMPv4                               |
| RFC 4443 | ICMPv6                               |
| RFC 8200 | IPv6                                 |
| RFC 9110 | HTTP semantics                       |
| RFC 9112 | HTTP/1.1                             |
| RFC 9113 | HTTP/2                               |
| RFC 9114 | HTTP/3                               |
| RFC 8446 | TLS 1.3                              |
| RFC 9298 | Proxying UDP in HTTP                 |
| RFC 4251 | SSH architecture                     |
| RFC 5321 | SMTP                                 |
| RFC 9051 | IMAP4rev2                            |
| RFC 5905 | NTPv4                                |
| RFC 3411 | SNMP architecture                    |
| RFC 7252 | CoAP                                 |
| RFC 6455 | WebSocket                            |
| RFC 9000 | QUIC                                 |
| RFC 9001 | TLS for QUIC                         |
| RFC 8445 | ICE connectivity establishment       |
| RFC 8785 | JSON Canonicalization Scheme         |

Additional official references:

- [RFC Editor — Internet Standards](https://www.rfc-editor.org/?utm_source=chatgpt.com)
- [IANA DNS Parameters](https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml?utm_source=chatgpt.com)
- [IANA Service Name and Port Registry](https://www.iana.org/assignments/service-names-port-numbers/service-names-port-numbers.xhtml?utm_source=chatgpt.com)
- [Wireshark Documentation](https://www.wireshark.org/docs/?utm_source=chatgpt.com)

# **Chapter 09 — Completion**

Completed

This chapter connected the network and transport foundations to the application protocols used by browsers, APIs, enterprise infrastructure, financial systems, and IoT devices.

The next chapter moves deeper into dynamic routing protocols and the engineering of large-scale routed networks.

## **Next — Chapter 10: Routing Protocols — OSPF, IS-IS, BGP, and Advanced Routing**

Upcoming focus:

1. Routing protocol architecture and control-plane design.
2. Autonomous systems and inter-domain routing.
3. Distance-vector and link-state algorithms.
4. OSPF areas, LSAs, LSDB, SPF, DR/BDR, and convergence.
5. IS-IS architecture, levels, TLVs, and large-scale deployments.
6. BGP sessions, message types, attributes, path selection, and route advertisement.
7. eBGP, iBGP, route reflectors, and confederations.
8. BGP communities, filtering, policy, and route control.
9. Route redistribution and route leaking.
10. Multihoming, peering, transit, and Internet routing.
11. Routing security: RPKI, ROAs, prefix filtering, and BGP hijacking.
12. Enterprise, data-center, ISP, and payment-infrastructure routing architectures.

## **Volume IV — Networking Engineering Progress**

**Overall progress**

# **37.50%**

9 completed

15 remaining

**Completed chapters**

1. Foundations and Intellectual Principles of Networking Engineering
2. Mathematical and Physical Foundations of Communication
3. Signals, Encoding, Bandwidth, and Transmission Media
4. OSI and TCP/IP Reference Models and Protocol Architecture
5. Ethernet, MAC, ARP, VLANs, Switching, and Bridging
6. IPv4, IPv6, Subnetting, CIDR, and Address Management
7. Routing, Forwarding, and Network Layer Engineering
8. TCP, UDP, QUIC, and Transport Layer Engineering
9. DNS, DHCP, ICMP, HTTP, TLS, and Application Protocols

   **Next chapter**

   10 / 24

   **Routing Protocols — OSPF, IS-IS, BGP, and Advanced Routing**