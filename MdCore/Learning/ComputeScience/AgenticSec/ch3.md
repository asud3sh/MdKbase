# **Volume VI — Agentic Security Engineering, Advanced OffSec & Autonomous Cyber Defense**

## **Part I — Cybersecurity Assessment and Professional Foundations**

# **Chapter 03 — Security Assessment Methodologies and Frameworks**

## **3.1. Introduction**

A professional security assessment should not depend on an individual tester's memory, preferred tools, or intuition. It should follow a repeatable methodology that defines:

- What must be assessed.
- Which security requirements apply.
- How testing will be performed.
- How evidence will be collected and evaluated.
- How findings will be prioritized.
- How remediation will be verified.
- How assessment coverage and residual risk will be communicated.

Security frameworks provide structured knowledge, but they do not all serve the same purpose. Some describe *how to test*, some define *what secure implementation should look like*, some organize *security controls*, and others describe *how adversaries behave*.

The central skill in this chapter is learning to combine these frameworks into a coherent assessment methodology rather than treating them as interchangeable checklists.

### **Learning objectives**

By the end of this chapter, you should be able to:

1. Distinguish assessment methodologies, security standards, control frameworks, benchmarks, and threat knowledge bases.
2. Select suitable frameworks for web applications, APIs, networks, infrastructure, cloud, enterprise identity, and payment systems.
3. Combine PTES, OWASP, NIST, MITRE, CIS, ISO, and PCI DSS references into one assessment process.
4. Map security requirements to test cases, evidence, findings, and remediation.
5. Build a coverage matrix and identify assessment gaps.
6. Design a repeatable security assessment methodology for an engineering organization.
7. Use open-source tools to support framework-driven testing.
8. Prepare a practical assessment plan that can be reused across development, QA, UAT, staging, and production environments.

## **3.2. The framework ecosystem**

A useful starting point is to classify frameworks according to their primary purpose.

```
                 SECURITY FRAMEWORK ECOSYSTEM
                              |
       +----------------------+----------------------+
       |                      |                      |
       v                      v                      v
 Assessment              Security               Threat and
 Methodologies           Requirements            Behavior Models
       |                      |                      |
       v                      v                      v
    PTES                 OWASP ASVS             MITRE ATT&CK
    NIST 800-115         OWASP MASVS            MITRE D3FEND
    OSSTMM               PCI DSS                CAPEC
    CREST                ISO 27001/27002
                         NIST SP 800-53
       |                      |                      |
       +----------------------+----------------------+
                              |
                              v
                   Security Control Programs
                              |
                              v
                      NIST CSF 2.0
                      CIS Controls
                      CIS Benchmarks
                              |
                              v
                    Assessment and Assurance
                              |
                              v
             Test Cases -> Evidence -> Findings
                              |
                              v
             Remediation -> Retesting -> Reporting
```

### **3.2.1. Assessment methodologies**

These describe how to conduct a security assessment.

Examples:

- PTES — Penetration Testing Execution Standard.
- NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment.
- OSSTMM — Open Source Security Testing Methodology Manual.
- CREST penetration testing methodologies and guidance.

They help structure the engagement, testing process, evidence collection, and reporting.

### **3.2.2. Security verification standards**

These define security requirements or verification criteria that systems should satisfy.

Examples:

- OWASP ASVS.
- OWASP MASVS.
- OWASP API Security Top 10.
- PCI DSS.
- ISO/IEC 27001 and ISO/IEC 27002.

They help answer:

> What should a secure system implement, and how can we verify it?

### **3.2.3. Security control frameworks**

These organize security capabilities and organizational controls.

Examples:

- NIST Cybersecurity Framework.
- NIST SP 800-53.
- CIS Critical Security Controls.
- ISO/IEC 27001.

They help organizations establish and govern a security program.

### **3.2.4. Technical configuration benchmarks**

These provide configuration recommendations for particular technologies.

Examples:

- CIS Benchmarks for Linux, Windows, databases, containers, Kubernetes, and cloud services.
- Kubernetes security guidance.
- Vendor security hardening guides.

They help assess whether systems are configured securely.

### **3.2.5. Threat and adversary knowledge bases**

These describe attacker behavior, techniques, weaknesses, and defensive countermeasures.

Examples:

- MITRE ATT&CK.
- MITRE D3FEND.
- CAPEC.
- CWE.
- CVE.
- CVSS.
- EPSS.

They help connect observed weaknesses and adversary behavior to detection, prioritization, and mitigation.

**Important distinction:** A framework is not automatically a certification, a legal requirement, or proof that a system is secure. Its applicability depends on the system, organization, contractual obligations, threat model, and assessment objective.

## **3.3. PTES — Penetration Testing Execution Standard**

PTES provides a structured approach to penetration testing. It is particularly useful for organizing a professional penetration test from initial engagement through reporting.

### **3.3.1. PTES phases**

```
+-----------------------------+
| 1. Pre-engagement           |
|    Scope, authorization,    |
|    objectives, constraints  |
+--------------+--------------+
               |
               v
+-----------------------------+
| 2. Intelligence Gathering   |
|    Reconnaissance, OSINT,   |
|    attack surface discovery |
+--------------+--------------+
               |
               v
+-----------------------------+
| 3. Threat Modeling          |
|    Assets, actors, threats, |
|    attack paths             |
+--------------+--------------+
               |
               v
+-----------------------------+
| 4. Vulnerability Analysis   |
|    Discovery, validation,   |
|    prioritization           |
+--------------+--------------+
               |
               v
+-----------------------------+
| 5. Exploitation             |
|    Controlled validation   |
|    within authorization     |
+--------------+--------------+
               |
               v
+-----------------------------+
| 6. Post-Exploitation        |
|    Impact assessment,       |
|    access and data exposure |
+--------------+--------------+
               |
               v
+-----------------------------+
| 7. Reporting                |
|    Findings, evidence,      |
|    remediation, retesting   |
+-----------------------------+
```

### **3.3.2. Applying PTES**

For a web-based payment service:

| PTES phase             | Example assessment activity                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------- |
| Pre-engagement         | Confirm authorized domains, API endpoints, accounts, test data, and restrictions                  |
| Intelligence gathering | Identify exposed services, application routes, technologies, and public information               |
| Threat modeling        | Identify risks involving merchants, terminals, payment APIs, administrators, and transaction data |
| Vulnerability analysis | Assess authentication, authorization, input validation, session management, and configuration     |
| Exploitation           | Safely validate a suspected access-control weakness using designated test accounts                |
| Post-exploitation      | Determine the permitted scope of potential data exposure or privilege escalation                  |
| Reporting              | Document evidence, business impact, severity, remediation, and retest requirements                |

PTES is a methodology, not a complete application security requirements catalog. It should be combined with verification standards such as OWASP ASVS.

## **3.4. OWASP security testing and verification ecosystem**

OWASP provides a collection of resources that are especially useful for application and API security engineering.

### **3.4.1. OWASP Web Security Testing Guide (WSTG)**

The WSTG provides structured guidance for testing web application security.

Major testing areas include:

1. Information gathering.
2. Configuration and deployment management.
3. Identity management.
4. Authentication.
5. Authorization.
6. Session management.
7. Input validation.
8. Error handling.
9. Cryptography.
10. Business logic.
11. Client-side security.
12. API and application-specific testing areas.

The WSTG helps answer:

> What security tests should be performed against this web application?

For example, in a merchant management portal:

- Can one merchant access another merchant's information?
- Can a user modify another user's role?
- Can session tokens be reused after logout?
- Can business rules be bypassed by changing request parameters?
- Are sensitive values exposed in error messages?
- Are security-relevant actions properly logged?

### **3.4.2. OWASP Application Security Verification Standard (ASVS)**

ASVS defines security requirements for web applications and services.

It is useful for:

- Secure software requirements.
- Architecture reviews.
- Development acceptance criteria.
- Security testing.
- Vendor application assessments.
- Security-focused quality assurance.

Unlike a penetration testing methodology, ASVS is primarily a verification requirements standard.

A simplified example:

| Security domain    | Example requirement                                   |
| ------------------ | ----------------------------------------------------- |
| Architecture       | Security controls are designed into the application   |
| Authentication     | Authentication mechanisms are implemented securely    |
| Session management | Sessions are protected against misuse                 |
| Access control     | Users cannot access unauthorized resources            |
| Validation         | Untrusted input is handled safely                     |
| Cryptography       | Sensitive information is appropriately protected      |
| Error handling     | Errors do not expose sensitive implementation details |
| Logging            | Security-relevant events are recorded                 |
| Data protection    | Sensitive data is protected throughout its lifecycle  |

ASVS requirements can be translated into engineering tickets, test cases, and release gates.

### **3.4.3. OWASP API Security Top 10**

APIs require specific assessment attention because they expose business operations and data through machine-accessible interfaces.

Important API risk categories include:

- Broken Object Level Authorization (BOLA).
- Broken Authentication.
- Broken Object Property Level Authorization.
- Unrestricted Resource Consumption.
- Broken Function Level Authorization.
- Unrestricted Access to Sensitive Business Flows.
- Server-Side Request Forgery (SSRF).
- Security Misconfiguration.
- Improper Inventory Management.
- Unsafe Consumption of APIs.

Consider a transaction API:

```
POST /api/v1/transactions
GET  /api/v1/transactions/{transactionId}
GET  /api/v1/merchants/{merchantId}
POST /api/v1/refunds
```

The assessment should not merely check whether the endpoints respond correctly. It must verify whether each identity can perform only the operations and access only the data permitted by its role, merchant association, transaction ownership, and business state.

### **3.4.4. OWASP MASVS**

The Mobile Application Security Verification Standard is relevant when assessing Android and iOS applications.

Its security areas include:

- Architecture and design.
- Data storage and privacy.
- Cryptography.
- Authentication and authorization.
- Network communication.
- Platform interaction.
- Code quality.
- Resilience against reverse engineering and tampering.

For Android payment terminals and merchant applications, mobile security testing should also consider:

- Application signing and update integrity.
- Debugging and developer settings.
- Local credential storage.
- Secure communication with backend services.
- Rooted-device and tampering assumptions.
- Inter-process communication.
- Device management and remote configuration.
- Sensitive data in logs, backups, and crash reports.

MASVS is not a substitute for payment-terminal certification or payment security requirements.

### **3.4.5. Selecting the OWASP resource**

| Resource                | Primary purpose              | Typical use                         |
| ----------------------- | ---------------------------- | ----------------------------------- |
| WSTG                    | Testing guidance             | Web application penetration testing |
| ASVS                    | Verification requirements    | Secure application acceptance       |
| API Security Top 10     | API risk awareness           | API security assessment             |
| MASVS                   | Mobile security verification | Android/iOS application assessment  |
| Secure Coding Practices | Development guidance         | Secure coding and code review       |
| SAMM                    | Software assurance maturity  | Improving the SDLC security program |

## **3.5. NIST security assessment ecosystem**

NIST publications provide widely used guidance for security assessment, risk management, and control implementation.

### **3.5.1. NIST SP 800-115**

NIST SP 800-115, *Technical Guide to Information Security Testing and Assessment*, provides guidance for planning and conducting technical security assessments.

Its subject areas include:

- Review techniques.
- Target identification and analysis.
- Vulnerability validation.
- Security testing.
- Assessment planning.
- Results analysis.
- Mitigation planning.

It is useful for creating a formal assessment program that covers infrastructure, applications, and organizational security controls.

### **3.5.2. NIST Cybersecurity Framework (CSF) 2.0**

NIST CSF 2.0 organizes cybersecurity outcomes into six functions:

| Function | Meaning                                                          | Example                                       |
| -------- | ---------------------------------------------------------------- | --------------------------------------------- |
| Govern   | Establish cybersecurity strategy, roles, policies, and oversight | Security ownership, risk appetite, governance |
| Identify | Understand assets, risks, and dependencies                       | Asset inventory, risk assessment              |
| Protect  | Implement safeguards                                             | IAM, encryption, secure development           |
| Detect   | Discover cybersecurity events                                    | SIEM, monitoring, anomaly detection           |
| Respond  | Manage and contain incidents                                     | Incident response, communication              |
| Recover  | Restore capabilities and improve resilience                      | Recovery plans, restoration testing           |

The six functions provide an organizational view of cybersecurity. They are not a step-by-step penetration testing procedure.

### **3.5.3. NIST SP 800-53**

NIST SP 800-53 provides a catalog of security and privacy controls.

Control families cover areas such as:

- Access control.
- Awareness and training.
- Audit and accountability.
- Assessment, authorization, and monitoring.
- Configuration management.
- Contingency planning.
- Identification and authentication.
- Incident response.
- Maintenance.
- Media protection.
- Physical and environmental protection.
- Risk assessment.
- System and communications protection.
- System and information integrity.
- Supply-chain risk management.

This catalog is useful when building enterprise security control baselines and mapping technical findings to organizational control deficiencies.

### **3.5.4. NIST framework relationship**

```
                 NIST CSF 2.0
             Organizational outcomes
                       |
                       v
                Risk Governance
                       |
                       v
                 NIST SP 800-53
                 Control catalog
                       |
                       v
                Security baselines
                       |
                       v
               Technical assessment
                       |
                       v
              Evidence and findings
                       |
                       v
              Remediation and review
```

## **3.6. CIS Critical Security Controls and CIS Benchmarks**

The Center for Internet Security (CIS) provides two complementary resources:

1. **CIS Critical Security Controls** — prioritized safeguards for improving organizational cybersecurity.
2. **CIS Benchmarks** — technical configuration recommendations for specific operating systems, applications, databases, cloud platforms, and infrastructure components.

### **3.6.1. CIS Critical Security Controls**

CIS Controls v8.1 is the current version identified in the CIS publication material reviewed for this chapter. It aligns its mappings with NIST CSF 2.0 and includes governance-related updates.&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.cisecurity.org\&sz=32)

CIS+1



The controls are organized into 18 control areas:

1. Inventory and Control of Enterprise Assets.
2. Inventory and Control of Software Assets.
3. Data Protection.
4. Secure Configuration of Enterprise Assets and Software.
5. Account Management.
6. Access Control Management.
7. Continuous Vulnerability Management.
8. Audit Log Management.
9. Email and Web Browser Protections.
10. Malware Defenses.
11. Data Recovery.
12. Network Infrastructure Management.
13. Network Monitoring and Defense.
14. Security Awareness and Skills Training.
15. Service Provider Management.
16. Application Software Security.
17. Incident Response Management.
18. Penetration Testing.

CIS also defines Implementation Groups (IG1, IG2, IG3) to help organizations prioritize safeguards according to their risk, resources, and operational complexity.

**Practical interpretation:**

- IG1 provides essential cyber hygiene.
- IG2 adds safeguards for organizations with greater operational complexity and risk.
- IG3 addresses more advanced security needs and threat exposure.

Do not assume every organization should implement every safeguard at the same time. Establish an appropriate target based on risk, business requirements, and available capability.

### **3.6.2. CIS Benchmarks**

CIS Benchmarks are useful for configuration assessments and hardening.

Examples of benchmark targets include:

- Ubuntu Linux.
- Debian Linux.
- Red Hat Enterprise Linux.
- Microsoft Windows Server.
- PostgreSQL.
- Microsoft SQL Server.
- Docker.
- Kubernetes.
- Amazon Web Services.
- Microsoft Azure.
- Google Cloud Platform.
- Web servers and enterprise applications.

Example assessment:

```
Target: Ubuntu Linux application server

Requirement:
  SSH must not permit direct root login.

Assessment:
  Inspect the effective SSH daemon configuration.

Expected:
  PermitRootLogin no

Evidence:
  Configuration file and effective daemon setting.

Finding:
  Direct root SSH login is permitted.

Risk:
  Increased exposure to privileged remote access abuse.

Remediation:
  Disable direct root login and use controlled privileged access.
```

A configuration benchmark is not a penetration test. It establishes a configuration baseline; a penetration test evaluates whether weaknesses can be combined or abused in the assessed environment.

## **3.7. ISO/IEC 27001 and ISO/IEC 27002**

ISO/IEC 27001 and ISO/IEC 27002 are important references for organizational information security management.

### **3.7.1. ISO/IEC 27001**

ISO/IEC 27001:2022 specifies requirements for establishing, implementing, maintaining, and continually improving an Information Security Management System (ISMS).&#x20;

[image](https://www.google.com/s2/favicons?domain=https://www.iso.org\&sz=32)

Information security management systems



Its focus is organizational security governance and risk management.

An ISMS commonly includes:

- Organizational context.
- Leadership and accountability.
- Risk assessment.
- Risk treatment.
- Security policies.
- Competence and awareness.
- Operational controls.
- Internal audit.
- Management review.
- Continual improvement.

### **3.7.2. ISO/IEC 27002**

ISO/IEC 27002 provides guidance for implementing information security controls.

Its control themes include:

- Organizational controls.
- People controls.
- Physical controls.
- Technological controls.

Examples include access management, information classification, logging, secure development, supplier security, incident management, and business continuity.

### **3.7.3. How ISO fits into technical security assessments**

ISO 27001 is not a technical penetration testing procedure. It helps determine whether an organization has a managed and documented security program.

A technical assessment can contribute evidence to an ISMS by evaluating whether selected controls are operating effectively.

Example:

```
ISO control objective
        |
        v
Organization defines access-control policy
        |
        v
Engineering implements role-based access control
        |
        v
QA validates authorized and unauthorized workflows
        |
        v
Security team tests access-control weaknesses
        |
        v
Evidence supports control effectiveness review
```

A successful penetration test does not prove ISO 27001 conformity. Conversely, an organization with an ISO 27001-certified ISMS can still have exploitable vulnerabilities.

## **3.8. PCI DSS and payment security assessment**

Payment systems require a more specialized assessment approach because they process, transmit, or store payment account data and interact with payment security infrastructure.

**PCI DSS v4.0.1** should be treated as a distinct payment-security requirements framework, not as a general-purpose penetration testing methodology.

For payment environments, the assessment scope may include:

- Cardholder Data Environment (CDE).
- Connected-to and security-impacting systems.
- Network segmentation.
- Payment applications.
- Access control and authentication.
- Cryptographic key management.
- Logging and monitoring.
- Vulnerability management.
- Secure software development.
- Third-party service providers.
- Incident response.
- Penetration testing and segmentation validation.

### **3.8.1. Payment architecture assessment example**

```
                 Merchant / POS Terminal
                           |
                           v
                  Acquirer / Gateway
                           |
                           v
                  Payment Switch
                           |
              +------------+------------+
              |                         |
              v                         v
         HSM / Key Service          Transaction DB
              |                         |
              +------------+------------+
                           |
                           v
                     Operations
                           |
                           v
                 Monitoring / SIEM
```

For this architecture, an assessment should consider more than the public API.

| Component                  | Assessment focus                                                                      |
| -------------------------- | ------------------------------------------------------------------------------------- |
| POS terminal               | Secure boot, application integrity, authentication, key protection, device management |
| Terminal Management System | Device identity, firmware distribution, privileged access, update integrity           |
| Gateway                    | Authentication, authorization, request validation, rate limiting, routing integrity   |
| Payment switch             | Transaction integrity, message validation, access control, resilience                 |
| HSM integration            | Key lifecycle, access policies, command authorization, auditability                   |
| Transaction database       | Data minimization, access restrictions, encryption, audit trails                      |
| Merchant portal            | Tenant isolation, role permissions, session management                                |
| CI/CD pipeline             | Source integrity, dependency security, secret handling, release controls              |
| SIEM                       | Log integrity, coverage, alert quality, incident investigation capability             |

### **3.8.2. PCI DSS and engineering evidence**

A practical payment-security evidence package may include:

- Approved network and data-flow diagrams.
- CDE scope and segmentation documentation.
- Asset inventories.
- Secure configuration baselines.
- Vulnerability scan reports.
- Penetration test reports.
- Access reviews.
- Key-management procedures.
- Secure development evidence.
- Change-management records.
- Log-monitoring evidence.
- Incident-response exercises.
- Remediation and retest records.

The exact obligations depend on the applicable PCI DSS requirements, assessment type, environment, and payment-brand or acquiring arrangements. Do not infer compliance from a generic checklist.

## **3.9. MITRE ATT&CK, D3FEND, CAPEC, CWE and vulnerability intelligence**

These resources are related, but they describe different aspects of security.

### **3.9.1. MITRE ATT&CK**

MITRE ATT&CK is a knowledge base of adversary tactics and techniques based on observed behavior.

It helps security teams:

- Understand adversary behavior.
- Develop threat models.
- Plan adversary emulation.
- Identify detection gaps.
- Design threat-hunting hypotheses.
- Map incidents to known techniques.

The Enterprise matrix covers environments such as Windows, Linux, macOS, cloud, identity infrastructure, and enterprise networks.

A simplified example:

```
Threat objective:
  Obtain unauthorized access to a business application.

Possible behavior categories:
  Initial Access
      |
      v
  Credential Access
      |
      v
  Discovery
      |
      v
  Lateral Movement
      |
      v
  Collection
      |
      v
  Exfiltration
```

The exact ATT&CK techniques must be selected based on the assessed environment and evidence. A tactic describes the adversary's objective; a technique describes a way of achieving it.

### **3.9.2. MITRE D3FEND**

D3FEND organizes defensive countermeasures and defensive techniques.

It can help connect a threat behavior to defensive engineering.

Example:

| Threat behavior                | Defensive engineering direction                                                |
| ------------------------------ | ------------------------------------------------------------------------------ |
| Credential theft               | Credential protection, privileged access management, authentication monitoring |
| Unauthorized network discovery | Network monitoring, segmentation, asset visibility                             |
| Persistence                    | Integrity monitoring, startup configuration monitoring                         |
| Data exfiltration              | Egress monitoring, data-loss prevention, anomaly detection                     |

ATT&CK describes adversary behavior; D3FEND helps organize defensive countermeasures. They complement each other but are not interchangeable.

### **3.9.3. CAPEC**

Common Attack Pattern Enumeration and Classification (CAPEC) describes attack patterns.

It is useful for threat modeling and understanding how weaknesses may be exploited.

For example, a threat model involving an API may consider:

- Parameter manipulation.
- Authentication abuse.
- Authorization bypass.
- Input-driven attacks.
- Resource exhaustion.

### **3.9.4. CWE**

Common Weakness Enumeration describes categories of software weaknesses.

Examples:

- CWE-79 — Cross-Site Scripting.
- CWE-89 — SQL Injection.
- CWE-287 — Improper Authentication.
- CWE-306 — Missing Authentication for Critical Function.
- CWE-862 — Missing Authorization.
- CWE-863 — Incorrect Authorization.

CWE is particularly useful for secure coding, static analysis, code review, and root-cause classification.

### **3.9.5. CVE, CVSS, EPSS and KEV**

| Resource | What it provides                                             | How it is used                         |
| -------- | ------------------------------------------------------------ | -------------------------------------- |
| CVE      | Identifier for a publicly disclosed vulnerability            | Track a known vulnerability            |
| CVSS     | Severity scoring framework                                   | Understand technical severity          |
| EPSS     | Estimate of exploitation probability                         | Support vulnerability prioritization   |
| KEV      | Catalog of vulnerabilities known to be exploited in the wild | Identify urgent remediation candidates |
| CWE      | Classification of software weaknesses                        | Identify root causes                   |

A vulnerability should not be prioritized by CVSS alone.

A more useful prioritization model considers:

```
Risk priority =
  Technical severity
  + Exploitation evidence
  + Asset criticality
  + Exposure
  + Business impact
  + Existing compensating controls
```

This is a decision model, not a formal scoring formula. Use a documented scoring methodology if numeric risk scores are required.

## **3.10. OSSTMM and CREST**

### **3.10.1. OSSTMM**

The Open Source Security Testing Methodology Manual (OSSTMM) provides a structured approach to security testing and operational security assessment.

Its broader perspective includes:

- Human security.
- Physical security.
- Wireless communications.
- Telecommunications.
- Data networks.
- Operational security.

OSSTMM is useful when the assessment needs to examine security beyond conventional web application and infrastructure testing.

For example, a payment organization may need to assess:

- Data center physical access.
- Network exposure.
- Wireless access.
- Employee processes.
- Telecommunications.
- Operational controls.

### **3.10.2. CREST**

CREST is an industry organization associated with professional cybersecurity services, technical standards, assessment guidance, and professional development.

CREST materials can help organizations understand professional expectations for penetration testing and related services.

When evaluating a provider, consider:

- Tester competence.
- Relevant service accreditation.
- Scope and methodology.
- Independence.
- Quality assurance.
- Evidence handling.
- Reporting standards.
- Retesting procedures.

Do not treat membership, certification, or accreditation as a guarantee that every assessment is complete or appropriate for a particular system.

## **3.11. Framework selection matrix**

The following matrix helps select a primary reference for each assessment objective.

| Assessment objective                  | Primary reference         | Supporting references                          |
| ------------------------------------- | ------------------------- | ---------------------------------------------- |
| Professional penetration testing      | PTES                      | NIST SP 800-115, CREST                         |
| Web application testing               | OWASP WSTG                | ASVS, OWASP Top 10                             |
| Web application security requirements | OWASP ASVS                | SAMM, secure coding guidance                   |
| API security                          | OWASP API Security Top 10 | ASVS, WSTG                                     |
| Mobile application security           | OWASP MASVS               | Mobile platform security guidance              |
| Enterprise cybersecurity program      | NIST CSF 2.0              | CIS Controls, ISO 27001                        |
| Technical security controls           | NIST SP 800-53            | ISO 27002, CIS Controls                        |
| Infrastructure hardening              | CIS Benchmarks            | Vendor hardening guidance                      |
| Adversary emulation                   | MITRE ATT&CK              | PTES, threat intelligence                      |
| Defensive engineering                 | MITRE D3FEND              | ATT&CK, NIST CSF                               |
| Software weakness classification      | CWE                       | CVE, CAPEC                                     |
| Vulnerability prioritization          | CVSS, EPSS, KEV           | Asset and business risk                        |
| Payment security                      | PCI DSS                   | ISO 27001, NIST, OWASP                         |
| Security management system            | ISO 27001                 | ISO 27002, NIST CSF                            |
| Physical and operational assessment   | OSSTMM                    | Relevant industry and organizational standards |

### **3.11.1. Which references should be mandatory?**

For a software engineering organization, a reasonable baseline is:

- PTES or NIST SP 800-115 for assessment process.
- OWASP WSTG for web application testing.
- OWASP ASVS for application security requirements.
- OWASP API Security Top 10 for API risk coverage.
- CIS Controls for prioritized organizational safeguards.
- CIS Benchmarks for infrastructure configuration.
- NIST CSF for cybersecurity governance and maturity.
- MITRE ATT&CK for threat-informed testing and detection.
- PCI DSS where payment-card requirements apply.

This is a recommended reference set, not a universal compliance prescription.

## **3.12. Building a unified security assessment methodology**

A mature organization should avoid maintaining unrelated security checklists for every team and environment.

Instead, establish a unified methodology with reusable requirements, test cases, evidence, findings, and remediation workflows.

### **3.12.1. Unified methodology architecture**

```
                   ORGANIZATIONAL RISK
                           |
                           v
                  ASSESSMENT GOVERNANCE
                           |
             +-------------+-------------+
             |             |             |
             v             v             v
          Scope          Assets       Objectives
             |             |             |
             +-------------+-------------+
                           |
                           v
                  FRAMEWORK SELECTION
                           |
       +-------------------+--------------------+
       |                   |                    |
       v                   v                    v
  PTES / NIST          OWASP / PCI          CIS / NIST
  Assessment           Application          Infrastructure
  Methodology          Requirements         Controls
       |                   |                    |
       +-------------------+--------------------+
                           |
                           v
                   TEST CASE LIBRARY
                           |
                           v
                   TEST EXECUTION
                           |
                           v
                   EVIDENCE REGISTER
                           |
                           v
                   FINDING VALIDATION
                           |
                           v
                  RISK CLASSIFICATION
                           |
                           v
                    REMEDIATION
                           |
                           v
                       RETEST
                           |
                           v
                     FINAL REPORT
                           |
                           v
                 CONTINUOUS IMPROVEMENT
```

### **3.12.2. The seven-layer assessment model**

Use these seven layers to structure an assessment.

**Layer 1 — Governance and authorization**

Establish:

- Assessment owner.
- Business objective.
- Authorized systems.
- Rules of engagement.
- Data-handling requirements.
- Testing windows.
- Emergency contacts.
- Stop conditions.

**Layer 2 — Asset and architecture understanding**

Identify:

- Applications.
- APIs.
- Databases.
- Operating systems.
- Network zones.
- Cloud resources.
- Identity providers.
- Third-party dependencies.
- Sensitive data flows.

**Layer 3 — Security requirements**

Select applicable requirements from:

- ASVS.
- API Security Top 10.
- MASVS.
- PCI DSS.
- CIS Benchmarks.
- NIST controls.
- Internal security policies.

**Layer 4 — Threat and risk analysis**

Identify:

- Threat actors.
- Attack surfaces.
- Trust boundaries.
- Abuse cases.
- Business impact.
- Existing controls.
- Likely attack paths.

**Layer 5 — Technical testing**

Perform authorized testing using:

- Manual testing.
- Automated scanning.
- Source-code review.
- Configuration review.
- Architecture review.
- Dependency analysis.
- Controlled penetration testing.

**Layer 6 — Evidence and findings**

Record:

- Test case.
- Target.
- Preconditions.
- Test result.
- Evidence.
- Security impact.
- Business impact.
- Severity.
- Reproducibility.
- Remediation.

**Layer 7 — Remediation and assurance**

Confirm:

- Root cause addressed.
- Fix implemented.
- Regression tests completed.
- Security retest passed.
- Residual risk accepted by an authorized owner, if applicable.
- Evidence retained according to policy.

## **3.13. Mapping requirements to tests and evidence**

A framework requirement should not remain an isolated paragraph in a document. It should be converted into a testable engineering control.

Use the following mapping:

```
Framework requirement
        |
        v
Security control objective
        |
        v
Implementation expectation
        |
        v
Test procedure
        |
        v
Expected result
        |
        v
Evidence
        |
        v
Finding / Pass / Not Applicable
        |
        v
Remediation and retest
```

### **3.13.1. Example: API object-level authorization**

| Mapping element    | Example                                                                              |
| ------------------ | ------------------------------------------------------------------------------------ |
| Risk category      | Broken Object Level Authorization                                                    |
| Security objective | Users must only access authorized objects                                            |
| Requirement        | Enforce ownership and tenant authorization on every object request                   |
| Test case          | Attempt access to a test transaction belonging to a different authorized test tenant |
| Expected result    | Request is denied without disclosing protected data                                  |
| Evidence           | Request/response, test identity, object ownership context                            |
| Potential finding  | Cross-tenant transaction data can be accessed                                        |
| Remediation        | Enforce server-side tenant and object-level authorization                            |
| Retest             | Repeat the same test with permitted and forbidden identities                         |

A successful test must establish both positive and negative behavior:

- An authorized user can access the resource.
- An unauthorized user cannot access the resource.
- Changing an identifier does not bypass authorization.
- Related operations enforce the same policy.
- Background jobs and administrative interfaces do not bypass the intended authorization model.

## **3.14. Security assessment coverage matrix**

A coverage matrix makes omissions visible.

Example for a web/API payment platform:

| Domain                   | Primary reference       | Assessment activity                   | Evidence                          |
| ------------------------ | ----------------------- | ------------------------------------- | --------------------------------- |
| Governance               | NIST CSF / ISO 27001    | Policy and ownership review           | Approved policies                 |
| Asset inventory          | CIS Controls            | Asset discovery and reconciliation    | Asset register                    |
| Authentication           | ASVS / WSTG             | Authentication testing                | Test records                      |
| Authorization            | ASVS / API Top 10       | Role and tenant isolation tests       | Request/response evidence         |
| Session security         | ASVS / WSTG             | Session lifecycle testing             | Session test results              |
| Input validation         | WSTG / CWE              | Input and boundary testing            | Reproducible test cases           |
| Cryptography             | ASVS / PCI DSS          | Encryption and key-management review  | Configuration and design evidence |
| API protection           | API Top 10              | API authorization and abuse testing   | API test report                   |
| Infrastructure           | CIS Benchmarks          | Configuration assessment              | Benchmark results                 |
| Vulnerability management | CIS Controls            | Scan and remediation review           | Scan and ticket records           |
| Logging                  | NIST controls / PCI DSS | Log coverage and integrity review     | Sample events                     |
| Incident response        | NIST CSF                | Procedure and exercise review         | Exercise report                   |
| Threat detection         | ATT&CK / D3FEND         | Detection coverage validation         | Detection test results            |
| Payment security         | PCI DSS                 | Applicable payment control testing    | Assessment evidence               |
| Supply chain             | NIST / CIS / ISO        | Dependency and build integrity review | SBOM, scan results                |

### **3.14.1. Coverage status definitions**

Use consistent status values:

| Status         | Meaning                                                                  |
| -------------- | ------------------------------------------------------------------------ |
| Pass           | Requirement was assessed and met                                         |
| Fail           | Requirement was assessed and not met                                     |
| Partial        | Some parts passed, but gaps remain                                       |
| Not Tested     | No assessment was performed                                              |
| Not Applicable | Documented justification establishes that the requirement does not apply |
| Blocked        | Assessment could not be completed due to a dependency or restriction     |
| Needs Review   | Evidence exists but requires further evaluation                          |

Do not treat `Not Tested`, `Blocked`, or `Not Applicable` as equivalent to `Pass`.

### **3.14.2. Coverage metrics**

A simple coverage metric is:

\\[ \text{Test Coverage} = \frac{\text{Requirements Tested}} {\text{Applicable Requirements}} \times 100 \\]

A pass-rate metric is:

\\[ \text{Pass Rate} = \frac{\text{Requirements Passed}} {\text{Requirements Tested}} \times 100 \\]

These metrics should be reported separately. A high pass rate with very low test coverage can create a misleading impression of security.

## **3.15. Framework-driven assessment example**

Consider a hypothetical payment platform with:

- Merchant portal.
- Transaction API.
- Payment gateway.
- PostgreSQL database.
- Redis cache.
- Linux application servers.
- Containerized deployment.
- CI/CD pipeline.
- Centralized monitoring.

### **3.15.1. Identify the assessment scope**

```
                 Internet
                    |
                    v
             Reverse Proxy / WAF
                    |
          +---------+---------+
          |                   |
          v                   v
     Merchant Portal      Transaction API
          |                   |
          +---------+---------+
                    |
                    v
              Payment Gateway
                    |
          +---------+---------+
          |                   |
          v                   v
      PostgreSQL            Redis
          |
          v
      Audit / Logs
          |
          v
      SIEM Platform
```

### **3.15.2. Select the framework combination**

| Assessment area                 | Framework                 |
| ------------------------------- | ------------------------- |
| Engagement process              | PTES                      |
| Technical assessment planning   | NIST SP 800-115           |
| Web portal testing              | OWASP WSTG                |
| Secure application requirements | OWASP ASVS                |
| API testing                     | OWASP API Security Top 10 |
| Linux hardening                 | CIS Benchmarks            |
| Organizational safeguards       | CIS Controls              |
| Threat scenarios                | MITRE ATT&CK              |
| Defensive validation            | MITRE D3FEND              |
| Payment-specific controls       | PCI DSS, where applicable |

### **3.15.3. Develop assessment questions**

**Identity and access**

- Are user identities uniquely assigned?
- Are privileged accounts separated from ordinary accounts?
- Is MFA required for sensitive administrative operations?
- Are sessions invalidated after appropriate security events?

**API security**

- Does every object request enforce ownership and tenant restrictions?
- Are administrative functions separated from merchant functions?
- Are sensitive object properties protected against unauthorized modification?
- Are rate limits and resource controls appropriate for business-critical endpoints?

**Infrastructure**

- Are operating systems securely configured?
- Are unnecessary services disabled?
- Are administrative interfaces restricted?
- Are patching and vulnerability remediation processes effective?

**Data protection**

- Is sensitive information encrypted where required?
- Are cryptographic keys protected and managed appropriately?
- Are secrets excluded from source code and build artifacts?
- Are database privileges restricted?

**Detection and response**

- Are authentication failures monitored?
- Are privileged actions logged?
- Can suspicious merchant activity be detected?
- Are logs protected against unauthorized modification?
- Can incident responders reconstruct relevant transaction activity?

### **3.15.4. Produce assessment outputs**

The assessment should produce:

1. Engagement charter.
2. Scope and asset inventory.
3. Framework applicability matrix.
4. Security requirements register.
5. Test case library.
6. Test execution records.
7. Evidence register.
8. Risk and findings register.
9. Remediation plan.
10. Retest report.
11. Executive summary.
12. Technical assessment report.

## **3.16. Open-source tooling mapped to frameworks**

A tool does not implement a framework by itself. Tools provide capabilities that support specific assessment activities.

| Activity                     | Tools                                                    | Framework support                         |
| ---------------------------- | -------------------------------------------------------- | ----------------------------------------- |
| Network discovery            | Nmap                                                     | PTES, NIST assessment                     |
| Network traffic analysis     | Wireshark, tcpdump                                       | PTES, NIST assessment                     |
| Web application testing      | OWASP ZAP                                                | WSTG, ASVS verification                   |
| HTTP inspection              | mitmproxy, curl                                          | WSTG, API testing                         |
| API testing                  | OWASP ZAP, Postman-compatible alternatives, Schemathesis | API security testing                      |
| Source-code analysis         | Semgrep, Bandit                                          | ASVS, secure coding, CWE                  |
| Dependency analysis          | OSV-Scanner, Trivy                                       | Supply-chain and vulnerability management |
| Secret detection             | Gitleaks                                                 | Secure SDLC                               |
| Infrastructure scanning      | Greenbone Community Edition                              | NIST assessment, vulnerability management |
| Configuration assessment     | CIS-CAT where available, OpenSCAP                        | CIS Benchmarks, configuration baselines   |
| Container scanning           | Trivy                                                    | CIS and container security                |
| Kubernetes assessment        | kube-bench, Kubescape                                    | CIS Kubernetes Benchmark                  |
| Threat intelligence          | MISP, OpenCTI                                            | Threat-informed assessment                |
| Detection validation         | Atomic Red Team, Caldera                                 | ATT&CK-informed validation                |
| Security monitoring          | Wazuh, Zeek, Suricata                                    | NIST CSF, ATT&CK, defensive validation    |
| Evidence and case management | TheHive                                                  | Incident and finding management           |

Tool availability, licensing, and supported features can change. Some products offer free community editions alongside commercial offerings; verify the license and edition before selecting them for organizational use.

### **3.16.1. Recommended toolchain for a beginner's lab**

For this chapter, keep the lab environment relatively small:

- OWASP Juice Shop — intentionally vulnerable web application.
- OWASP ZAP — web application testing.
- Nmap — local network and service discovery.
- Semgrep — static code analysis.
- Gitleaks — secret scanning.
- Trivy — filesystem, dependency, and container scanning.
- Markdown or a spreadsheet — assessment register and evidence tracking.

Run intentionally vulnerable applications in an isolated lab. Do not scan or test systems outside the authorized scope.

## **3.17. Practical Lab 03 — Build a unified security assessment methodology**



Practical laboratory

Intermediate



**Lab objective:** Develop a reusable assessment methodology for a web application and API, using multiple frameworks in a single assessment process.

### **3.17.1. Laboratory environment**

Use an isolated environment containing:

```
+--------------------------------------+
|          Security Workstation       |
|                                      |
|  Nmap | ZAP | Semgrep | Gitleaks     |
|  Trivy | Browser | Documentation     |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|          Isolated Lab Network        |
|                                      |
|  +-------------------------------+   |
|  |       OWASP Juice Shop        |   |
|  |                               |   |
|  |  Web Application              |   |
|  |  API Endpoints                |   |
|  |  Authentication               |   |
|  |  Business Logic               |   |
|  +-------------------------------+   |
|                                      |
+--------------------------------------+
```

Use only the designated local application and test accounts.

### **3.17.2. Lab tasks**

**Task 1 — Establish assessment governance**

Create:

- Assessment charter.
- Scope statement.
- Authorization record.
- Rules of engagement.
- Emergency stop procedure.
- Evidence-handling procedure.

**Task 2 — Create the asset inventory**

Document:

- Application name.
- Application version.
- Hostname or local address.
- Listening services.
- Application components.
- API interfaces.
- Database dependencies.
- Authentication mechanisms.
- Sensitive data categories.

**Task 3 — Select applicable frameworks**

Use the following minimum combination:

| Purpose                    | Framework                 |
| -------------------------- | ------------------------- |
| Assessment process         | PTES                      |
| Technical testing guidance | NIST SP 800-115           |
| Web testing                | OWASP WSTG                |
| Security requirements      | OWASP ASVS                |
| API risk coverage          | OWASP API Security Top 10 |
| Weakness classification    | CWE                       |
| Threat modeling            | MITRE ATT&CK              |
| Risk prioritization        | CVSS plus contextual risk |

**Task 4 — Build a requirements register**

Create at least 20 assessment requirements covering:

- Authentication.
- Authorization.
- Session management.
- Input validation.
- Cryptographic protections.
- Error handling.
- Logging.
- API security.
- Configuration.
- Dependency security.

**Task 5 — Develop test cases**

Create at least 15 test cases, each containing:

- Test ID.
- Requirement reference.
- Objective.
- Preconditions.
- Test procedure.
- Expected result.
- Actual result.
- Evidence reference.
- Status.

**Task 6 — Execute authorized tests**

Use the tools to conduct appropriate discovery, web testing, code scanning, dependency scanning, and secret detection.

**Task 7 — Prepare findings**

Document at least three hypothetical or genuinely validated findings. Clearly distinguish actual evidence from hypothetical examples.

**Task 8 — Create the final report**

Include:

- Executive summary.
- Assessment scope.
- Methodology.
- Framework mapping.
- Coverage statistics.
- Findings.
- Business impact.
- Remediation recommendations.
- Limitations.
- Retesting requirements.

### **3.17.3. Assessment templates**

The following templates can be copied into your Markdown knowledge base.

**A. Framework applicability register**

```
# Framework Applicability Register

| Framework | Version | Applicable | Reason | Owner |
|---|---|---|---|---|
| PTES | Defined baseline | Yes | Assessment methodology | Security |
| OWASP WSTG | 4.2 | Yes | Web testing | Security |
| OWASP ASVS | 5.0.0 | Yes | Application requirements | Dev/Sec |
| OWASP API Top 10 | Selected release | Yes | API assessment | Dev/Sec |
| CIS Benchmarks | Applicable release | Yes | Infrastructure | Ops |
| MITRE ATT&CK | Current reference | Yes | Threat modeling | Sec |
| PCI DSS | Applicable version | TBD | Payment scope | Compliance |
```

**B. Security test case**

```
# Security Test Case

Test ID:
Title:
Framework:
Requirement Reference:
Asset:
Environment:
Risk Category:

## Objective

## Preconditions

## Authorization

## Test Procedure

## Expected Result

## Actual Result

## Evidence References

## Status
Pass / Fail / Partial / Not Tested / Blocked / N/A

## Notes
```

**C. Evidence register**

```
# Evidence Register

| Evidence ID | Test ID | Description | Date |
|---|---|---|---|
| EV-001 | TC-001 | Authentication test result | YYYY-MM-DD |
| EV-002 | TC-002 | Authorization test result | YYYY-MM-DD |

Additional fields:
- Evidence owner
- Environment
- File location
- SHA-256 hash
- Sensitivity classification
- Collection method
- Retention requirement
```

**D. Finding register**

```
# Security Finding

Finding ID:
Title:
Affected Asset:
Environment:
Framework Reference:
CWE:
CVE: (if applicable)

## Description

## Evidence

## Technical Impact

## Business Impact

## Severity

## Root Cause

## Recommended Remediation

## Retest Procedure

## Status
Open / In Progress / Fixed / Retested / Accepted Risk
```

### **3.17.4. Completion criteria**

The laboratory is complete when you have:

- Written an assessment charter and scope.
- Documented authorization and testing restrictions.
- Created an asset inventory.
- Selected and justified applicable frameworks.
- Mapped at least 20 requirements.
- Created at least 15 test cases.
- Executed authorized tests.
- Maintained an evidence register.
- Prepared findings and remediation recommendations.
- Produced a final assessment report.
- Identified untested areas and residual risks.

## **3.18. Common mistakes when using security frameworks**

| Mistake                                                 | Why it is problematic                                                 | Better approach                                              |
| ------------------------------------------------------- | --------------------------------------------------------------------- | ------------------------------------------------------------ |
| Treating OWASP Top 10 as a complete testing methodology | It is primarily an awareness and risk-category resource               | Use WSTG and ASVS                                            |
| Treating a vulnerability scan as a penetration test     | Scanning does not establish all exploitability or business impact     | Combine automated and manual testing                         |
| Using NIST CSF as a technical test checklist            | CSF describes organizational cybersecurity outcomes                   | Use technical standards and controls for verification        |
| Using CIS Benchmarks as proof of application security   | They primarily address configuration                                  | Add application and API testing                              |
| Mapping every finding to ATT&CK                         | Not every weakness represents an observed adversary technique         | Use CWE for weaknesses and ATT&CK for behavior               |
| Using CVSS as the only priority measure                 | It does not fully capture business context or exploitation likelihood | Include exposure, criticality, EPSS, KEV and business impact |
| Reporting only passed tests                             | Untested areas disappear from the security picture                    | Report coverage and limitations                              |
| Treating N/A as Pass                                    | It conceals applicability decisions                                   | Require a documented justification                           |
| Testing without formal authorization                    | Creates legal, operational and safety risks                           | Establish scope and rules of engagement first                |
| Never retesting fixes                                   | A reported fix may not resolve the underlying weakness                | Validate remediation independently                           |

## **3.19. Knowledge assessment**

### **Conceptual questions**

1. Differentiate an assessment methodology from a security verification standard.
2. Explain the purpose of PTES.
3. How does NIST SP 800-115 support technical security assessments?
4. Differentiate OWASP WSTG and OWASP ASVS.
5. Why is OWASP API Security Top 10 insufficient as a complete API test procedure?
6. Explain the role of MASVS in mobile security assessments.
7. Describe the six functions of NIST CSF 2.0.
8. Differentiate CIS Controls and CIS Benchmarks.
9. Explain the relationship between ISO 27001 and ISO 27002.
10. Why is PCI DSS a specialized payment security framework?
11. Differentiate MITRE ATT&CK and MITRE D3FEND.
12. Explain the relationship between CWE, CVE, CVSS and EPSS.
13. What is the purpose of CAPEC?
14. How does OSSTMM differ in scope from a conventional web application test?
15. Why should an organization maintain a framework applicability register?
16. Explain the difference between test coverage and pass rate.
17. Why should `Not Tested` not be treated as `Pass`?
18. How can an organization map a security requirement into an engineering test case?
19. What is the value of threat-informed security testing?
20. How should security findings be linked to remediation and retesting?

### **Practical assignments**

1. Build a PTES-based penetration testing workflow.
2. Create an OWASP WSTG test checklist for a web application.
3. Convert 15 ASVS requirements into test cases.
4. Create an API security checklist using the OWASP API Security Top 10.
5. Build a Linux server hardening assessment based on CIS Benchmarks.
6. Map 10 organizational safeguards to NIST CSF 2.0.
7. Map five attack scenarios to relevant MITRE ATT&CK techniques.
8. Map defensive controls to relevant D3FEND concepts.
9. Create a vulnerability prioritization model using CVSS, EPSS, KEV, and asset criticality.
10. Produce a consolidated security assessment report with evidence and retest requirements.

## **3.20. Primary references and documentation**

The following are primary project or standards sources. Use their official repositories and publication pages when building a real assessment program.

### **Assessment methodologies**

- [Penetration Testing Execution Standard (PTES)](https://www.pentest-standard.org/?utm_source=chatgpt.com)

- [NIST SP 800-115 — Technical Guide to Information Security Testing and Assessment](https://csrc.nist.gov/pubs/sp/800/115/final?utm_source=chatgpt.com)&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://csrc.nist.gov\&sz=32)

  NIST Computer Security Resource Center

- [OSSTMM — Open Source Security Testing Methodology Manual](https://www.isecom.org/OSSTMM.3.pdf?utm_source=chatgpt.com)

- [CREST](https://www.crest-approved.org/?utm_source=chatgpt.com)

### **OWASP**

- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/?utm_source=chatgpt.com) — stable release 4.2; version 5.0 is under development according to the project.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://owasp.org\&sz=32)

  OWASP Foundation+1

- [OWASP ASVS](https://asvs.owasp.org/?utm_source=chatgpt.com) — stable release 5.0.0.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://asvs.owasp.org\&sz=32)

  OWASP Application Security Verification Standard

- [OWASP API Security Project](https://owasp.org/www-project-api-security/?utm_source=chatgpt.com)

- [OWASP MASVS](https://mas.owasp.org/MASVS/?utm_source=chatgpt.com)

- [OWASP Top 10](https://owasp.org/www-project-top-ten/?utm_source=chatgpt.com) — the project identifies 2025 as its latest released version.&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://owasp.org\&sz=32)

  OWASP Foundation

- [OWASP Software Assurance Maturity Model](https://owasp.org/www-project-samm/?utm_source=chatgpt.com)

### **NIST**

- [NIST Cybersecurity Framework 2.0](https://www.nist.gov/cyberframework?utm_source=chatgpt.com)&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.nist.gov\&sz=32)

  NIST+1

- [NIST SP 800-53 — Security and Privacy Controls](https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final?utm_source=chatgpt.com)

- [NIST Risk Management Framework](https://csrc.nist.gov/projects/risk-management?utm_source=chatgpt.com)

### **CIS and ISO**

- [CIS Critical Security Controls v8.1](https://www.cisecurity.org/controls/v8-1?utm_source=chatgpt.com)&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.cisecurity.org\&sz=32)

  CIS

- [CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks?utm_source=chatgpt.com)

- [ISO/IEC 27001:2022](https://www.iso.org/standard/27001?utm_source=chatgpt.com)&#x20;

  [image](https://www.google.com/s2/favicons?domain=https://www.iso.org\&sz=32)

  Information security management systems



### **Threat intelligence and vulnerability references**

- [MITRE ATT&CK](https://attack.mitre.org/?utm_source=chatgpt.com)
- [MITRE D3FEND](https://d3fend.mitre.org/?utm_source=chatgpt.com)
- [CAPEC](https://capec.mitre.org/?utm_source=chatgpt.com)
- [CWE](https://cwe.mitre.org/?utm_source=chatgpt.com)
- [CVE](https://www.cve.org/?utm_source=chatgpt.com)
- [CVSS](https://www.first.org/cvss/?utm_source=chatgpt.com)
- [EPSS](https://www.first.org/epss/?utm_source=chatgpt.com)
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?utm_source=chatgpt.com)

### **Payment security**

\- [PCI Security Standards Council](https://www.pcisecuritystandards.org/?utm_source=chatgpt.com)

## **3.21. Chapter summary**

This chapter established how to combine security methodologies, verification standards, organizational control frameworks, configuration benchmarks, and threat knowledge bases.

The most important distinctions are:

- **PTES and NIST SP 800-115:** Structure the assessment process.
- **OWASP WSTG:** Guides web application security testing.
- **OWASP ASVS:** Defines application security verification requirements.
- **OWASP API Security Top 10:** Highlights important API risk categories.
- **CIS Controls and Benchmarks:** Support organizational safeguards and technical hardening.
- **NIST CSF and ISO 27001:** Support cybersecurity governance and risk management.
- **PCI DSS:** Provides specialized payment-security requirements.
- **MITRE ATT&CK and D3FEND:** Connect adversary behavior with defensive engineering.
- **CWE, CVE, CVSS, EPSS and KEV:** Support weakness classification and vulnerability prioritization.

The key engineering principle is to create a traceable relationship between requirements, tests, evidence, findings, remediation, and retesting.

## **Volume VI — Learning progress**

**Part I — Cybersecurity Assessment and Professional Foundations**

3 of 4 chapters

75% complete

Chapter 01 — Cybersecurity Engineering and the Modern Threat Landscape

Chapter 02 — Ethical Hacking, CEH and Professional Penetration Testing

Chapter 03 — Security Assessment Methodologies and Frameworks

Chapter 04 — Security Laboratory Engineering

**Next: Chapter 04 — Security Laboratory Engineering**

We will design a professional, isolated security research environment covering virtualization, network segmentation, attacker and defender machines, vulnerable targets, cloud labs, malware-analysis isolation, logging infrastructure, snapshots, safe test data, and reproducible laboratory operations.