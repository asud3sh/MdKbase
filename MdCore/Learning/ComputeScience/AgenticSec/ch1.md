# **Part I — Cybersecurity Assessment and Professional Foundations**

# **Chapter 01 — Cybersecurity Engineering and the Modern Threat Landscape**

Volume VI · Agentic Security Engineering, Advanced OffSec & Autonomous Cyber Defense

**Chapter objectives**

Establish a comprehensive understanding of modern cybersecurity, its engineering principles, threat ecosystems, attack surfaces, adversarial behavior, security frameworks and the relationship between offensive and defensive security.

This chapter establishes the conceptual foundation for everything that follows: penetration testing, CEH, Red Team operations, Blue Team engineering, threat intelligence, AI-driven security and autonomous security agents.

## **1.1 Introduction to Cybersecurity**

Cybersecurity is the discipline of protecting digital systems, infrastructure, applications, networks, identities and information against unauthorized access, disruption, manipulation, destruction and disclosure.

It encompasses technologies, processes, policies, architectures and human practices designed to preserve the security and reliability of digital environments.

Modern cybersecurity is not limited to preventing attacks. It also involves:

- Understanding threats and adversarial behavior.
- Identifying weaknesses before attackers exploit them.
- Reducing the probability and impact of security incidents.
- Detecting malicious activity.
- Responding to and recovering from incidents.
- Validating security controls.
- Continuously improving security posture.

### **1.1.1 Cybersecurity as an Engineering Discipline**

Cybersecurity engineering applies systematic engineering principles to the design, implementation, operation and maintenance of secure systems.

A secure system should be designed with security considerations from the beginning rather than relying exclusively on security controls added after deployment.

The engineering lifecycle:

```
       REQUIREMENTS AND BUSINESS OBJECTIVES
                       |
                       v
                THREAT MODELING
                       |
                       v
                SECURE ARCHITECTURE
                       |
                       v
                 IMPLEMENTATION
                       |
                       v
              SECURITY VERIFICATION
                       |
                       v
                 DEPLOYMENT
                       |
                       v
              CONTINUOUS MONITORING
                       |
                       v
              INCIDENT RESPONSE
                       |
                       v
              CONTINUOUS IMPROVEMENT
                       |
                       +-----------> Requirements
```

Cybersecurity engineering spans several interconnected disciplines:

| Discipline              | Primary responsibility                           |
| ----------------------- | ------------------------------------------------ |
| Security architecture   | Design secure systems and boundaries             |
| Application security    | Protect applications and APIs                    |
| Network security        | Protect network communication and infrastructure |
| Infrastructure security | Secure operating systems and platforms           |
| Identity security       | Manage authentication and authorization          |
| Cloud security          | Protect cloud infrastructure and workloads       |
| Offensive security      | Discover and validate security weaknesses        |
| Defensive security      | Detect, prevent and respond to threats           |
| Security operations     | Maintain continuous security                     |
| Security governance     | Establish accountability and compliance          |
| AI security             | Protect AI models, applications and agents       |

### **1.1.2 Cybersecurity Versus Information Security**

These terms are related but have different scopes.

**Information security (InfoSec)** protects information regardless of its format or storage medium.

**Cybersecurity** primarily focuses on protecting digital systems, networks, applications, electronic information and interconnected infrastructure.

Information security includes physical documents, paper records, organizational processes and digital information.

Cybersecurity is therefore an important component of broader information security.

## **1.2 Fundamental Security Principles**

### **1.2.1 CIA Triad**

The CIA Triad represents three foundational information security objectives.

```
                    CONFIDENTIALITY
                         /\
                        /  \
                       /    \
                      /      \
                     /        \
                    /__________\
             INTEGRITY        AVAILABILITY
```

**Confidentiality**

Ensures information is accessible only to authorized individuals, systems and processes.

Examples:

- Encryption.
- Access controls.
- Authentication.
- Data classification.
- Information leakage prevention.

**Integrity**

Ensures information remains accurate, complete and protected against unauthorized modification.

Examples:

- Cryptographic hashes.
- Digital signatures.
- Database constraints.
- File integrity monitoring.
- Audit trails.

**Availability**

Ensures systems and information remain accessible when required by authorized users.

Examples:

- Redundancy.
- Backups.
- Disaster recovery.
- Load balancing.
- DDoS protection.
- Fault-tolerant architecture.

| Security objective | Security failure          | Example                     |
| ------------------ | ------------------------- | --------------------------- |
| Confidentiality    | Unauthorized disclosure   | Customer records exposed    |
| Integrity          | Unauthorized modification | Transaction amount altered  |
| Availability       | Service disruption        | Payment gateway unavailable |

### **1.2.2 Extended Security Properties**

Modern cybersecurity also considers:

- **Authenticity:** Verifying that identities, messages and data are genuine.
- **Accountability:** Associating actions with responsible identities.
- **Non-repudiation:** Providing evidence that an action or transaction occurred and cannot reasonably be denied.
- **Privacy:** Protecting personal information and controlling its use.
- **Resilience:** Maintaining or restoring essential operations during disruption.
- **Traceability:** Reconstructing events and actions through reliable records.

### **1.2.3 AAA Security Model**

AAA stands for:

1. Authentication — Who are you?
2. Authorization — What are you allowed to do?
3. Accounting — What did you do?

```
              USER / SYSTEM
                    |
                    v
              AUTHENTICATION
                    |
              Identity Verified?
                    |
                    v
               AUTHORIZATION
                    |
             Permission Granted?
                    |
                    v
                EXECUTION
                    |
                    v
                ACCOUNTING
                    |
                    v
              AUDIT AND LOGGING
```

AAA is fundamental to enterprise identity management, network access control, operating systems and application security.

### **1.2.4 Least Privilege**

Every user, process, service and automated agent should receive only the permissions necessary to perform its authorized responsibilities.

Examples:

- A reporting service should have read-only access.
- A database migration process should receive elevated privileges only when required.
- A penetration-testing agent should operate only within its approved assessment scope.
- An AI security assistant should not automatically possess unrestricted infrastructure access.

### **1.2.5 Defense in Depth**

Defense in depth uses multiple independent or complementary security controls.

```
             EXTERNAL THREATS
                    |
             NETWORK SECURITY
                    |
             FIREWALL / WAF
                    |
            IDENTITY SECURITY
                    |
          APPLICATION SECURITY
                    |
          OPERATING SYSTEM SECURITY
                    |
             DATA PROTECTION
                    |
          MONITORING AND DETECTION
                    |
              BACKUP / RECOVERY
```

The failure of one control should not automatically compromise the entire environment.

### **1.2.6 Zero Trust Security**

Zero Trust is an architectural security approach based on the principle that access should not be trusted solely because a user or system is inside a network boundary.

Core principles:

- Verify explicitly.
- Apply least-privilege access.
- Assume breach.
- Continuously evaluate trust.
- Enforce contextual access policies.
- Monitor identity, devices and workloads.

Zero Trust is not a single product or firewall configuration. It is an architectural approach involving identity, infrastructure, applications, data and monitoring.

## **1.3 The Modern Cyber Threat Landscape**

The threat landscape consists of malicious actors, accidental failures, technical weaknesses, environmental events and organizational deficiencies that can affect digital systems.

### **1.3.1 Categories of Threat Actors**

| Threat actor                      | Typical motivation                  |
| --------------------------------- | ----------------------------------- |
| Cybercriminal groups              | Financial gain                      |
| Nation-state actors               | Espionage and strategic objectives  |
| Hacktivists                       | Political or ideological objectives |
| Insider threats                   | Malicious or accidental misuse      |
| Industrial espionage groups       | Intellectual property theft         |
| Opportunistic attackers           | Exploitation of exposed weaknesses  |
| Advanced persistent threat groups | Long-term targeted operations       |
| Supply-chain attackers            | Compromising trusted dependencies   |

Threat actor classification should be based on evidence rather than assumptions.

### **1.3.2 Threat Actor Capability Levels**

A simplified classification:

1. Opportunistic actors — Use publicly available tools and known vulnerabilities.
2. Intermediate actors — Possess technical knowledge and can adapt existing techniques.
3. Advanced actors — Conduct coordinated, targeted and sophisticated operations.
4. Highly resourced actors — Have significant technical, financial or organizational resources.

The distinction is useful for threat modeling, but capability is not necessarily correlated with organizational affiliation or motivation.

### **1.3.3 Threat Actor Motivations**

Common motivations include:

- Financial theft and fraud.
- Intellectual property theft.
- Espionage.
- Disruption and sabotage.
- Ransom and extortion.
- Political influence.
- Reputation damage.
- Unauthorized access.
- Personal grievances.

Understanding motivation helps defenders determine which assets and business processes may be targeted.

## **1.4 Cyberattack Categories**

### **1.4.1 Malware-Based Threats**

Malware refers to software intentionally designed to perform unauthorized, harmful or deceptive operations.

Major categories:

| Malware category | Description                                            |
| ---------------- | ------------------------------------------------------ |
| Virus            | Attaches to other files or programs                    |
| Worm             | Spreads between systems                                |
| Trojan           | Disguises malicious functionality                      |
| Ransomware       | Encrypts or otherwise holds data or systems for ransom |
| Spyware          | Collects information without authorization             |
| Rootkit          | Conceals malicious presence or activity                |
| Keylogger        | Captures keyboard input                                |
| Botnet malware   | Enrolls systems into remotely coordinated networks     |
| Wiper            | Destroys or corrupts information                       |
| RAT              | Provides unauthorized remote access                    |

Defensive focus:

- Endpoint monitoring.
- Application control.
- File integrity monitoring.
- Network detection.
- Backup protection.
- Malware analysis.
- Incident response.

### **1.4.2 Network-Based Attacks**

Network threats target communication protocols, network services, infrastructure and connectivity.

Examples:

- Denial of Service.
- Distributed Denial of Service.
- DNS manipulation.
- Traffic interception.
- ARP spoofing.
- Network reconnaissance.
- Unauthorized network access.
- Routing and infrastructure manipulation.

Defensive controls:

- Network segmentation.
- Firewall rules.
- IDS/IPS.
- Secure DNS.
- TLS.
- Network access control.
- Traffic monitoring.

### **1.4.3 Application-Based Attacks**

Application threats exploit weaknesses in application design, implementation or configuration.

Examples:

- SQL injection.
- Cross-site scripting.
- Cross-site request forgery.
- Server-side request forgery.
- Broken authentication.
- Broken access control.
- Insecure deserialization.
- Security misconfiguration.
- Business logic vulnerabilities.

Relevant defensive standards include OWASP Top 10, OWASP ASVS and OWASP API Security Top 10.

### **1.4.4 Identity-Based Attacks**

Identity systems are particularly attractive because compromised identities can provide legitimate-looking access.

Threat categories:

- Credential theft.
- Password spraying.
- Credential stuffing.
- MFA fatigue.
- Session hijacking.
- Token theft.
- Privilege escalation.
- Identity impersonation.
- Misconfigured service accounts.

Defensive controls:

- MFA.
- Phishing-resistant authentication.
- Conditional access.
- Privileged access management.
- Credential monitoring.
- Session management.
- Identity threat detection.

### **1.4.5 Cloud and Supply-Chain Threats**

Cloud environments introduce additional security boundaries and dependencies.

Common risks:

- Excessive IAM permissions.
- Publicly exposed storage.
- Insecure workload identities.
- Misconfigured network access.
- Exposed secrets.
- Vulnerable container images.
- Compromised dependencies.
- Untrusted software updates.
- Insecure CI/CD pipelines.

The security responsibility is shared between cloud providers, service operators, software vendors and customers, depending on the service model.

## **1.5 Attack Surface and Exposure Management**

An attack surface is the collection of components, interfaces, assets and trust boundaries through which an attacker might attempt to interact with a system.

### **1.5.1 Types of Attack Surfaces**

**External attack surface**

- Public IP addresses.
- Internet-facing services.
- Websites.
- APIs.
- VPN endpoints.
- Public cloud infrastructure.

**Internal attack surface**

- Internal networks.
- Workstations.
- Servers.
- Database systems.
- Administrative interfaces.
- Internal applications.

**Application attack surface**

- Web routes.
- APIs.
- Authentication endpoints.
- File upload functionality.
- User input processing.
- Third-party integrations.

**Identity attack surface**

- User accounts.
- Service accounts.
- Privileged identities.
- OAuth applications.
- API tokens.
- Certificates.

**Cloud attack surface**

- Cloud IAM.
- Storage services.
- Virtual networks.
- Compute instances.
- Container registries.
- Serverless functions.

**AI attack surface**

- Model endpoints.
- Prompt inputs.
- RAG data sources.
- Agent memory.
- Tool interfaces.
- MCP servers.
- Model and dataset dependencies.

### **1.5.2 Attack Surface Mapping**

```
                  ORGANIZATION
                       |
          +------------+------------+
          |            |            |
       NETWORK      APPLICATION    IDENTITY
          |            |            |
       Servers       Websites      Users
       Routers       APIs          Admins
       VPN           Databases     Service Accounts
          |            |            |
          +------------+------------+
                       |
                   CLOUD
                       |
             +---------+---------+
             |         |         |
           Compute   Storage    IAM
                       |
                     AI/ML
                       |
              Models / RAG / Agents
```

Attack surface management involves discovering, classifying, monitoring and reducing unnecessary exposure.

### **1.5.3 Asset Inventory**

An effective security assessment begins with identifying assets.

Important asset attributes:

- Asset identifier.
- Asset owner.
- Asset type.
- Environment.
- Network location.
- Business criticality.
- Exposure level.
- Operating system.
- Software and version.
- Data classification.
- Security controls.
- Known vulnerabilities.
- Last assessment date.

A missing or inaccurate asset inventory creates blind spots for both offensive and defensive security teams.

## **1.6 Attack Lifecycle and Adversary Behavior**

Understanding how adversaries operate allows security teams to organize detection, prevention and response.

### **1.6.1 Cyber Kill Chain**

The Lockheed Martin Cyber Kill Chain describes a traditional intrusion lifecycle through seven stages:

| Stage                    | Meaning                                        |
| ------------------------ | ---------------------------------------------- |
| 1. Reconnaissance        | Gathering information                          |
| 2. Weaponization         | Preparing an attack capability                 |
| 3. Delivery              | Transmitting or introducing the capability     |
| 4. Exploitation          | Triggering a vulnerability or weakness         |
| 5. Installation          | Establishing unauthorized functionality        |
| 6. Command and Control   | Establishing remote communication              |
| 7. Actions on Objectives | Attempting to achieve the attacker's objective |

This model is useful for understanding traditional intrusion sequences, although real-world attacks do not necessarily follow a linear path.

### **1.6.2 MITRE ATT&CK Framework**

MITRE ATT&CK is a globally used knowledge base that organizes adversarial behavior into tactics, techniques and sub-techniques.

Its main purpose is to help security teams understand, describe, investigate and defend against adversary behavior.

Core concepts:

- Tactics: Why an adversary performs an action.
- Techniques: How an adversary achieves an objective.
- Sub-techniques: More specific variations of techniques.
- Procedures: Concrete implementations observed in actual activity.
- Mitigations: Controls that reduce the likelihood or impact of techniques.
- Detection strategies: Approaches to identifying adversarial behavior.

### **ATT&CK Enterprise Tactics**

| #  | Tactic               | Objective                            |
| -- | -------------------- | ------------------------------------ |
| 1  | Reconnaissance       | Gather information                   |
| 2  | Resource Development | Prepare operational resources        |
| 3  | Initial Access       | Gain an initial foothold             |
| 4  | Execution            | Run malicious or unauthorized code   |
| 5  | Persistence          | Maintain access                      |
| 6  | Privilege Escalation | Obtain higher permissions            |
| 7  | Defense Evasion      | Avoid security controls              |
| 8  | Credential Access    | Obtain credentials                   |
| 9  | Discovery            | Understand the environment           |
| 10 | Lateral Movement     | Access other systems                 |
| 11 | Collection           | Gather relevant information          |
| 12 | Command and Control  | Communicate with compromised systems |
| 13 | Exfiltration         | Remove information                   |
| 14 | Impact               | Disrupt or manipulate systems        |

Note: ATT&CK tactics are not a mandatory chronological sequence.

### **1.6.3 Cyber Kill Chain vs MITRE ATT&CK**

| Aspect                | Cyber Kill Chain        | MITRE ATT&CK                   |
| --------------------- | ----------------------- | ------------------------------ |
| Primary purpose       | Intrusion lifecycle     | Adversary behavior             |
| Structure             | Seven stages            | Tactics and techniques         |
| Detail                | High-level              | Highly granular                |
| Behavior modeling     | Sequential emphasis     | Flexible behavior mapping      |
| Detection engineering | Lifecycle-oriented      | Technique-oriented             |
| Threat hunting        | Useful conceptual model | Detailed investigation mapping |

Both frameworks complement each other.

### **1.6.4 CAPEC and CWE**

Two additional resources are important:

- **CAPEC:** Common Attack Pattern Enumeration and Classification. Describes common attack patterns and how they are structured.
- **CWE:** Common Weakness Enumeration. Classifies software and hardware weaknesses that can contribute to vulnerabilities.

The relationship:

```
       ATTACKER BEHAVIOR
              |
              v
         ATTACK PATTERN
             CAPEC
              |
              v
       SOFTWARE WEAKNESS
              |
             CWE
              |
              v
       DISCOVERED VULNERABILITY
              |
             CVE
              |
              v
       RISK AND PRIORITIZATION
          CVSS / EPSS
              |
              v
       DETECTION / MITIGATION
```

A CVE identifies a publicly disclosed vulnerability, whereas CWE describes a weakness category. They are related but not interchangeable.

## **1.7 Threat Intelligence Fundamentals**

Threat intelligence is the collection, processing, analysis and dissemination of information about threats, adversaries, vulnerabilities and malicious activity.

### **1.7.1 Threat Intelligence Categories**

| Category    | Focus                                      | Audience               |
| ----------- | ------------------------------------------ | ---------------------- |
| Strategic   | Business and geopolitical threat landscape | Executives             |
| Operational | Campaigns and adversary operations         | Security leadership    |
| Tactical    | Tactics, techniques and procedures         | SOC and Red Teams      |
| Technical   | Indicators and technical artifacts         | Analysts and engineers |

### **1.7.2 Indicators of Compromise**

Indicators of Compromise (IoCs) are observable artifacts that may indicate malicious activity.

Examples:

- Suspicious IP addresses.
- Malicious domain names.
- File hashes.
- Unexpected processes.
- Suspicious network connections.
- Unusual authentication events.
- Unexpected file modifications.

An IoC alone does not always establish malicious activity. Context, correlation and verification are essential.

### **1.7.3 Indicators of Attack**

Indicators of Attack (IoAs) focus on suspicious behaviors and activities rather than only known malicious artifacts.

For example:

- Unexpected privilege changes.
- Unusual authentication patterns.
- Suspicious process relationships.
- Abnormal access to sensitive resources.
- Unusual data transfer behavior.

Behavior-based detection can identify previously unknown threats that do not have established IoCs.

### **1.7.4 Open-Source Threat Intelligence Resources**

| Resource       | Purpose                             |
| -------------- | ----------------------------------- |
| MITRE ATT&CK   | Adversary behavior intelligence     |
| CISA KEV       | Known exploited vulnerabilities     |
| NVD            | Vulnerability information           |
| EPSS           | Exploitation probability estimation |
| AlienVault OTX | Threat intelligence sharing         |
| abuse.ch       | Threat intelligence datasets        |
| MISP           | Threat intelligence platform        |
| OpenCTI        | Threat intelligence management      |
| URLhaus        | Malicious URL intelligence          |
| MalwareBazaar  | Malware sample intelligence         |

Use threat intelligence sources with validation and appropriate handling of potentially malicious artifacts.

## **1.8 Risk Management and Vulnerability Prioritization**

Security risk is the potential for a threat to exploit a weakness and cause harm to an organization.

A conceptual risk model:

\\[ Risk = Likelihood \times Impact \\]

Likelihood depends on factors such as:

- Exposure.
- Exploitability.
- Threat activity.
- Existing controls.
- Attack complexity.

Impact depends on:

- Data sensitivity.
- Business criticality.
- Financial consequences.
- Operational disruption.
- Legal and regulatory consequences.
- Reputational damage.

### **1.8.1 CVE, CVSS, EPSS and KEV**

| Term | Meaning                                 |
| ---- | --------------------------------------- |
| CVE  | Common Vulnerabilities and Exposures    |
| CVSS | Common Vulnerability Scoring System     |
| EPSS | Exploit Prediction Scoring System       |
| KEV  | Known Exploited Vulnerabilities catalog |

These serve different purposes:

- CVE identifies a vulnerability.
- CVSS estimates technical severity.
- EPSS estimates the probability of exploitation in the wild.
- KEV identifies vulnerabilities known to have been exploited.

Do not prioritize remediation using CVSS alone.

### **1.8.2 Example Risk Assessment**

Consider an internet-facing payment API with an authorization weakness.

| Attribute              | Assessment                        |
| ---------------------- | --------------------------------- |
| Asset                  | Payment API                       |
| Exposure               | Internet-facing                   |
| Weakness               | Broken object-level authorization |
| Confidentiality impact | High                              |
| Integrity impact       | High                              |
| Availability impact    | Potentially moderate              |
| Business criticality   | Critical                          |
| Recommended priority   | Urgent assessment and remediation |

This illustrates why business context is essential when evaluating vulnerabilities.

## **1.9 Offensive, Defensive and Collaborative Security Roles**

### **1.9.1 Red Team**

The Red Team evaluates security by simulating authorized adversarial behavior.

Responsibilities:

- Reconnaissance.
- Security testing.
- Vulnerability discovery.
- Controlled exploitation validation.
- Attack-path assessment.
- Adversary simulation.
- Reporting security weaknesses.

### **1.9.2 Blue Team**

The Blue Team protects the organization.

Responsibilities:

- Security monitoring.
- Detection engineering.
- Threat hunting.
- Incident response.
- Forensics.
- Security hardening.
- Vulnerability remediation.
- Recovery and resilience.

### **1.9.3 Purple Team**

The Purple Team coordinates offensive and defensive activities to improve detection and security controls.

```
              RED TEAM
                  |
          Controlled Simulation
                  |
                  v
              BLUE TEAM
                  |
           Detection / Response
                  |
                  v
             PURPLE TEAM
                  |
          Analyze Detection Gaps
                  |
          +-------+-------+
          |               |
       Improve          Improve
       Security         Detection
       Controls         Engineering
          |               |
          +-------+-------+
                  |
             RETESTING
```

### **1.9.4 White Team**

The White Team manages the exercise and ensures it remains within approved boundaries.

Responsibilities:

- Rules of engagement.
- Scope approval.
- Operational coordination.
- Safety and escalation.
- Exercise oversight.
- Communication and reporting.

### **1.9.5 Green Team**

The Green Team focuses on improving security through engineering and development.

Responsibilities:

- Secure software development.
- DevSecOps.
- Infrastructure hardening.
- Security automation.
- Vulnerability remediation.
- Security architecture improvements.

### **1.9.6 Other Security Roles**

- Threat intelligence analyst.
- Security architect.
- Application security engineer.
- Malware analyst.
- Digital forensic investigator.
- Cloud security engineer.
- Security researcher.
- Vulnerability management engineer.
- AI security engineer.
- Detection engineer.
- Security automation engineer.

## **1.10 Introduction to AI and Agentic Cybersecurity**

Traditional security automation generally follows predefined instructions and workflows.

Agentic AI introduces systems that can reason about objectives, plan tasks, select tools, evaluate results and adapt their next actions.

### **1.10.1 Traditional Automation vs AI vs Agentic AI**

| Characteristic    | Traditional automation | AI-assisted systems | Agentic AI                   |
| ----------------- | ---------------------- | ------------------- | ---------------------------- |
| Execution         | Predefined rules       | AI-supported        | Goal-oriented                |
| Planning          | Explicit workflow      | Limited             | Dynamic                      |
| Tool selection    | Preconfigured          | Assisted            | Policy-constrained selection |
| Adaptation        | Limited                | Model-dependent     | Iterative                    |
| Memory            | Application state      | Context             | Managed state and memory     |
| Human involvement | Configuration          | Review              | Supervision and approvals    |

Agentic AI does not automatically imply full autonomy or reliable decision-making.

### **1.10.2 Agentic Offensive Security**

An agentic penetration-testing system may include:

- Planning agent.
- Asset discovery agent.
- Reconnaissance agent.
- Vulnerability analysis agent.
- Application security agent.
- Configuration auditing agent.
- Evidence collection agent.
- Verification agent.
- Reporting agent.

### **1.10.3 Agentic Defensive Security**

An agentic defensive system may include:

- Alert triage agent.
- Threat intelligence agent.
- Log analysis agent.
- Threat hunting agent.
- Incident investigation agent.
- Forensic analysis agent.
- Remediation recommendation agent.
- Compliance evidence agent.

### **1.10.4 Agentic Security Architecture**

```
                   HUMAN OPERATOR
                         |
                   AUTHORIZATION
                         |
                  POLICY CONTROLLER
                         |
                  AGENT ORCHESTRATOR
                         |
             +-----------+-----------+
             |           |           |
          PLANNER     ANALYST     VERIFIER
             |           |           |
             +-----------+-----------+
                         |
                   TOOL GATEWAY
                         |
             +-----------+-----------+
             |           |           |
          SECURITY     DATA        REPORTING
           TOOLS       SOURCES       TOOLS
             |           |           |
             +-----------+-----------+
                         |
                    AUDIT LOG
                         |
                 HUMAN VERIFICATION
```

The tool gateway is a critical security boundary. It must enforce permissions independently of the LLM's instructions.

### **1.10.5 Important Risks of Agentic Security Systems**

- Prompt injection.
- Excessive permissions.
- Unauthorized tool invocation.
- Scope violations.
- Hallucinated vulnerabilities.
- Incorrect security conclusions.
- Sensitive data leakage.
- Memory poisoning.
- Insecure inter-agent communication.
- Uncontrolled execution loops.
- Destructive remediation actions.

These topics will be developed in detail in Parts VII–IX.

## **1.11 Practical Tools and Initial Familiarization**

The following tools will be introduced gradually. You do not need to install all of them immediately.

| Tool                   | Initial learning objective                   |
| ---------------------- | -------------------------------------------- |
| Kali Linux             | Understand the security testing environment  |
| Nmap                   | Network discovery and service identification |
| Wireshark              | Understand network traffic                   |
| OWASP ZAP              | Understand web security assessment           |
| Wazuh                  | Understand endpoint monitoring               |
| Suricata               | Understand network intrusion detection       |
| Zeek                   | Understand network security telemetry        |
| Ghidra                 | Understand reverse engineering               |
| YARA                   | Understand file-based detection              |
| MITRE ATT&CK Navigator | Map adversary techniques                     |
| Python                 | Automate security workflows                  |
| Ollama                 | Experiment with local LLMs                   |

### **First practical exercise: Establish your security environment**

Start with the following:

1. Identify your host operating system and available virtualization environment.
2. Understand the difference between NAT, host-only and bridged networking.
3. Create an isolated security laboratory network.
4. Deploy a Linux virtual machine.
5. Capture basic network traffic using Wireshark.
6. Create a basic asset inventory.
7. Document the laboratory topology.

No external scanning or testing is necessary for this first exercise.

## **1.12 Knowledge Assessment**

### **Conceptual Questions**

1. Define cybersecurity engineering.
2. Explain the CIA Triad with practical examples.
3. Differentiate authentication, authorization and accounting.
4. Explain least privilege and defense in depth.
5. What is Zero Trust architecture?
6. Differentiate cybersecurity and information security.
7. Explain different categories of threat actors.
8. Differentiate malware, vulnerability, threat and risk.
9. What is an attack surface?
10. Differentiate internal and external attack surfaces.
11. Explain the Cyber Kill Chain.
12. What is MITRE ATT&CK?
13. Differentiate tactics, techniques and procedures.
14. Explain the relationship between CVE, CWE, CAPEC and CVSS.
15. Differentiate IoCs and IoAs.
16. Explain CVSS, EPSS and KEV.
17. Differentiate Red, Blue, Purple, White and Green Teams.
18. What is threat intelligence?
19. Differentiate traditional automation and agentic AI.
20. Explain the major security risks of autonomous security agents.

### **Practical Assignments**

| Assignment | Deliverable                                        |
| ---------- | -------------------------------------------------- |
| A1         | Create a cybersecurity terminology glossary        |
| A2         | Draw an enterprise attack surface diagram          |
| A3         | Create an asset inventory template                 |
| A4         | Map a sample attack scenario to ATT&CK             |
| A5         | Classify example weaknesses using CWE              |
| A6         | Create a risk assessment matrix                    |
| A7         | Design a Red/Blue/Purple Team operating model      |
| A8         | Draw a secure agentic security architecture        |
| A9         | Document an isolated security laboratory           |
| A10        | Create a basic security assessment report template |

## **1.13 References and Further Learning**

Primary references:

1. [MITRE ATT&CK](https://attack.mitre.org/?utm_source=chatgpt.com)
2. [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?utm_source=chatgpt.com)
3. [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework?utm_source=chatgpt.com)
4. [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final?utm_source=chatgpt.com)
5. [OWASP Top 10](https://owasp.org/www-project-top-ten/?utm_source=chatgpt.com)
6. [MITRE CWE](https://cwe.mitre.org/?utm_source=chatgpt.com)
7. [MITRE CAPEC](https://capec.mitre.org/?utm_source=chatgpt.com)
8. [FIRST CVSS](https://www.first.org/cvss/?utm_source=chatgpt.com)
9. [FIRST EPSS](https://www.first.org/epss/?utm_source=chatgpt.com)
10. [CIS Critical Security Controls](https://www.cisecurity.org/controls?utm_source=chatgpt.com)

**Next: Chapter 02 — Ethical Hacking, CEH and Professional Penetration Testing**

We will cover the professional methodology, assessment lifecycle, authorization, rules of engagement, legal and ethical boundaries, CEH knowledge domains, penetration-testing deliverables and practical engagement management.