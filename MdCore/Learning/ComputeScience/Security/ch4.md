# **Volume V — Cybersecurity and Offensive/Defensive Security Engineering**

# **Chapter 04 — Threat Modeling, Attack Surfaces, Risk, and Security Assessment**



Chapter 04 of 24

Comprehensive Engineering Reference



## **4.1 Foundations of Threat Modeling**

Threat modeling is a structured engineering process for identifying potential threats, understanding how systems could be compromised, evaluating risks, and selecting appropriate security controls.

It should be performed during architecture and design, revisited during implementation, and updated as systems evolve.

**Primary objectives:**

1. Identify valuable assets.
2. Understand system architecture and trust boundaries.
3. Identify potential threat actors.
4. Discover attack surfaces.
5. Analyze attack paths.
6. Evaluate threats and associated risks.
7. Select mitigation strategies.
8. Validate security controls.
9. Maintain threat models as systems change.

### **Threat modeling lifecycle**

```
       Define Scope
            |
       Identify Assets
            |
     Understand Architecture
            |
      Map Trust Boundaries
            |
     Identify Threat Actors
            |
      Identify Threats
            |
       Analyze Risks
            |
     Select Mitigations
            |
      Validate Controls
            |
      Continuous Review
```

Threat modeling is not simply a checklist. It is an analytical process that connects architecture, attacker capabilities, business impact, and defensive engineering.

## **4.2 Assets and Security Objectives**

An asset is anything valuable that requires protection.

### **Asset categories**

| Category               | Examples                                      |
| ---------------------- | --------------------------------------------- |
| Information            | Personal data, financial records, credentials |
| Software               | Applications, source code, firmware           |
| Infrastructure         | Servers, networks, cloud resources            |
| Hardware               | POS terminals, HSMs, routers                  |
| Identity               | User accounts, service accounts, certificates |
| Cryptographic material | Keys, seeds, certificates                     |
| Business processes     | Payment processing, settlement                |
| Reputation             | Customer trust and organizational credibility |

### **Asset classification**

Organizations commonly classify information according to sensitivity.

Example:

| Classification | Description                                            |
| -------------- | ------------------------------------------------------ |
| Public         | Approved for public distribution                       |
| Internal       | Intended for organizational use                        |
| Confidential   | Restricted business information                        |
| Restricted     | Highly sensitive information requiring strict controls |

Classification schemes should be adapted to organizational and regulatory requirements.

### **Asset inventory example**

| Asset               | Owner                | Security priority | Required protection                      |
| ------------------- | -------------------- | ----------------- | ---------------------------------------- |
| Payment database    | Payment Engineering  | Critical          | Confidentiality, integrity, availability |
| HSM                 | Security Operations  | Critical          | Physical and cryptographic protection    |
| POS terminals       | Terminal Operations  | High              | Device identity and integrity            |
| API gateway         | Platform Engineering | High              | Authentication and traffic protection    |
| Monitoring platform | Security Operations  | High              | Integrity and availability               |

## **4.3 Threats, Threat Actors, and Adversary Capabilities**

A threat is a potential cause of harm to an asset or system.

Threat actors may have different motivations, resources, technical capabilities, and access levels.

### **Threat actor categories**

- External cybercriminals.
- Organized criminal groups.
- Nation-state-sponsored actors.
- Malicious insiders.
- Negligent insiders.
- Competitors.
- Opportunistic attackers.
- Third-party service providers.
- Compromised software dependencies.

### **Threat actor capability dimensions**

| Dimension            | Description                                    |
| -------------------- | ---------------------------------------------- |
| Technical capability | Knowledge and tools available                  |
| Resources            | Financial and operational support              |
| Access               | Existing privileges or physical access         |
| Persistence          | Ability to maintain access                     |
| Motivation           | Financial, strategic, ideological, or personal |
| Opportunity          | Exposure and accessibility of the target       |

Attribution should remain evidence-based. A particular technique or indicator does not reliably establish the identity of an attacker.

## **4.4 Attack Surface Fundamentals**

An attack surface is the collection of interfaces, components, processes, and trust relationships through which a system could be exposed to unauthorized activity.

### **Attack surface categories**

**1. Network attack surface**

- Open ports.
- Exposed services.
- Remote administration.
- DNS infrastructure.
- Wireless interfaces.
- VPN endpoints.

**2. Application attack surface**

- HTTP endpoints.
- API routes.
- Authentication mechanisms.
- File uploads.
- Session management.
- Input-processing components.

**3. Identity attack surface**

- User accounts.
- Service identities.
- Password-reset workflows.
- Tokens.
- Certificates.
- Privileged accounts.

**4. Cloud attack surface**

- Public storage.
- IAM policies.
- Management APIs.
- Container registries.
- Exposed workloads.
- Misconfigured network rules.

**5. Physical and hardware attack surface**

- USB interfaces.
- Debug ports.
- Removable storage.
- Boot interfaces.
- Physical access panels.
- Device maintenance interfaces.

**6. Supply-chain attack surface**

- Dependencies.
- Build systems.
- CI/CD pipelines.
- Software repositories.
- Third-party APIs.
- Hardware suppliers.

## **4.5 Attack Surface Management**

Attack Surface Management (ASM) is the continuous identification, classification, monitoring, and reduction of exposed assets.

Important activities:

1. Asset discovery.
2. Ownership identification.
3. Exposure assessment.
4. Service inventory.
5. Configuration analysis.
6. Vulnerability correlation.
7. Risk prioritization.
8. Remediation tracking.

### **ASM architecture**

```
          Organization Assets
                  |
           Asset Discovery
                  |
          Exposure Inventory
                  |
          Security Assessment
                  |
          Risk Prioritization
                  |
          Remediation Workflow
                  |
           Continuous Review
```

### **Related disciplines**

| Discipline                        | Purpose                                                           |
| --------------------------------- | ----------------------------------------------------------------- |
| EASM                              | External attack surface management                                |
| CAASM                             | Cyber asset attack surface management                             |
| ASM                               | General attack surface management                                 |
| EASM + CTEM                       | External exposure discovery within continuous exposure management |
| Vulnerability Management          | Weakness identification and remediation                           |
| Security Configuration Management | Configuration risk reduction                                      |

## **4.6 Trust Boundaries and Data Flow Diagrams**

A trust boundary separates components operating under different security assumptions.

Examples:

- Internet and private network.
- User device and application server.
- Application and database.
- Payment service and HSM.
- Cloud account and external provider.
- Merchant environment and payment processor.

### **Data Flow Diagram (DFD)**

A DFD represents how information moves through a system.

Typical elements:

| Element         | Representation                           |
| --------------- | ---------------------------------------- |
| External entity | Source or destination outside the system |
| Process         | Operation that transforms data           |
| Data store      | Persistent information storage           |
| Data flow       | Movement of information                  |
| Trust boundary  | Change in trust or security control      |

### **Example: Payment system DFD**

```
       [POS Terminal]
              |
              | Payment Request
              v
      +-------------------+
      | API Gateway       |
      +-------------------+
              |
       [Trust Boundary]
              |
              v
      +-------------------+
      | Payment Service   |
      +-------------------+
          |           |
          v           v
    [Transaction]   [Risk Engine]
      [Database]
          |
          v
      +-------------------+
      | Payment Switch    |
      +-------------------+
              |
        [Trust Boundary]
              |
              v
      +-------------------+
      | HSM / Acquirer    |
      +-------------------+
```

Every trust boundary should be examined for authentication, authorization, validation, encryption, logging, and failure handling.

## **4.7 STRIDE Threat Modeling**

STRIDE is a threat classification methodology developed by Microsoft.

It identifies six major threat categories.

| Category                   | Meaning                         | Security property |
| -------------------------- | ------------------------------- | ----------------- |
| S — Spoofing               | Impersonating an identity       | Authentication    |
| T — Tampering              | Unauthorized modification       | Integrity         |
| R — Repudiation            | Denying an action               | Accountability    |
| I — Information Disclosure | Unauthorized exposure           | Confidentiality   |
| D — Denial of Service      | Disrupting availability         | Availability      |
| E — Elevation of Privilege | Obtaining excessive permissions | Authorization     |

### **STRIDE examples**

**Spoofing**

A malicious entity impersonates a legitimate service or user.

Defenses:

- Strong authentication.
- Mutual TLS.
- Certificate validation.
- Secure credential management.

**Tampering**

Unauthorized modification of transaction records or application data.

Defenses:

- Integrity verification.
- Digital signatures where appropriate.
- Database access controls.
- Tamper-evident audit trails.

**Repudiation**

An entity denies performing an operation.

Defenses:

- Reliable audit logging.
- Identity attribution.
- Time synchronization.
- Log integrity protection.

**Information disclosure**

Sensitive information becomes accessible to unauthorized parties.

Defenses:

- Encryption.
- Access controls.
- Data minimization.
- Secure storage.

**Denial of service**

A system becomes unavailable through resource exhaustion or disruption.

Defenses:

- Rate limiting.
- Traffic filtering.
- Capacity management.
- Redundancy.
- DDoS protection.

**Elevation of privilege**

A user or process obtains permissions beyond its intended authorization.

Defenses:

- Least privilege.
- Privilege separation.
- Secure configuration.
- Authorization validation.

## **4.8 PASTA Threat Modeling**

Process for Attack Simulation and Threat Analysis (PASTA) is a risk-centric threat modeling methodology.

Its seven stages are:

1. Define business objectives.
2. Define technical scope.
3. Decompose the application.
4. Analyze threats.
5. Identify vulnerabilities.
6. Model attacks.
7. Analyze risk and impact.

PASTA connects technical security findings with business consequences.

It is particularly useful for complex systems involving financial transactions, sensitive information, and multiple external integrations.

## **4.9 Other Threat Modeling Methodologies**

| Methodology  | Primary focus                                           |
| ------------ | ------------------------------------------------------- |
| STRIDE       | Systematic threat classification                        |
| PASTA        | Business and risk-centric threat analysis               |
| LINDDUN      | Privacy threat modeling                                 |
| OCTAVE       | Organizational risk assessment                          |
| Trike        | Risk-based security modeling                            |
| Attack Trees | Structured attack-goal decomposition                    |
| MITRE ATT&CK | Adversary tactics and techniques                        |
| VAST         | Scalable application and infrastructure threat modeling |

These methodologies are complementary rather than interchangeable.

## **4.10 Attack Trees**

Attack trees represent possible paths toward an attacker's objective.

The root represents the goal; branches represent possible methods or subgoals.

Example: Unauthorized access to a payment account.

```
       Unauthorized Account Access
                    |
                  OR
          +---------+---------+
          |         |         |
          v         v         v
      Credential  Session   Authorization
       Compromise Abuse       Failure
          |         |         |
         OR        OR        OR
          |         |         |
       Weak      Token      Missing
       Password  Exposure   Ownership Check
```

Attack trees support:

- Threat identification.
- Security architecture review.
- Control selection.
- Risk analysis.
- Security testing planning.

They should model possible paths without assuming that any one path is necessarily feasible.

## **4.11 Attack Graphs and Attack Paths**

Attack graphs model relationships between vulnerabilities, privileges, system states, and potential attack progression.

They can help identify:

- Initial exposure.
- Trust relationships.
- Privilege transitions.
- Critical assets.
- High-impact paths.
- Weak segmentation.

Example:

```
External Exposure
       |
Application Weakness
       |
Unauthorized Access
       |
Excessive Service Privilege
       |
Sensitive Resource Access
```

Defensive attack-path analysis evaluates whether an attacker could traverse such a sequence and where controls can interrupt it.

## **4.12 Risk Assessment Fundamentals**

Risk assessment evaluates the potential consequences of threats exploiting vulnerabilities.

A simplified model:

\\[ R = L \times I \\]

Where:

- \\(R\\) = risk score.
- \\(L\\) = likelihood score.
- \\(I\\) = impact score.

This is a qualitative scoring model, not a universal probability formula.

### **Example 5 × 5 risk matrix**

| Likelihood / Impact | 1 | 2  | 3  | 4  | 5  |
| ------------------- | - | -- | -- | -- | -- |
| 5 — Almost certain  | 5 | 10 | 15 | 20 | 25 |
| 4 — Likely          | 4 | 8  | 12 | 16 | 20 |
| 3 — Possible        | 3 | 6  | 9  | 12 | 15 |
| 2 — Unlikely        | 2 | 4  | 6  | 8  | 10 |
| 1 — Rare            | 1 | 2  | 3  | 4  | 5  |

Illustrative classification:

- 1–4: Low.
- 5–9: Moderate.
- 10–16: High.
- 17–25: Critical.

Organizations must define their own scoring criteria and acceptance thresholds.

## **4.13 Quantitative Risk Analysis**

Quantitative analysis attempts to express risk in financial or measurable terms.

A common methodology is Factor Analysis of Information Risk (FAIR).

Important concepts:

- Loss Event Frequency.
- Threat Event Frequency.
- Vulnerability.
- Loss Magnitude.
- Primary loss.
- Secondary loss.

A simplified annualized loss expectancy model is:

\\[ ALE = SLE \times ARO \\]

Where:

- \\(ALE\\) = Annualized Loss Expectancy.
- \\(SLE\\) = Single Loss Expectancy.
- \\(ARO\\) = Annual Rate of Occurrence.

Example:

If an estimated loss from one incident is NPR 2,000,000 and the estimated annual occurrence rate is 0.2:

\\[ ALE = 2,000,000 \times 0.2 \\]

\\[ ALE = NPR\ 400,000 \\]

This estimate is only as reliable as its assumptions and input data.

## **4.14 Vulnerability Assessment**

A vulnerability assessment identifies and evaluates weaknesses in systems, applications, infrastructure, and processes.

Common vulnerability categories:

- Software defects.
- Misconfiguration.
- Weak authentication.
- Excessive privileges.
- Insecure network exposure.
- Missing patches.
- Cryptographic weaknesses.
- Insecure dependencies.
- Insufficient monitoring.

### **Vulnerability assessment lifecycle**

```
       Asset Identification
               |
        Scope Definition
               |
       Vulnerability Discovery
               |
         Validation
               |
       Risk Prioritization
               |
          Remediation
               |
          Retesting
               |
         Documentation
```

## **4.15 CVE, CWE, CVSS, and Vulnerability Intelligence**

These systems support standardized vulnerability identification and prioritization.

| Standard | Purpose                                               |
| -------- | ----------------------------------------------------- |
| CVE      | Identifies publicly known vulnerabilities             |
| CWE      | Classifies software and hardware weakness types       |
| CVSS     | Scores vulnerability severity                         |
| CPE      | Identifies affected product platforms                 |
| NVD      | Provides vulnerability information and enrichment     |
| EPSS     | Estimates the probability of exploitation in the wild |
| KEV      | Catalogues vulnerabilities known to be exploited      |

### **CVE**

Common Vulnerabilities and Exposures provides standardized vulnerability identifiers.

Example format:

`CVE-YYYY-NNNNN`

### **CWE**

Common Weakness Enumeration categorizes underlying weakness types.

Examples:

- CWE-79: Cross-Site Scripting.
- CWE-89: SQL Injection.
- CWE-125: Out-of-bounds Read.
- CWE-787: Out-of-bounds Write.

### **CVSS**

Common Vulnerability Scoring System evaluates vulnerability severity.

CVSS v4.0 includes:

- Base metrics.
- Threat metrics.
- Environmental metrics.
- Supplemental metrics.

A CVSS score is not a complete organizational risk assessment. Exposure, asset importance, exploit activity, and business impact must also be considered.

### **EPSS and KEV**

EPSS estimates exploitation probability, while CISA's Known Exploited Vulnerabilities catalog identifies vulnerabilities known to be exploited in real-world attacks.

Useful references:

- [CVE](https://www.cve.org/?utm_source=chatgpt.com)
- [CWE](https://cwe.mitre.org/?utm_source=chatgpt.com)
- [CVSS](https://www.first.org/cvss/?utm_source=chatgpt.com)
- [EPSS](https://www.first.org/epss/?utm_source=chatgpt.com)
- [NVD](https://nvd.nist.gov/?utm_source=chatgpt.com)
- [CISA KEV Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?utm_source=chatgpt.com)

## **4.16 Risk Treatment Strategies**

Risk treatment determines how an organization responds to identified risks.

| Strategy | Meaning                                                             |
| -------- | ------------------------------------------------------------------- |
| Avoid    | Stop the activity creating the risk                                 |
| Mitigate | Reduce likelihood or impact                                         |
| Transfer | Shift defined financial consequences through contracts or insurance |
| Accept   | Formally retain the risk within approved limits                     |

Risk acceptance should have:

- A documented rationale.
- An accountable owner.
- An approval process.
- A review date.
- Defined monitoring conditions.

Transferring financial liability does not necessarily eliminate technical or reputational risk.

## **4.17 Security Control Selection and Prioritization**

Controls should be selected according to risk, system architecture, and operational constraints.

Examples:

| Identified risk                    | Potential control                 |
| ---------------------------------- | --------------------------------- |
| Weak authentication                | MFA                               |
| Excessive privileges               | Least-privilege IAM               |
| Data interception                  | TLS/mTLS                          |
| Unrestricted network access        | Segmentation                      |
| Software dependency compromise     | SCA and SBOM                      |
| Unauthorized database modification | Database permissions and auditing |
| Service disruption                 | Redundancy and DDoS protection    |
| Credential leakage                 | Secrets management                |
| Missing security visibility        | Centralized logging and SIEM      |

Control selection should consider effectiveness, cost, complexity, dependencies, and residual risk.

## **4.18 Continuous Threat Exposure Management**

Continuous Threat Exposure Management (CTEM) is an approach to continually identifying, prioritizing, validating, and mobilizing remediation for security exposures.

Typical stages:

1. Scoping.
2. Discovery.
3. Prioritization.
4. Validation.
5. Mobilization.

CTEM connects asset discovery, vulnerability management, attack-path analysis, security testing, and remediation workflows.

## **4.19 Threat Intelligence and Threat Modeling Integration**

Threat intelligence provides information about threats, threat actors, indicators, tactics, and techniques.

Threat modeling uses this information to understand how the system could be targeted.

### **Intelligence categories**

| Category    | Typical information                              |
| ----------- | ------------------------------------------------ |
| Strategic   | Threat landscape and business implications       |
| Operational | Campaigns and adversary objectives               |
| Tactical    | Tactics, techniques, procedures                  |
| Technical   | Indicators of compromise and technical artifacts |

Important standards and resources:

- MITRE ATT&CK.
- STIX.
- TAXII.
- MISP.
- OpenCTI.

Threat intelligence should be evaluated for reliability, relevance, timeliness, and confidence.

## **4.20 Threat Modeling Tools and Engineering Platforms**

| Tool                           | Primary application                               |
| ------------------------------ | ------------------------------------------------- |
| OWASP Threat Dragon            | Threat modeling diagrams                          |
| Microsoft Threat Modeling Tool | STRIDE-oriented modeling                          |
| IriusRisk                      | Threat modeling workflows                         |
| pytm                           | Threat modeling using Python                      |
| MITRE ATT&CK Navigator         | Technique coverage visualization                  |
| BloodHound                     | Authorized Active Directory relationship analysis |
| Prowler                        | Cloud security posture assessment                 |
| ScoutSuite                     | Multi-cloud security assessment                   |
| Nmap                           | Authorized network discovery                      |
| Greenbone/OpenVAS              | Vulnerability assessment                          |
| Nessus                         | Vulnerability scanning                            |
| Trivy                          | Container, dependency, and configuration scanning |

Tool output requires validation. A scanner finding is not automatically proof of exploitability or business risk.

## **4.21 Practical Laboratory Series**

All exercises must use owned systems, local virtual machines, or explicitly authorized environments.

| Lab | Exercise                                         | Tools               |
| --- | ------------------------------------------------ | ------------------- |
| 01  | Build an asset inventory                         | Python, PostgreSQL  |
| 02  | Draw a system data flow diagram                  | OWASP Threat Dragon |
| 03  | Identify trust boundaries                        | Threat Dragon       |
| 04  | Perform STRIDE analysis                          | Threat Dragon       |
| 05  | Build attack trees                               | Diagramming tools   |
| 06  | Create a 5 × 5 risk matrix                       | Python              |
| 07  | Classify vulnerabilities                         | CVE, CWE, CVSS      |
| 08  | Perform dependency risk analysis                 | Trivy, OSV          |
| 09  | Evaluate cloud configuration exposure            | Prowler             |
| 10  | Develop a risk treatment plan                    | Documentation       |
| 11  | Map threats to MITRE ATT&CK                      | ATT&CK Navigator    |
| 12  | Create a continuous exposure management workflow | Python, PostgreSQL  |

### **Practical project: Payment platform threat model**

Develop a threat model covering:

- POS terminals.
- Terminal Management System.
- API gateway.
- Payment processing services.
- Payment switch.
- HSM.
- Merchant administration.
- Databases.
- Monitoring infrastructure.
- External acquirer connections.

For each component, document assets, trust boundaries, threat scenarios, existing controls, risk ratings, proposed mitigations, owners, and validation methods.

## **4.22 Advanced Research Topics**

1. Automated threat modeling from source code and architecture diagrams.
2. Graph-based attack-path analysis.
3. Quantitative cyber risk estimation.
4. AI-assisted vulnerability prioritization.
5. Attack-surface discovery in cloud-native systems.
6. Privacy threat modeling using LINDDUN.
7. Threat modeling for autonomous AI agents.
8. Software supply-chain risk propagation.
9. Security exposure validation and CTEM.
10. Formal analysis of distributed-system trust boundaries.

## **4.23 Knowledge Assessment**

1. Define threat modeling and explain its lifecycle.
2. Differentiate assets, threats, vulnerabilities, and risks.
3. Explain attack surface management.
4. Describe trust boundaries using a payment architecture.
5. Explain the six STRIDE threat categories.
6. Compare STRIDE and PASTA.
7. Explain attack trees and attack graphs.
8. Differentiate qualitative and quantitative risk assessment.
9. Calculate ALE from SLE and ARO.
10. Explain CVE, CWE, CVSS, EPSS, and KEV.
11. Describe the four risk treatment strategies.
12. Explain CTEM and its lifecycle.
13. Design a threat model for a distributed payment platform.
14. Explain how threat intelligence improves security architecture.
15. Describe how residual risk should be documented and reviewed.

## **4.24 Reference Documentation**

- [NIST SP 800-30 — Guide for Conducting Risk Assessments](https://csrc.nist.gov/pubs/sp/800/30/r1/final?utm_source=chatgpt.com)
- [NIST — Guide to Data-Centric System Threat Modeling](https://csrc.nist.gov/pubs/sp/800/154/ipd?utm_source=chatgpt.com)
- [OWASP Threat Modeling](https://owasp.org/www-community/Threat_Modeling?utm_source=chatgpt.com)
- [Microsoft Threat Modeling Tool](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool?utm_source=chatgpt.com)
- [MITRE ATT&CK](https://attack.mitre.org/?utm_source=chatgpt.com)
- [FIRST CVSS](https://www.first.org/cvss/?utm_source=chatgpt.com)
- [CISA Secure by Design](https://www.cisa.gov/resources-tools/resources/secure-by-design?utm_source=chatgpt.com)
- [FAIR Institute](https://www.fairinstitute.org/?utm_source=chatgpt.com)

# **Chapter 04 — Completion and Progress**

**Volume V — Cybersecurity and Offensive/Defensive Security Engineering**

# **4 / 24**

Chapter completed

# **16.67%**

**Completed chapters**

1. Foundations, Philosophy, and Intellectual Principles of Cybersecurity Engineering
2. History, Evolution, and Landscape of Cybersecurity
3. Security Principles, Models, and Architectural Frameworks
4. Threat Modeling, Attack Surfaces, Risk, and Security Assessment

**Next — Chapter 05: Identity, Authentication, Authorization, and Access Management**