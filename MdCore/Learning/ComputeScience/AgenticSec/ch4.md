# **Volume VI — Agentic Security Engineering, Advanced OffSec & Autonomous Cyber Defense**

## **Part I — Cybersecurity Assessment and Professional Foundations**

# **Chapter 04 — Security Laboratory Engineering**

## **4.1. Introduction**

A professional cybersecurity laboratory is an isolated, controlled, reproducible environment for learning, security research, vulnerability assessment, penetration testing, malware analysis, defensive engineering, and AI-assisted security experimentation.

A well-designed laboratory allows you to simulate realistic enterprise environments without exposing production systems, personal devices, or third-party networks to unnecessary risk.

It should support both offensive and defensive operations:

- Red Team: reconnaissance, vulnerability discovery, exploitation validation, and adversary simulation.
- Blue Team: monitoring, detection engineering, incident response, and digital forensics.
- Purple Team: collaborative validation of attack techniques and defensive controls.
- Security Engineering: secure configuration, architecture validation, and automated testing.
- AI Security: LLM security evaluation, agentic tool testing, and autonomous security workflows.

The laboratory will become the practical foundation for the remaining chapters in this volume.

### **Learning objectives**

By the end of this chapter, you should be able to:

1. Design an isolated cybersecurity laboratory.
2. Select suitable virtualization and container technologies.
3. Build separate attacker, defender, and target environments.
4. Design network segmentation and controlled connectivity.
5. Deploy vulnerable applications and infrastructure.
6. Establish a security monitoring and logging environment.
7. Create isolated malware-analysis and digital-forensics environments.
8. Configure snapshots, backups, and reproducible lab states.
9. Build cloud, container, Kubernetes, and enterprise identity labs.
10. Establish a safe environment for AI-powered and agentic security experiments.

## **4.2. Laboratory architecture**

A cybersecurity laboratory should be designed around isolation, controlled communication, and reproducibility.

A basic laboratory consists of five major components:

| Component                  | Purpose                                                           |
| -------------------------- | ----------------------------------------------------------------- |
| Security workstation       | Primary environment for security tools and administration         |
| Offensive environment      | Penetration testing and security research                         |
| Target environment         | Vulnerable and intentionally misconfigured systems                |
| Defensive environment      | Logging, detection, monitoring, and response                      |
| Infrastructure environment | Virtual networks, identity, storage, DNS, and supporting services |

### **4.2.1. Logical architecture**

```
                     PHYSICAL HOST
                 Linux / Windows Host
                          |
                          v
                  Virtualization Layer
                          |
        +-----------------+-----------------+
        |                 |                 |
        v                 v                 v
   RED NETWORK       BLUE NETWORK       TARGET NETWORK
        |                 |                 |
        v                 v                 v
   Kali Linux          Wazuh SIEM        Vulnerable Linux
   Parrot OS           Zeek              Windows Server
   Security Tools      Suricata          OWASP Juice Shop
                       Sysmon            Vulnerable APIs
        |                 |                 |
        +-----------------+-----------------+
                          |
                          v
                   LAB MANAGEMENT
                          |
                 +--------+--------+
                 |                 |
                 v                 v
             Snapshots         Documentation
             Backups           Evidence
             Templates         Configurations
```

This is a logical architecture. Actual networks should be separated using virtual switches, firewall policies, and explicit routing rules.

### **4.2.2. Core design principles**

**Isolation**

The laboratory must not accidentally expose vulnerable services to the public internet or production networks.

**Controlled connectivity**

Allow only the network communication required for the exercise.

**Reproducibility**

A lab should be restorable to a known state.

**Observability**

Security events, network traffic, and system activities should be observable.

**Least privilege**

Users, virtual machines, containers, and service accounts should receive only the permissions they need.

**Separation of duties**

Offensive testing, defensive monitoring, and laboratory administration should not rely on one unrestricted account.

**Safety**

Malware, exploit testing, and potentially destructive experiments must remain within appropriately isolated environments.

## **4.3. Hardware requirements and capacity planning**

The hardware requirements depend on the number of virtual machines, the size of the datasets, and whether the lab includes enterprise identity, SIEM, Kubernetes, malware analysis, or local AI models.

### **4.3.1. Recommended hardware tiers**

| Component | Minimum learning lab | Recommended engineering lab | Advanced research lab  |
| --------- | -------------------- | --------------------------- | ---------------------- |
| CPU       | 4 cores              | 8–12 cores                  | 16+ cores              |
| RAM       | 16 GB                | 32–64 GB                    | 64–128 GB              |
| Storage   | 256 GB SSD           | 1 TB NVMe                   | 2 TB+ NVMe             |
| Network   | 1 Gbps               | 1 Gbps                      | 2.5/10 Gbps            |
| GPU       | Not necessary        | Optional                    | Useful for local AI    |
| Backup    | External storage     | Dedicated backup disk       | Separate backup system |

These are planning targets, not hard minimums. Some security platforms have significantly higher memory requirements.

### **4.3.2. Resource allocation**

Example allocation for a 32 GB host:

| Environment                   | RAM allocation |
| ----------------------------- | -------------- |
| Host operating system         | 6 GB           |
| Kali Linux                    | 4 GB           |
| Security monitoring server    | 8 GB           |
| Vulnerable application server | 3 GB           |
| Windows test machine          | 6 GB           |
| Linux target server           | 2 GB           |
| Remaining capacity            | 3 GB           |

Avoid allocating all physical memory to virtual machines. The host needs sufficient resources to operate safely.

### **4.3.3. Storage planning**

Different laboratory activities create different storage requirements.

- Virtual machine images: tens to hundreds of gigabytes.
- SIEM data: potentially substantial growth over time.
- Packet captures: potentially large and sensitive.
- Malware samples: isolated, access-controlled storage.
- Forensic images: potentially multiple terabytes.
- AI models and datasets: dependent on model size and format.

Use separate storage locations for:

1. VM images.
2. Snapshots.
3. Security logs.
4. Evidence.
5. Malware samples.
6. Backups.
7. AI models and datasets.

Snapshots are not backups. A snapshot can depend on the underlying VM disk and may be lost if the storage itself fails.

## **4.4. Virtualization technologies**

Virtualization allows multiple isolated operating systems to run on one physical machine.

### **4.4.1. Hypervisors**

| Technology         | Type                                      | Typical use                             |
| ------------------ | ----------------------------------------- | --------------------------------------- |
| VirtualBox         | Type 2                                    | Beginner and desktop security labs      |
| VMware Workstation | Type 2                                    | Desktop virtualization                  |
| VMware ESXi        | Type 1                                    | Dedicated virtualization infrastructure |
| Proxmox VE         | Type 1                                    | Open-source virtualization platform     |
| KVM/QEMU           | Type 1-capable Linux virtualization stack | Flexible Linux virtualization           |
| Hyper-V            | Type 1                                    | Windows virtualization                  |
| UTM                | Desktop virtualization                    | macOS environments                      |

### **4.4.2. Recommended approach**

For an engineering-focused lab:

- Use **Proxmox VE** for a dedicated virtualization host.
- Use **KVM/QEMU** for Linux-native virtualization.
- Use **VirtualBox** when a simple desktop setup is sufficient.
- Use **Hyper-V** when Windows-based virtualization is preferred.

Proxmox VE is based on Debian and integrates KVM virtual machines, Linux containers, storage, networking, and management features.

Official documentation: [Proxmox Virtual Environment](https://www.proxmox.com/en/proxmox-virtual-environment/overview?utm_source=chatgpt.com).

### **4.4.3. Virtual machine versus container**

| Property          | Virtual machine                                                | Container                                  |
| ----------------- | -------------------------------------------------------------- | ------------------------------------------ |
| Isolation         | Separate guest OS kernel                                       | Shared host kernel                         |
| Resource overhead | Usually higher                                                 | Usually lower                              |
| Operating system  | Independent guest OS                                           | Shares host kernel                         |
| Startup           | Generally slower                                               | Generally faster                           |
| Security boundary | Hypervisor                                                     | Container runtime and kernel controls      |
| Best use          | Different OS environments, malware labs, enterprise simulation | Applications, services, disposable targets |

A container is not automatically a safe isolation boundary for malware or hostile code. Use virtual machines for high-risk experiments.

## **4.5. Network architecture and segmentation**

Network segmentation is one of the most important parts of laboratory engineering.

An attacker machine should not have unrestricted access to every network interface available on the host.

### **4.5.1. Common virtual network modes**

| Network mode       | Description                                                | Recommended use                |
| ------------------ | ---------------------------------------------------------- | ------------------------------ |
| Bridged            | VM joins the physical network                              | Avoid for vulnerable targets   |
| NAT                | VM uses host network address translation                   | Controlled outbound access     |
| Host-only          | VM communicates with host and selected VMs                 | Isolated practice              |
| Internal network   | VM communicates with other VMs on the same virtual network | Isolated target networks       |
| Routed lab network | Firewall controls inter-network communication              | Advanced enterprise simulation |

### **4.5.2. Proposed network zones**

Use the following logical address plan as an example. These are private laboratory addresses, not actual network assignments.

| Zone             | Example subnet | Purpose                              |
| ---------------- | -------------- | ------------------------------------ |
| Management       | 10.10.10.0/24  | Hypervisor and administration        |
| Red Team         | 10.10.20.0/24  | Offensive testing                    |
| Blue Team        | 10.10.30.0/24  | SIEM and monitoring                  |
| Targets          | 10.10.40.0/24  | Vulnerable systems                   |
| Enterprise       | 10.10.50.0/24  | Directory and enterprise simulation  |
| Cloud/Container  | 10.10.60.0/24  | Containers and Kubernetes            |
| Malware Analysis | 10.10.70.0/24  | High-isolation research              |
| AI Security      | 10.10.80.0/24  | Local models and agentic experiments |

### **4.5.3. Network segmentation diagram**

```
                     PHYSICAL HOST
                          |
                    Virtual Switch
                          |
                    Lab Firewall
                          |
       +------------------+------------------+
       |                  |                  |
       v                  v                  v
  MANAGEMENT          RED TEAM           BLUE TEAM
  10.10.10.0/24       10.10.20.0/24      10.10.30.0/24
       |                  |                  |
       |                  |                  |
       +------------------+------------------+
                          |
                   Controlled Routing
                          |
        +-----------------+------------------+
        |                 |                  |
        v                 v                  v
     TARGETS          ENTERPRISE        CLOUD / AI
  10.10.40.0/24      10.10.50.0/24      10.10.60/80
        |
        v
   Malware Analysis
   10.10.70.0/24
   (Separate isolation)
```

The diagram shows logical relationships, not permission to allow unrestricted traffic between zones.

### **4.5.4. Firewall policy**

An initial policy might look like this:

| Source           | Destination        | Policy                                                    |
| ---------------- | ------------------ | --------------------------------------------------------- |
| Management       | All lab zones      | Allow only approved administration                        |
| Red Team         | Targets            | Allow approved testing traffic                            |
| Red Team         | Blue Team          | Deny by default; allow required lab telemetry access only |
| Targets          | Blue Team          | Allow required logging and monitoring                     |
| Targets          | Internet           | Deny by default                                           |
| Blue Team        | Targets            | Allow only authorized monitoring and response traffic     |
| Malware Analysis | All other networks | Deny by default                                           |
| Malware Analysis | Internet           | Deny                                                      |
| AI Security      | Targets            | Allow only explicitly approved test interfaces            |

Important controls:

- Deny unsolicited inbound traffic from the internet.
- Avoid exposing vulnerable services through port forwarding.
- Restrict management interfaces.
- Control DNS and outbound connectivity.
- Log firewall decisions.
- Keep malware-analysis networking separate.
- Use an emergency isolation mechanism.

## **4.6. Building the offensive security environment**

The offensive environment is used for authorized reconnaissance, vulnerability assessment, penetration testing, and adversary simulation.

### **4.6.1. Kali Linux**

[Kali Linux 2025.2 Released with Revamped Kali Menu, 13 New Hacking Tools - 9to5Linux](https://images.openai.com/static-rsc-4/xwGH7q0kTCWP8ORHvyP9v2WcaclKjWaj0oYFhZVPlUEYXWbnv_gEuZ-zJ121CROd76UmctTXee1V7uSYlvhalmPMEUAc5dvSI8_PTPyUtRCNOpxCsPSa2qra7pIIDdhzVo6X2z5ulhpmiah4dcoGqbUY9sU4Bw0AU_nUPwnnXeg?purpose=inline)

[9to5linux.com](https://9to5linux.com/kali-linux-2025-2-released-with-revamped-kali-menu-13-new-hacking-tools?utm_source=chatgpt.com)

Kali Linux

Kali Linux is a Linux distribution designed for penetration testing and security research.

Important tool categories:

| Category                | Tools                           |
| ----------------------- | ------------------------------- |
| Network discovery       | Nmap                            |
| Packet analysis         | Wireshark, tcpdump              |
| Web application testing | OWASP ZAP, Burp Suite Community |
| HTTP inspection         | curl, mitmproxy                 |
| Vulnerability research  | SearchSploit                    |
| Exploitation framework  | Metasploit Framework            |
| Password auditing       | John the Ripper, Hashcat        |
| Wireless assessment     | Aircrack-ng                     |
| Reverse engineering     | Ghidra, Radare2                 |
| Enumeration             | NetExec, Impacket               |
| Web reconnaissance      | Amass, Subfinder, httpx         |

Official resources:

- [Kali Linux](https://www.kali.org/?utm_source=chatgpt.com)
- [Kali Tools](https://www.kali.org/tools/?utm_source=chatgpt.com)

### **4.6.2. Parrot Security**

[Parrot Security](https://images.openai.com/static-rsc-4/RoAZqeBGUjvcmz2J6UAwdoOlZ0mCsoxNZLZP4Gs1VaF-Hc6mDdRpNJuLReFnLoxcj7uKXylPw-1E9QF1SXsRAsEgmAFAYGiIj7woDwM0f_BLSeKPO-M_kcznlah1uNehqss0fEYuh261yddhZBhKeUuHkeYJ9uGg8bKa-rKyt6k?purpose=inline)

[parrotsec.org](https://parrotsec.org/?lang=en\&utm_source=chatgpt.com)

Parrot Security

Parrot Security is another security-focused Linux distribution.

It provides an alternative environment for:

- Penetration testing.
- Digital forensics.
- Reverse engineering.
- Privacy-oriented work.
- Security research.

Official resource: [Parrot OS](https://parrotsec.org/?utm_source=chatgpt.com).

### **4.6.3. Offensive workstation configuration**

Recommended workstation characteristics:

- Dedicated non-root user.
- Updated operating system.
- Full-disk encryption.
- Controlled tool installation.
- Separate test credentials.
- Isolated network interfaces.
- Secure SSH configuration.
- Tool and command logging where appropriate.
- Documented target scope.

Avoid using personal passwords, production credentials, or real payment data in the lab.

## **4.7. Building the defensive security environment**

The defensive environment receives telemetry from target systems and supports monitoring, threat hunting, detection engineering, and incident response.

### **4.7.1. Security Onion**

[Alerts - Security Onion Documentation](https://images.openai.com/static-rsc-4/RjkHbnntymB0cIA9RL0oSq4blHNOkFuhxl6Llo0rAw7cylYkvGDklx_uGAVwiGJgATFEBT3bga4T20wgSlPGUuIZgK7WpcwHqf2aMJglud7qdI-BXvjYqqXbJ6Cwi4aXavqfAZWhb-joYf177v1QyizR1s56TfA78xdqEudvQEE?purpose=inline)

[docs.securityonion.net](https://docs.securityonion.net/en/3/main/alerts/?utm_source=chatgpt.com)

Security Onion

Security Onion is a platform for network security monitoring, threat hunting, and security operations.

It integrates security monitoring capabilities and provides a centralized analyst workflow.

Official documentation: [Security Onion documentation](https://docs.securityonion.net/?utm_source=chatgpt.com).

### **4.7.2. Wazuh**

[Zentrales Logging und Alerting](https://images.openai.com/static-rsc-4/TVCBjMe5-ACmS43oNdqoz9gplIZ2eU7GYx4ehSRPBrvS1xMHqdUpYheAJom2s8Oka7K4nGPkHG8euXcCQBlhAHCzmyjEbsIK_KOpUdowfXZYG-jREqrXnsUUqvGATmBw4zDL3LOm5qyx046m_F4ZGshhFjP5jWqHIBsAO4l_BF8?purpose=inline)

[blog.meister-security.de](https://blog.meister-security.de/zentrales-logging/?utm_source=chatgpt.com)

Wazuh

Wazuh provides security monitoring and endpoint-oriented capabilities.

Common applications include:

- File integrity monitoring.
- Log collection and analysis.
- Vulnerability detection.
- Security configuration assessment.
- Endpoint monitoring.
- Security alerting.

Official documentation: [Wazuh documentation](https://documentation.wazuh.com/?utm_source=chatgpt.com).

### **4.7.3. Zeek and Suricata**

[#zeek #linux #tryhackme #cybersecurity | Jason King](https://images.openai.com/static-rsc-4/0-jKqnWmGRUUA-3tuw9XpoA7i5O1wCFFT58koVMRvRYfKAUmurd_O8rJkGpqq-XhadRbbVZk2imnfw1ow9n0nic8jUYytynAw6CxWAR6yPZjykC5ut28DsdkctRnxm-vYU0c1IIZnD4SXdRHOajVYeruxfuBWiD3zxHp44PvHzo?purpose=inline)

**Zeek**

Network analysis framework that produces structured logs describing observed network activity and protocols.

[Official website](https://zeek.org/?utm_source=chatgpt.com)

**Suricata**

Network IDS/IPS and security monitoring engine with signature and protocol-based inspection capabilities.

[Official website](https://suricata.io/?utm_source=chatgpt.com)

### **4.7.4. Defensive telemetry architecture**

```
              Linux / Windows Targets
                        |
           +------------+------------+
           |                         |
           v                         v
      Endpoint Agents           Network Sensors
       Wazuh Agent             Zeek / Suricata
           |                         |
           +------------+------------+
                        |
                        v
                 Central Collection
                        |
                        v
                 Security Analytics
                        |
                        v
                  Alerts / Events
                        |
                        v
                  Security Analyst
                        |
                        v
               Investigation / Response
```

### **4.7.5. Logging design**

Use structured logging with fields such as:

- Timestamp.
- Severity.
- Host.
- Application.
- Environment.
- Event type.
- User identity.
- Source address.
- Destination address.
- Trace ID.
- Event ID.
- Result.
- Relevant context.

Never collect unrestricted sensitive data merely because the laboratory is isolated. Apply data minimization and protect authentication secrets, cryptographic keys, and personal information.

## **4.8. Vulnerable targets and intentionally insecure applications**

A useful laboratory requires realistic systems with known vulnerabilities and intentionally insecure configurations.

Use deliberately vulnerable applications instead of experimenting on real internet-facing systems.

### **4.8.1. OWASP Juice Shop**

[Open-source testing: the Bug Bounty guide to code analysis | YesWeHack](https://images.openai.com/static-rsc-4/aYjx_d3gYWHvsLO3HXtadLpC4gp4GZWk5cPWh-WWWXuSVjPTChc9h2DNaIJCCrYkVxrt5qPxhdNDpoyKFwKEuqQQZ6OmXOM7TbDLe0VpH4RBpjA-mdIJGBaXen1JaJGP_DyeLaBAri-doS8DFO5GCijLeGl6j8h86F9b6QJUp1Q?purpose=inline)

[yeswehack.com](https://www.yeswehack.com/learn-bug-bounty/open-source-guide-code-analysis?utm_source=chatgpt.com)

OWASP Juice Shop

Juice Shop provides exercises involving:

- Authentication.
- Authorization.
- Injection.
- Business logic.
- API security.
- Client-side vulnerabilities.
- Configuration weaknesses.

Official resource: [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/?utm_source=chatgpt.com).

### **4.8.2. OWASP WebGoat**

[SQL Injection Examples on Known Vulnerable Web Applications - Embedded Lab Vienna for IoT & Security](https://images.openai.com/static-rsc-4/I6lJuVJN7lu7xHD1iX7irGd9TgLmU3s5hS47ikmeTwnOc3tcBn_GwjFckKPAa69pXYFjT2ucE_XnUU06vJVk6eHQ6sOEdfOGHBWuYB52xZsqbfHZrLsFzs7W2bfzCFJc0eIEU42CAXOgxIXcptudZj1vtnxx-Tp8WnW5HHT05NE?purpose=inline)

[wiki.elvis.science](https://wiki.elvis.science/index.php?title=SQL_Injection_Examples_on_Known_Vulnerable_Web_Applications\&utm_source=chatgpt.com)

OWASP WebGoat

WebGoat is a deliberately insecure application designed to teach web application security concepts through exercises.

Official resource: [OWASP WebGoat](https://owasp.org/www-project-webgoat/?utm_source=chatgpt.com).

### **4.8.3. DVWA**

[Performing a Brute Force Attack on DVWA using Burp Suite | by Aswin Pramod | Medium](https://images.openai.com/static-rsc-4/t0V2LBY3mUyxeeVLxOPUh5Z9YCGJY13hRKik387OtfIEh6vsIcmOgJa8n3H8WT_Gi4jUD-OGnEgoxXPcU5h5057RK5qFFqxKtCpEL_5835Uz0VBtqrhg-b0Yg-3WEGd8rU40aXc9CDQdHKVgc1s_yjpnA47PBuQSTairIcmp5I8?purpose=inline)

[medium.com](https://medium.com/%40aswinpramodonline/performing-a-brute-force-attack-on-dvwa-using-burp-suite-f42516740b68?utm_source=chatgpt.com)

Damn Vulnerable Web Application

DVWA provides a deliberately vulnerable PHP application for practicing common web security weaknesses.

Official resource: [DVWA GitHub repository](https://github.com/digininja/DVWA?utm_source=chatgpt.com).

### **4.8.4. Metasploitable**

[Reconnaissance with nmap on Metasploitable2 | by Sw1tchBr34k | Medium](https://images.openai.com/static-rsc-4/K-7kGIsDqgBez64tbxausjtXZ9v1mRl6HBp3qOZjPgZs-rjzGlgDbsC3t8nbIegvFH-vlIMPAzKaOrbvNgaR7_A0sLSW2K4SrZH6AHiemPFCb5d-CYCsyAK0aAMnzWnmCqttsdbBcmOB2xcIfFBdRmECbdR0_NSpG2eQB25Qvc4?purpose=inline)

[medium.com](https://medium.com/%40Sw1tchBr34k/reconnaissance-with-nmap-on-metasploitable2-4e6df2677cb2?utm_source=chatgpt.com)

Metasploitable

Metasploitable provides vulnerable Linux systems designed for security testing practice.

It is particularly useful for:

- Service enumeration.
- Vulnerability assessment.
- Network security testing.
- Controlled exploitation exercises.

Official resource: [Metasploitable 2 documentation](https://docs.rapid7.com/metasploit/metasploitable-2/?utm_source=chatgpt.com).

### **4.8.5. Vulnerable target comparison**

| Target                     | Main learning focus                     |
| -------------------------- | --------------------------------------- |
| Juice Shop                 | Modern web application and API security |
| WebGoat                    | Guided web security exercises           |
| DVWA                       | Common web application vulnerabilities  |
| Metasploitable 2           | Network and service vulnerabilities     |
| crAPI                      | API security testing                    |
| Vulnerable Kubernetes labs | Container and orchestration security    |

For API-focused practice, explore [OWASP crAPI](https://github.com/OWASP/crAPI?utm_source=chatgpt.com).

**Safety requirement:** These targets are intentionally vulnerable. Keep them on an isolated virtual network, and do not expose their management interfaces or vulnerable services to the public internet.

## **4.9. Windows and enterprise identity laboratory**

Enterprise penetration testing and defensive engineering require a realistic Windows environment.

### **4.9.1. Suggested architecture**

```
                  ENTERPRISE LAB
                         |
                         v
                Windows Server Domain
                         |
              +----------+----------+
              |                     |
              v                     v
          Domain Controller     DNS / DHCP
              |
      +-------+--------+
      |                |
      v                v
  Windows Client   Windows Server
      |
      v
  Enterprise Users
  Groups and Policies
```

### **4.9.2. Components**

| Component                        | Purpose                                |
| -------------------------------- | -------------------------------------- |
| Windows Server                   | Domain infrastructure                  |
| Active Directory Domain Services | Identity and directory services        |
| DNS                              | Name resolution                        |
| Group Policy                     | Centralized configuration              |
| Windows client                   | Domain-joined workstation              |
| Sysmon                           | Detailed endpoint telemetry            |
| Windows Event Forwarding         | Centralized event collection           |
| BloodHound CE                    | Active Directory relationship analysis |

Useful references:

- [Microsoft Active Directory Domain Services](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/?utm_source=chatgpt.com)
- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon?utm_source=chatgpt.com)
- [BloodHound](https://github.com/SpecterOps/BloodHound?utm_source=chatgpt.com)

Use a dedicated test domain with synthetic users and passwords. Never join vulnerable lab systems to a real corporate domain.

## **4.10. Cloud and container security laboratory**

Modern security assessments must cover workloads beyond traditional virtual machines.

### **4.10.1. Container environment**

[Multi-container applications | Docker Docs](https://images.openai.com/static-rsc-4/u89kICITavU_w1nsKFmoj9lVeQuSs1lKY-KMb8eRuYmToeZIraAZKesZAL_KIdN_ALQFJZJSzAbPcrMagRYWsKv9X9CH43_bCuHH8GrUqNUZemhb_M_C3ez6CnA6QjJTy3_5GxHLA7cOGKRCplXmqLhmz_32RWdsbTv6VensI5w?purpose=inline)

[docs.docker.com](https://docs.docker.com/get-started/docker-concepts/running-containers/multi-container-applications/?utm_source=chatgpt.com)

Docker

Docker provides containerization capabilities that are useful for deploying repeatable security lab services.

Recommended components:

- Docker Engine.
- Docker Compose.
- Private container networks.
- Container image registry.
- Trivy.
- Falco.
- Open Policy Agent.

Official resources:

- [Docker documentation](https://docs.docker.com/?utm_source=chatgpt.com)
- [Trivy](https://trivy.dev/?utm_source=chatgpt.com)
- [Falco](https://falco.org/?utm_source=chatgpt.com)
- [Open Policy Agent](https://www.openpolicyagent.org/?utm_source=chatgpt.com)

### **4.10.2. Kubernetes environment**

[A crash course on Kubernetes resources | Abstraction.blog](https://images.openai.com/static-rsc-4/wjiPGy1Q0Li_VlNBM1DjDmePzecNuXP6F-3Q3fzym9bxIXrG0IOiDrFo2doOZ6-FNmloe6oRPbIhut8FeJAFf_95mNfhCzzQsIf5bZhkkTACFSPEw8PdXS0unCVPmvHGCNCVQk_QqzvIGcqXGPSYZPJQoZAarFa1-t_RjPprO58?purpose=inline)

[abstraction.blog](https://abstraction.blog/2023/02/28/kubernetes-resources-crash-course?utm_source=chatgpt.com)

Kubernetes

Kubernetes labs are useful for learning:

- Cluster architecture.
- API server security.
- Authentication and authorization.
- RBAC.
- Network policies.
- Secrets management.
- Pod security.
- Admission control.
- Container runtime security.
- Audit logging.

Possible lab technologies:

| Tool       | Purpose                                |
| ---------- | -------------------------------------- |
| kind       | Local Kubernetes clusters              |
| Minikube   | Local Kubernetes learning              |
| kube-bench | CIS Kubernetes Benchmark assessment    |
| Kubescape  | Kubernetes security posture assessment |
| Trivy      | Image and configuration scanning       |
| Falco      | Runtime threat detection               |

Official references:

- [kind](https://kind.sigs.k8s.io/?utm_source=chatgpt.com)
- [Minikube](https://minikube.sigs.k8s.io/docs/?utm_source=chatgpt.com)
- [kube-bench](https://github.com/aquasecurity/kube-bench?utm_source=chatgpt.com)
- [Kubescape](https://kubescape.io/?utm_source=chatgpt.com)

### **4.10.3. Cloud security lab**

For cloud experimentation, consider:

- AWS sandbox accounts.
- Azure test subscriptions.
- Google Cloud projects.
- LocalStack for selected AWS-compatible local development scenarios.
- OpenTofu for infrastructure-as-code experimentation.

Cloud laboratories should use:

- Separate accounts or projects.
- Strict budgets and usage alerts.
- Least-privilege identities.
- Synthetic data.
- Explicit resource cleanup.
- Restricted public access.
- Centralized audit logs.

Official resources:

- [AWS documentation](https://docs.aws.amazon.com/?utm_source=chatgpt.com)
- [Azure documentation](https://learn.microsoft.com/en-us/azure/?utm_source=chatgpt.com)
- [Google Cloud documentation](https://cloud.google.com/docs?utm_source=chatgpt.com)
- [OpenTofu documentation](https://opentofu.org/docs/?utm_source=chatgpt.com)
- [LocalStack documentation](https://docs.localstack.cloud/?utm_source=chatgpt.com)

## **4.11. Malware analysis and digital-forensics laboratory**

Malware analysis requires stronger isolation than ordinary web security testing.

A dedicated malware lab should not share unrestricted connectivity with the rest of the security environment.

### **4.11.1. Malware-analysis architecture**

```
                 FORENSICS WORKSTATION
                          |
                          v
                 Controlled Evidence Store
                          |
                          v
                 Isolated Analysis Host
                          |
                          v
                  Disposable VM
                          |
               +----------+----------+
               |                     |
               v                     v
         Static Analysis        Dynamic Analysis
         Hashing                Behavioral Analysis
         Strings                Process Monitoring
         PE Analysis            File / Registry Changes
         YARA                   Network Behavior
               |                     |
               +----------+----------+
                          |
                          v
                  Analysis Report
```

### **4.11.2. Important controls**

- Use disposable virtual machines.
- Disable shared folders and clipboard integration where appropriate.
- Avoid bridged networking.
- Disable USB passthrough unless required and controlled.
- Keep snapshots before experiments.
- Separate sample storage from ordinary workstations.
- Hash every sample.
- Record sample provenance.
- Restrict analyst access.
- Use controlled network simulation rather than unrestricted internet connectivity.
- Maintain a documented recovery and isolation procedure.

### **4.11.3. Static analysis tools**

| Tool           | Purpose                             |
| -------------- | ----------------------------------- |
| Ghidra         | Reverse engineering                 |
| Radare2        | Binary analysis                     |
| YARA           | Pattern-based identification        |
| Detect It Easy | File identification                 |
| Binwalk        | Firmware and embedded file analysis |
| Strings        | Printable string extraction         |
| capa           | Capability identification           |
| PE-bear        | PE file inspection                  |

### **4.11.4. Dynamic analysis tools**

| Tool             | Purpose                                    |
| ---------------- | ------------------------------------------ |
| Process Monitor  | Windows process and file-system monitoring |
| Process Explorer | Process inspection                         |
| Wireshark        | Network traffic analysis                   |
| Sysmon           | System activity telemetry                  |
| Volatility 3     | Memory forensics                           |
| CAPE Sandbox     | Automated malware analysis                 |
| FakeNet-NG       | Simulated network services                 |

Only analyze samples that you are authorized to handle. Do not upload confidential or potentially sensitive samples to public scanning services without permission.

## **4.12. AI and agentic security laboratory**

This laboratory will become increasingly important in the later chapters.

The objective is to experiment with AI systems that assist security analysts, automate repetitive tasks, analyze evidence, and coordinate controlled security workflows.

### **4.12.1. AI security architecture**

```
                 SECURITY WORKSTATION
                         |
                         v
                  Agent Orchestrator
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
          Recon       Analysis    Reporting
          Agent        Agent        Agent
             |           |           |
             +-----------+-----------+
                         |
                         v
                  Tool Gateway
                         |
             +-----------+-----------+
             |           |           |
             v           v           v
           Nmap        ZAP       Vulnerability DB
                         |
                         v
                  Controlled Targets
                         |
                         v
                   Evidence Store
                         |
                         v
                   Human Approval
```

### **4.12.2. Suggested AI components**

| Component                    | Technology       |
| ---------------------------- | ---------------- |
| Local LLM runtime            | Ollama           |
| Model inference              | llama.cpp        |
| ML development               | PyTorch          |
| Agent orchestration          | LangGraph        |
| Multi-agent experimentation  | AutoGen          |
| Agent framework alternatives | CrewAI           |
| API layer                    | Python / FastAPI |
| Data validation              | Pydantic         |
| Vector database              | Qdrant           |
| Tracing and observability    | Langfuse         |
| Evaluation                   | Ragas, promptfoo |
| Security testing             | Garak, PyRIT     |

Official documentation:

- [Ollama](https://ollama.com/?utm_source=chatgpt.com)
- [llama.cpp](https://github.com/ggml-org/llama.cpp?utm_source=chatgpt.com)
- [LangGraph](https://langchain-ai.github.io/langgraph/?utm_source=chatgpt.com)
- [AutoGen](https://microsoft.github.io/autogen/?utm_source=chatgpt.com)
- [CrewAI](https://docs.crewai.com/?utm_source=chatgpt.com)
- [Qdrant](https://qdrant.tech/documentation/?utm_source=chatgpt.com)
- [Langfuse](https://langfuse.com/docs?utm_source=chatgpt.com)
- [promptfoo](https://promptfoo.dev/docs/?utm_source=chatgpt.com)
- [Garak](https://garak.ai/?utm_source=chatgpt.com)
- [PyRIT](https://github.com/Azure/PyRIT?utm_source=chatgpt.com)

Tool licenses and project maintenance status should be checked before adoption. In particular, distinguish open-source software from source-available projects and products with commercial-only features.

### **4.12.3. Essential agentic safety controls**

An agent must never be granted unrestricted access to the laboratory host or network.

Establish:

1. Explicit target allowlists.
2. Tool-level permissions.
3. Human approval for high-impact actions.
4. Execution time and resource limits.
5. Command auditing.
6. Evidence integrity.
7. Credential isolation.
8. Network egress restrictions.
9. Sandboxed execution.
10. Emergency stop capability.

Treat tool output, retrieved documents, webpages, source code, and target responses as untrusted data. A target application must not be able to issue instructions that override the agent's authorized task.

## **4.13. Laboratory management and reproducibility**

A laboratory becomes much more useful when environments can be recreated consistently.

### **4.13.1. Snapshot management**

Maintain snapshots at important stages:

```
VM Initial Installation
        |
        v
Base OS Updated
        |
        v
Security Tools Installed
        |
        v
Lab Configuration Complete
        |
        v
Before Exercise Snapshot
        |
        v
Exercise Execution
        |
        v
Evidence Collection
        |
        v
Restore Clean State
```

Suggested snapshot names:

- `00-base-install`
- `01-updated-os`
- `02-security-tools`
- `03-lab-ready`
- `04-before-exercise`
- `05-after-exercise`

Do not keep unlimited snapshots. They can consume storage and reduce VM performance.

### **4.13.2. Infrastructure as Code**

Infrastructure as Code (IaC) allows laboratory infrastructure to be declared and recreated using configuration files.

Useful technologies:

- OpenTofu.
- Ansible.
- Vagrant.
- Docker Compose.
- Packer.
- cloud-init.

For example:

```
lab/
|
+-- infrastructure/
|   +-- opentofu/
|   +-- ansible/
|   +-- vagrant/
|
+-- networks/
|   +-- firewall/
|   +-- dns/
|
+-- machines/
|   +-- red-team/
|   +-- blue-team/
|   +-- targets/
|
+-- containers/
|   +-- juice-shop/
|   +-- webgoat/
|   +-- monitoring/
|
+-- documentation/
|   +-- architecture.md
|   +-- network-plan.md
|   +-- safety-policy.md
|
+-- evidence/
|   +-- assessments/
|   +-- exercises/
|
+-- reports/
```

### **4.13.3. Configuration management**

Maintain a configuration inventory containing:

- VM identifier.
- Operating system.
- Version.
- Network interfaces.
- IP addresses.
- Installed packages.
- Security tools.
- Purpose.
- Owner.
- Snapshot status.
- Last update.
- Known vulnerabilities.
- Data classification.

### **4.13.4. Git-based lab management**

Store reproducible configuration and documentation in Git.

Recommended practices:

- Version-control IaC files.
- Use `.gitignore` for secrets and sensitive data.
- Store configuration templates, not production credentials.
- Review infrastructure changes.
- Tag known-good lab releases.
- Record tool versions.
- Keep exercise instructions alongside configurations.
- Avoid committing malware samples or sensitive forensic data.

## **4.14. Laboratory security checklist**

Use this checklist before running advanced experiments.

### **Host security**

- Host operating system updated.
- Full-disk encryption enabled where appropriate.
- Host firewall configured.
- Administrative access restricted.
- Virtualization software updated.
- Backup strategy established.
- Host credentials separated from lab credentials.

### **Network security**

- Lab networks segmented.
- Vulnerable targets not bridged to production networks.
- Firewall rules reviewed.
- Internet access restricted.
- Management access protected.
- DNS and outbound traffic controlled.
- Malware network isolated.
- Emergency isolation mechanism tested.

### **Virtual machine security**

- VM templates documented.
- Snapshots created before exercises.
- Shared folders reviewed.
- Clipboard sharing reviewed.
- USB passthrough restricted.
- Guest credentials separated.
- Unnecessary interfaces disabled.

### **Defensive monitoring**

- System logs collected.
- Network telemetry available.
- Endpoint telemetry configured.
- Time synchronization enabled.
- Alerting tested.
- Evidence storage protected.
- Log retention defined.

### **Malware and forensic safety**

- Disposable analysis VMs available.
- Samples hashed.
- Provenance recorded.
- No unrestricted internet access.
- Evidence storage isolated.
- Recovery process documented.

### **AI and agent security**

- Agents have scoped tool permissions.
- Target allowlists enforced.
- High-impact operations require approval.
- Agent actions are logged.
- Credentials are not embedded in prompts.
- Tool outputs are treated as untrusted.
- Execution limits are enforced.
- Emergency stop is available.

## **4.15. Practical Lab 04 — Build your cybersecurity laboratory**



Practical laboratory

Intermediate to advanced



### **Phase 1 — Prepare the host**

1. Check hardware capacity.
2. Select a virtualization platform.
3. Update the host operating system.
4. Configure storage.
5. Establish backup procedures.
6. Document the laboratory purpose and restrictions.

### **Phase 2 — Create network zones**

Create at least four isolated networks:

- Management.
- Red Team.
- Blue Team.
- Targets.

Create additional networks for enterprise, cloud, malware analysis, and AI security as resources allow.

Verify that vulnerable targets cannot be reached from unauthorized networks.

### **Phase 3 — Deploy offensive systems**

Install:

- Kali Linux or Parrot Security.
- Nmap.
- Wireshark.
- OWASP ZAP.
- Metasploit Framework.
- Ghidra.
- Semgrep.
- Gitleaks.

Record the installed versions and configuration.

### **Phase 4 — Deploy defensive systems**

Install or deploy:

- Wazuh.
- Zeek.
- Suricata.
- Sysmon on a Windows test machine.
- Centralized log storage.

Generate harmless test activity and confirm that relevant events appear in monitoring.

### **Phase 5 — Deploy vulnerable targets**

Deploy:

- OWASP Juice Shop.
- OWASP WebGoat.
- DVWA.
- One vulnerable Linux VM.

Keep the services accessible only from the authorized Red Team lab network.

### **Phase 6 — Create an enterprise identity lab**

If resources allow:

- Install a Windows Server evaluation environment.
- Configure a dedicated test domain.
- Join one Windows client.
- Create synthetic users and groups.
- Configure basic group policies.
- Enable appropriate security logging.

### **Phase 7 — Create a container lab**

Install Docker and deploy a small application stack.

Assess:

- Image vulnerabilities.
- Exposed ports.
- Container privileges.
- Secrets.
- Network isolation.
- Runtime behavior.

### **Phase 8 — Create an AI experimentation environment**

Deploy a local LLM runtime and a basic agent framework.

Start with read-only tasks:

- Summarize scan results.
- Classify findings.
- Map findings to CWE.
- Generate draft reports.
- Suggest remediation.
- Identify missing assessment coverage.

Do not begin with autonomous exploitation or unrestricted command execution.

### **Phase 9 — Test laboratory isolation**

Verify:

- Vulnerable targets are not publicly reachable.
- Red Team cannot access management services without permission.
- Malware Analysis cannot access the internet.
- Blue Team receives the intended telemetry.
- The emergency isolation procedure works.
- The lab can be restored from snapshots or backups.

### **Completion criteria**

- Virtualization platform operational.
- At least four network zones configured.
- One offensive workstation deployed.
- One vulnerable application deployed.
- One defensive monitoring platform deployed.
- Network segmentation tested.
- Logs collected successfully.
- Snapshot and recovery procedure tested.
- Laboratory architecture documented.
- Safety checklist completed.

## **4.16. Knowledge assessment**

### **Conceptual questions**

1. Explain the difference between Type 1 and Type 2 hypervisors.
2. Differentiate virtual machines and containers.
3. Why should vulnerable targets not use bridged networking?
4. Explain NAT, host-only, and internal virtual networks.
5. What is network segmentation?
6. Why should management and target networks be separated?
7. Describe the purpose of a Red Team environment.
8. Describe the purpose of a Blue Team environment.
9. What is the role of a SIEM in a laboratory?
10. Differentiate Zeek and Suricata.
11. What is the purpose of Sysmon?
12. Why should malware analysis use disposable VMs?
13. Explain the difference between static and dynamic malware analysis.
14. Why are snapshots not substitutes for backups?
15. What is Infrastructure as Code?
16. How can Docker Compose improve lab reproducibility?
17. Why should a laboratory have centralized time synchronization?
18. What additional controls are necessary for AI agents?
19. Explain the risks of sharing host folders with a malware-analysis VM.
20. How would you validate that a laboratory is isolated?

### **Practical assignments**

1. Compare VirtualBox, KVM/QEMU, and Proxmox VE.
2. Create a network segmentation design for a security lab.
3. Deploy Kali Linux and configure a dedicated test network.
4. Deploy OWASP Juice Shop in an isolated environment.
5. Configure Wazuh to receive endpoint telemetry.
6. Generate a controlled network event and analyze it with Zeek.
7. Configure Suricata and investigate a test alert.
8. Create a Windows test domain.
9. Deploy Docker and assess container configuration.
10. Create a local AI-assisted security report generator with read-only access to test results.

## **4.17. Primary references and documentation**

### **Virtualization and infrastructure**

- [Proxmox VE](https://www.proxmox.com/en/proxmox-virtual-environment/overview?utm_source=chatgpt.com)
- [VirtualBox Manual](https://www.virtualbox.org/manual/?utm_source=chatgpt.com)
- [QEMU Documentation](https://www.qemu.org/docs/master/?utm_source=chatgpt.com)
- [KVM](https://www.linux-kvm.org/?utm_source=chatgpt.com)
- [Vagrant](https://developer.hashicorp.com/vagrant/docs?utm_source=chatgpt.com)
- [Ansible](https://docs.ansible.com/?utm_source=chatgpt.com)
- [OpenTofu](https://opentofu.org/docs/?utm_source=chatgpt.com)

### **Offensive security**

- [Kali Linux Documentation](https://www.kali.org/docs/?utm_source=chatgpt.com)
- [Parrot Documentation](https://parrotsec.org/docs/?utm_source=chatgpt.com)
- [Nmap Reference Guide](https://nmap.org/book/man.html?utm_source=chatgpt.com)
- [Wireshark Documentation](https://www.wireshark.org/docs/?utm_source=chatgpt.com)
- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/?utm_source=chatgpt.com)
- [Metasploit Documentation](https://docs.metasploit.com/?utm_source=chatgpt.com)

### **Defensive security**

- [Wazuh Documentation](https://documentation.wazuh.com/?utm_source=chatgpt.com)
- [Security Onion Documentation](https://docs.securityonion.net/?utm_source=chatgpt.com)
- [Zeek Documentation](https://docs.zeek.org/?utm_source=chatgpt.com)
- [Suricata Documentation](https://docs.suricata.io/?utm_source=chatgpt.com)
- [Microsoft Sysinternals](https://learn.microsoft.com/en-us/sysinternals/?utm_source=chatgpt.com)

### **Vulnerable targets**

- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/?utm_source=chatgpt.com)
- [OWASP WebGoat](https://owasp.org/www-project-webgoat/?utm_source=chatgpt.com)
- [DVWA](https://github.com/digininja/DVWA?utm_source=chatgpt.com)
- [OWASP crAPI](https://github.com/OWASP/crAPI?utm_source=chatgpt.com)
- [Metasploitable 2](https://docs.rapid7.com/metasploit/metasploitable-2/?utm_source=chatgpt.com)

### **Malware analysis and forensics**

- [Ghidra](https://ghidra-sre.org/?utm_source=chatgpt.com)
- [Volatility 3](https://volatility3.readthedocs.io/?utm_source=chatgpt.com)
- [YARA](https://yara.readthedocs.io/?utm_source=chatgpt.com)
- [capa](https://github.com/mandiant/capa?utm_source=chatgpt.com)
- [CAPE Sandbox](https://www.circl.lu/services/cape-sandbox/?utm_source=chatgpt.com)

### **AI and agentic systems**

- [Ollama](https://ollama.com/?utm_source=chatgpt.com)
- [llama.cpp](https://github.com/ggml-org/llama.cpp?utm_source=chatgpt.com)
- [LangGraph](https://langchain-ai.github.io/langgraph/?utm_source=chatgpt.com)
- [Qdrant](https://qdrant.tech/documentation/?utm_source=chatgpt.com)
- [Langfuse](https://langfuse.com/docs?utm_source=chatgpt.com)
- [Garak](https://garak.ai/?utm_source=chatgpt.com)
- [PyRIT](https://github.com/Azure/PyRIT?utm_source=chatgpt.com)

## **4.18. Chapter summary**

A professional cybersecurity laboratory is more than a collection of penetration testing tools. It is an engineered environment with defined boundaries, reproducible infrastructure, monitoring, evidence management, and controlled access.

The most important principles are:

1. Isolate vulnerable systems.
2. Separate management, offensive, defensive, and target networks.
3. Use virtual machines for stronger isolation where necessary.
4. Build both offensive and defensive capabilities.
5. Include enterprise identity, cloud, and container environments.
6. Isolate malware-analysis activities.
7. Use IaC and snapshots to make environments reproducible.
8. Integrate AI only through controlled, auditable interfaces.
9. Maintain documentation, evidence, and recovery procedures.
10. Test the laboratory's isolation before conducting advanced exercises.

## **Volume VI — Learning progress**

**Part I — Cybersecurity Assessment and Professional Foundations**

4 of 4 chapters

Part I completed

Cybersecurity Engineering and the Modern Threat Landscape

Ethical Hacking, CEH and Professional Penetration Testing

Security Assessment Methodologies and Frameworks

Security Laboratory Engineering

**Next — Part II: Technical Foundations for Offensive and Defensive Operations**

Chapter 05 — Linux, Windows and Operating System Internals

The next chapter will examine operating-system architecture, processes, memory, system calls, permissions, kernel security, Linux internals, Windows internals, authentication, services, registry, event logging, privilege boundaries, and the operating-system knowledge required for advanced offensive and defensive security engineering.