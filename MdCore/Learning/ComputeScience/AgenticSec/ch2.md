# **Chapter 02 — Ethical Hacking, CEH and Professional Penetration Testing**

Volume VI · Part I — Cybersecurity Assessment and Professional Foundations

**Chapter objectives**

Develop a professional understanding of ethical hacking, penetration testing, CEH concepts, security assessment methodologies, authorization, engagement management, evidence handling and professional reporting.

This chapter bridges cybersecurity theory and practical offensive security. It establishes the rules, processes and responsibilities required before conducting any security assessment.

The central principle:

> An ethical security assessment is an authorized, controlled and evidence-based evaluation of security weaknesses, conducted to improve the security of the assessed environment.

## **2.1 Understanding Ethical Hacking**

Ethical hacking is the authorized application of offensive security techniques to identify, validate and document weaknesses in systems, applications, networks and infrastructure.

An ethical hacker evaluates systems from an adversarial perspective while respecting authorization, scope, safety requirements and applicable laws.

### **2.1.1 Ethical Hacking Objectives**

- Identify security vulnerabilities.
- Discover misconfigurations.
- Evaluate authentication and authorization controls.
- Assess network and application security.
- Identify attack paths and security weaknesses.
- Evaluate security monitoring and detection.
- Validate the effectiveness of security controls.
- Recommend remediation measures.
- Retest corrected vulnerabilities.

### **2.1.2 Ethical Hacking vs Malicious Hacking**

| Attribute      | Ethical hacking              | Malicious hacking            |
| -------------- | ---------------------------- | ---------------------------- |
| Authorization  | Explicitly authorized        | Unauthorized                 |
| Objective      | Improve security             | Attacker's objective         |
| Scope          | Defined and restricted       | Self-determined              |
| Evidence       | Documented securely          | May be concealed or abused   |
| Reporting      | Formal findings              | Usually absent               |
| Data handling  | Restricted and controlled    | Potentially harmful          |
| Accountability | Contractual and professional | Often deliberately concealed |

The same technical weakness can be examined in both contexts. Authorization, intent, scope and conduct distinguish legitimate assessment from unauthorized activity.

### **2.1.3 Ethical Hacker Responsibilities**

An ethical hacker must:

1. Obtain authorization before testing.
2. Understand the approved scope.
3. Avoid unnecessary disruption.
4. Protect confidential information.
5. Preserve evidence.
6. Report findings accurately.
7. Avoid accessing unrelated information.
8. Respect third-party service boundaries.
9. Stop testing when safety conditions are violated.
10. Verify that assessment activities are properly documented.

## **2.2 Understanding CEH**

Certified Ethical Hacker (CEH) is a professional certification offered by EC-Council.

It focuses on understanding ethical hacking concepts, attack methodologies, security tools, vulnerabilities and defensive countermeasures.

CEH provides a structured foundation for understanding how security assessments are conducted.

### **2.2.1 CEH Knowledge Areas**

The CEH curriculum has traditionally covered the following domains. The exact official module structure and exam blueprint can change between versions, so always check the current official syllabus.

| Domain | Knowledge area                       |
| ------ | ------------------------------------ |
| 01     | Introduction to Ethical Hacking      |
| 02     | Footprinting and Reconnaissance      |
| 03     | Scanning Networks                    |
| 04     | Enumeration                          |
| 05     | Vulnerability Analysis               |
| 06     | System Hacking                       |
| 07     | Malware Threats                      |
| 08     | Sniffing                             |
| 09     | Social Engineering                   |
| 10     | Denial-of-Service                    |
| 11     | Session Hijacking                    |
| 12     | Evading IDS, Firewalls and Honeypots |
| 13     | Hacking Web Servers                  |
| 14     | Hacking Web Applications             |
| 15     | SQL Injection                        |
| 16     | Hacking Wireless Networks            |
| 17     | Hacking Mobile Platforms             |
| 18     | IoT and OT Hacking                   |
| 19     | Cloud Computing                      |
| 20     | Cryptography                         |

These are useful study categories, not a guarantee of the current examination's exact module names or weighting.

### **2.2.2 CEH vs Practical OffSec Learning**

CEH and hands-on penetration-testing certifications have different educational emphases.

| Aspect           | CEH                             | Practical OffSec                           |
| ---------------- | ------------------------------- | ------------------------------------------ |
| Primary emphasis | Broad ethical hacking knowledge | Applied technical skills                   |
| Theory           | Significant                     | Applied alongside practice                 |
| Tools            | Broad familiarity               | Detailed usage and integration             |
| Methodology      | Structured                      | Engagement-driven                          |
| Labs             | Depends on training pathway     | Typically central                          |
| Reporting        | Security concepts               | Practical findings and evidence            |
| Exploit research | Conceptual coverage             | Greater technical depth in advanced tracks |

A good learning strategy is to combine broad CEH knowledge with deeper hands-on laboratories.

## **2.3 Types of Security Assessments**

Security assessments are not interchangeable. Each has a different purpose, methodology and depth.

### **2.3.1 Vulnerability Assessment**

A vulnerability assessment identifies, classifies and prioritizes security weaknesses.

Typical activities:

- Asset discovery.
- Vulnerability scanning.
- Configuration assessment.
- Software version analysis.
- Risk classification.
- Remediation recommendations.

Primary question:

**What security weaknesses exist, and how serious are they?**

### **2.3.2 Penetration Testing**

Penetration testing evaluates whether identified weaknesses can be validated as security issues and what their potential impact is within the approved scope.

Typical activities:

- Reconnaissance.
- Enumeration.
- Vulnerability analysis.
- Controlled validation.
- Impact assessment.
- Evidence collection.
- Reporting.

Primary question:

**Can the suspected weakness be demonstrated, and what is its security impact?**

### **2.3.3 Security Audit**

A security audit evaluates whether systems and organizational practices comply with defined policies, standards and requirements.

Examples:

- ISO 27001 audit.
- PCI DSS assessment.
- Access control audit.
- Configuration compliance audit.
- Secure SDLC audit.

Primary question:

**Are the required security controls properly implemented and operating?**

### **2.3.4 Red Team Assessment**

A Red Team assessment evaluates an organization's ability to prevent, detect and respond to realistic adversarial behavior.

It is generally broader and more objective-driven than a conventional penetration test.

### **2.3.5 Purple Team Assessment**

A Purple Team assessment combines offensive simulation with defensive detection validation.

The goal is to improve detection coverage and response effectiveness.

### **2.3.6 Security Assessment Comparison**

| Assessment               | Primary focus                       | Typical output               |
| ------------------------ | ----------------------------------- | ---------------------------- |
| Vulnerability assessment | Weakness identification             | Vulnerability report         |
| Penetration test         | Security impact validation          | Penetration-testing report   |
| Security audit           | Control and compliance verification | Audit findings               |
| Red Team                 | Adversarial resilience              | Campaign assessment          |
| Blue Team assessment     | Detection and response              | Defensive assessment         |
| Purple Team              | Control and detection improvement   | Validation report            |
| Architecture review      | Design weaknesses                   | Architecture recommendations |
| Source-code review       | Implementation weaknesses           | Code security findings       |

## **2.4 Types of Penetration Testing**

### **2.4.1 Black-Box Testing**

The tester begins with little or no internal information about the target environment.

Characteristics:

- External perspective.
- Limited prior knowledge.
- Discovery-oriented assessment.
- Simulates an outsider's visibility.

Advantages:

- Evaluates externally observable exposure.
- Tests discovery and monitoring capabilities.

Limitations:

- Limited visibility.
- May not cover deeper internal weaknesses.
- Can require more assessment time.

### **2.4.2 White-Box Testing**

The tester receives extensive information about the target environment.

Information may include:

- Source code.
- Architecture diagrams.
- API documentation.
- Network topology.
- Configuration files.
- Test accounts.
- Security policies.

Advantages:

- Deep technical coverage.
- Better assessment efficiency.
- Detailed code and architecture evaluation.

Limitations:

- Does not necessarily reproduce an external attacker's initial knowledge.
- Depends on the quality and completeness of supplied information.

### **2.4.3 Grey-Box Testing**

The tester receives partial information or limited access.

Examples:

- Authenticated application testing.
- Limited network documentation.
- User-level credentials.
- Partial API specifications.

Grey-box assessments are particularly useful for evaluating authenticated application functionality and realistic user-level security boundaries.

### **2.4.4 Testing Model Comparison**

| Attribute        | Black-box            | Grey-box              | White-box                      |
| ---------------- | -------------------- | --------------------- | ------------------------------ |
| Prior knowledge  | Minimal              | Partial               | Extensive                      |
| Credentials      | Usually none         | Limited               | Often provided                 |
| Source code      | No                   | Sometimes             | Usually available              |
| Assessment depth | External perspective | Mixed                 | Deep                           |
| Typical use      | External assessments | Authenticated testing | Internal security verification |

## **2.5 Penetration Testing Methodologies**

Professional assessments should follow established methodologies rather than ad hoc tool execution.

### **2.5.1 PTES**

Penetration Testing Execution Standard (PTES) provides a structured penetration-testing framework.

Its seven major phases are:

1. Pre-engagement interactions.
2. Intelligence gathering.
3. Threat modeling.
4. Vulnerability analysis.
5. Exploitation.
6. Post-exploitation.
7. Reporting.

The methodology provides a useful engagement structure.

### **2.5.2 OWASP Testing Guide**

OWASP Web Security Testing Guide focuses on web application security testing.

Its coverage includes:

- Information gathering.
- Configuration and deployment management.
- Identity management.
- Authentication.
- Authorization.
- Session management.
- Input validation.
- Error handling.
- Cryptography.
- Business logic.
- Client-side security.
- API-related testing.

### **2.5.3 NIST SP 800-115**

NIST SP 800-115 provides technical guidance for information security testing and assessment.

It covers:

- Assessment planning.
- Testing techniques.
- Security assessment execution.
- Analysis.
- Mitigation strategies.

### **2.5.4 OSSTMM**

The Open Source Security Testing Methodology Manual provides a structured approach to security testing across operational channels.

Its broad coverage includes:

- Human security.
- Physical security.
- Wireless communications.
- Telecommunications.
- Data networks.

### **2.5.5 Methodology Comparison**

| Framework       | Main specialization                        |
| --------------- | ------------------------------------------ |
| PTES            | Penetration-testing lifecycle              |
| OWASP WSTG      | Web application testing                    |
| OWASP ASVS      | Application security verification          |
| NIST SP 800-115 | Technical security assessment              |
| OSSTMM          | Operational security testing               |
| MITRE ATT&CK    | Adversary behavior modeling                |
| CREST           | Professional security assessment practices |

These frameworks can be combined according to the engagement objectives.

## **2.6 Professional Penetration Testing Lifecycle**

A professional penetration test follows a controlled lifecycle.

```
               01. PRE-ENGAGEMENT
                       |
                       v
               02. AUTHORIZATION
                       |
                       v
               03. SCOPE DEFINITION
                       |
                       v
               04. RECONNAISSANCE
                       |
                       v
               05. ENUMERATION
                       |
                       v
               06. VULNERABILITY ANALYSIS
                       |
                       v
               07. CONTROLLED VALIDATION
                       |
                       v
               08. IMPACT ASSESSMENT
                       |
                       v
               09. EVIDENCE COLLECTION
                       |
                       v
               10. REPORTING
                       |
                       v
               11. REMEDIATION
                       |
                       v
               12. RETESTING
                       |
                       v
               13. CLOSURE
```

### **2.6.1 Pre-Engagement**

Before starting an assessment, establish:

- Business objectives.
- Assessment purpose.
- Stakeholders.
- Testing methodology.
- Environment details.
- Available resources.
- Testing dates.
- Communication channels.
- Expected deliverables.

### **2.6.2 Authorization**

Written authorization is mandatory before conducting security testing.

Authorization should establish:

- Who is conducting the assessment.
- Who owns or controls the systems.
- Which systems are authorized.
- Which activities are permitted.
- Which activities are prohibited.
- When authorization begins and ends.
- Who can suspend the assessment.

Authorization from an application owner does not automatically authorize testing third-party infrastructure, cloud provider systems or external integrations.

### **2.6.3 Scope Definition**

Scope defines the exact boundaries of the assessment.

Example:

| Asset                     | Environment | Scope              |
| ------------------------- | ----------- | ------------------ |
| Web application           | UAT         | Included           |
| REST API                  | UAT         | Included           |
| Database                  | UAT         | Limited, read-only |
| Production payment switch | Production  | Excluded           |
| Third-party bank API      | External    | Excluded           |
| Developer workstation     | Internal    | Excluded           |

### **2.6.4 Assessment Execution**

Execution follows the agreed methodology.

The tester should maintain:

- Activity logs.
- Tool versions.
- Testing timestamps.
- Target identifiers.
- Findings.
- Evidence references.
- Validation results.
- Deviations from the approved plan.

### **2.6.5 Closure**

At the end of an engagement:

- Stop testing.
- Remove temporary assessment artifacts.
- Restore approved test changes.
- Revoke temporary credentials.
- Securely transfer reports.
- Confirm evidence retention or deletion requirements.
- Document unresolved findings.
- Conduct a closing meeting.

## **2.7 Rules of Engagement (RoE)**

Rules of Engagement are formal instructions governing how an assessment must be conducted.

They establish the boundaries between authorized security testing and unacceptable activity.

### **2.7.1 Essential RoE Components**

| Component           | Description                           |
| ------------------- | ------------------------------------- |
| Engagement identity | Assessment name and reference         |
| Authorization       | Approving authority                   |
| Scope               | Approved assets and systems           |
| Exclusions          | Prohibited assets and activities      |
| Assessment window   | Approved dates and hours              |
| Testing source      | Approved tester IPs and identities    |
| Methodology         | Applicable testing standards          |
| Tool restrictions   | Permitted and prohibited tools        |
| Data handling       | Confidentiality and evidence handling |
| Safety              | System stability requirements         |
| Communication       | Contacts and escalation               |
| Emergency stop      | Suspension conditions                 |
| Reporting           | Findings and deliverables             |
| Retention           | Evidence retention and deletion       |
| Closure             | Restoration and sign-off              |

### **2.7.2 Prohibited or Restricted Activities**

Depending on the engagement, activities may be completely prohibited or require explicit additional approval:

- Destructive testing.
- Denial-of-service testing.
- Production data modification.
- Uncontrolled password auditing.
- Social engineering.
- Physical security testing.
- Third-party infrastructure testing.
- Malware deployment.
- Persistence testing.
- Testing involving customer data.

### **2.7.3 Emergency Stop Conditions**

Testing must stop when:

- Production services become unstable.
- Unexpected data exposure occurs.
- Customer information is accessed outside authorization.
- A third-party system is affected.
- An unexpected security incident is detected.
- An assessment exceeds its authorized scope.
- The designated engagement controller requests suspension.

## **2.8 Legal, Ethical and Professional Considerations**

Security testing must comply with applicable laws and contractual requirements.

Relevant legal and regulatory considerations vary by jurisdiction.

For engagements involving Nepal, consider:

- Electronic Transactions Act, 2063.
- Applicable cybercrime and criminal law provisions.
- Privacy Act, 2075.
- Privacy Rules, 2077.
- Nepal Rastra Bank requirements where financial institutions or payment services are involved.
- Contractual confidentiality and data-processing obligations.
- Third-party hosting and cloud-provider terms.

For international engagements, applicable privacy, data protection and computer misuse laws may also apply.

### **2.8.1 Ethical Responsibilities**

Professional security practitioners should:

- Avoid unauthorized access.
- Avoid unnecessary data collection.
- Minimize operational disruption.
- Protect customer and business information.
- Disclose findings responsibly.
- Avoid overstating vulnerabilities.
- Maintain technical competence.
- Preserve assessment confidentiality.

### **2.8.2 Responsible Disclosure**

Responsible disclosure involves communicating security vulnerabilities to the appropriate vendor or system owner in a controlled manner.

A typical process:

```
       VULNERABILITY DISCOVERY
                 |
                 v
         TECHNICAL VALIDATION
                 |
                 v
         RESPONSIBLE NOTIFICATION
                 |
                 v
          VENDOR ACKNOWLEDGMENT
                 |
                 v
            REMEDIATION
                 |
                 v
           RETESTING
                 |
                 v
         DISCLOSURE DECISION
```

Follow the relevant disclosure policy and agreed timelines. Do not publicly disclose sensitive details prematurely.

## **2.9 Security Assessment Planning**

A professional assessment requires planning across technical and operational dimensions.

### **2.9.1 Assessment Types by Environment**

| Environment | Typical focus                                         |
| ----------- | ----------------------------------------------------- |
| Development | Secure coding, SAST, dependency security              |
| QA          | Functional security validation                        |
| UAT         | Business workflows, access control, API security      |
| Staging     | Production-like configuration and deployment security |
| Production  | Carefully controlled, explicitly approved assessment  |

Production testing requires additional safeguards because testing may affect real users, financial transactions and operational availability.

### **2.9.2 Application Assessment Planning**

For a web application, identify:

- Application URLs.
- User roles.
- Authentication mechanisms.
- API endpoints.
- Database dependencies.
- Third-party integrations.
- File upload functions.
- Administrative interfaces.
- Sensitive business workflows.
- Logging and monitoring mechanisms.

### **2.9.3 Assessment Coverage Matrix**

| Domain             | Example assessment coverage                |
| ------------------ | ------------------------------------------ |
| Authentication     | Login, MFA, password reset                 |
| Authorization      | Role and object-level permissions          |
| Session management | Cookies, expiration, invalidation          |
| Input validation   | Injection and validation weaknesses        |
| API security       | Authentication, authorization, rate limits |
| Business logic     | Transaction and workflow manipulation      |
| Cryptography       | Transport and storage protection           |
| Configuration      | Headers, TLS, exposed services             |
| Infrastructure     | OS, network and service configuration      |
| Logging            | Security events and auditability           |

## **2.10 Evidence Collection and Management**

Evidence supports the technical accuracy and credibility of security findings.

### **2.10.1 Types of Security Evidence**

- Screenshots.
- HTTP request and response records.
- Application logs.
- Network packet captures.
- Scanner output.
- Configuration extracts.
- Source-code references.
- File hashes.
- System event logs.
- Reproducible test results.

### **2.10.2 Evidence Integrity**

Evidence should be protected against accidental or unauthorized modification.

Common techniques:

- SHA-256 hashing.
- Restricted evidence storage.
- Timestamp recording.
- Access logging.
- Read-only archives.
- Chain-of-custody documentation.

Example evidence manifest:

```
Assessment ID : PT-2026-001
Finding ID    : WEB-001
Evidence ID   : EV-001
Asset         : UAT Web Application
Timestamp     : 2026-12-18T10:30:00+05:45
Evidence Type : HTTP Request/Response
File          : EV-001.txt
Hash          : SHA256:<calculated-hash>
Collected By  : Authorized Assessor
Classification: Confidential
```

The hash must be calculated from the actual evidence file. Never use placeholder hashes as evidence of integrity.

### **2.10.3 Chain of Custody**

Chain of custody documents who collected, handled, transferred, accessed and stored evidence.

This is particularly important in incident investigations, forensic examinations and legally sensitive assessments.

## **2.11 Vulnerability Classification and Finding Quality**

A penetration-testing report should distinguish genuine vulnerabilities from observations, informational issues and false positives.

### **2.11.1 Finding Classification**

| Classification | Meaning                                         |
| -------------- | ----------------------------------------------- |
| Critical       | Severe security impact requiring urgent action  |
| High           | Significant risk                                |
| Medium         | Meaningful security weakness                    |
| Low            | Limited impact or exploitability                |
| Informational  | Security observation or improvement opportunity |
| False positive | Reported issue not substantiated by validation  |

### **2.11.2 Finding Structure**

Each security finding should contain:

1. Finding ID.
2. Title.
3. Affected asset.
4. Severity.
5. Description.
6. Technical details.
7. Evidence.
8. Reproduction conditions.
9. Security impact.
10. Root cause.
11. Recommended remediation.
12. References.
13. Retest status.

### **2.11.3 Example Finding**

**Finding ID:** API-001

**Title:** Insufficient Object-Level Authorization

**Severity:** High (illustrative; final severity requires contextual assessment)

**Description:**

An API endpoint does not sufficiently enforce ownership authorization when retrieving an object.

**Potential impact:**

An authenticated user may be able to access information belonging to another user.

**Root cause:**

The application relies on authentication but does not adequately validate the relationship between the requesting identity and the requested object.

**Recommended remediation:**

- Enforce object-level authorization on the server.
- Verify ownership and tenant boundaries.
- Apply centralized authorization policies.
- Add negative authorization tests.
- Record relevant access-control failures.

**Retest criteria:**

A user must not be able to access another user's object by changing the object identifier.

## **2.12 Security Assessment Reporting**

Reporting is one of the most important professional penetration-testing responsibilities.

A good assessment report communicates both technical findings and business impact.

### **2.12.1 Executive Summary**

Intended audience:

- CTO.
- CIO.
- CISO.
- COO.
- Department heads.
- Business owners.

Include:

- Assessment purpose.
- Scope.
- Overall security posture.
- Major risks.
- Business implications.
- Critical findings.
- Remediation priorities.

### **2.12.2 Technical Report**

Intended audience:

- Developers.
- Security engineers.
- System administrators.
- Network engineers.
- QA.
- Operations.

Include:

- Methodology.
- Scope.
- Tools and versions.
- Testing conditions.
- Detailed findings.
- Evidence.
- Reproduction conditions.
- Technical remediation.
- Retesting results.

### **2.12.3 Recommended Report Structure**

```
PENETRATION TEST REPORT
|
+-- 01. Document Control
+-- 02. Executive Summary
+-- 03. Assessment Objectives
+-- 04. Scope and Exclusions
+-- 05. Methodology
+-- 06. Testing Environment
+-- 07. Tools and Technologies
+-- 08. Overall Risk Summary
+-- 09. Detailed Findings
|     |
|     +-- Critical
|     +-- High
|     +-- Medium
|     +-- Low
|     +-- Informational
|
+-- 10. Evidence and Validation
+-- 11. Remediation Recommendations
+-- 12. Retesting Results
+-- 13. Limitations
+-- 14. Conclusion
+-- 15. Appendices
```

## **2.13 Professional Open-Source Toolchain**

Tools are selected according to the assessment objective and approved scope.

| Tool                         | Purpose                                             |
| ---------------------------- | --------------------------------------------------- |
| Kali Linux                   | Security testing environment                        |
| Nmap                         | Network discovery                                   |
| OWASP ZAP                    | Web application security testing                    |
| Wireshark                    | Network traffic analysis                            |
| Greenbone Community Edition  | Vulnerability management                            |
| Nuclei                       | Template-based vulnerability detection              |
| Metasploit Framework         | Security validation and research in controlled labs |
| Burp Suite Community Edition | Manual web application testing                      |
| Semgrep                      | Source-code security analysis                       |
| Gitleaks                     | Secret detection                                    |
| Wazuh                        | Security monitoring                                 |
| TheHive                      | Incident management                                 |
| Dradis CE                    | Assessment collaboration and reporting              |

Official repositories and documentation:

- [Kali Linux Documentation](https://www.kali.org/docs/?utm_source=chatgpt.com)
- [Nmap Reference Guide](https://nmap.org/book/?utm_source=chatgpt.com)
- [OWASP ZAP Documentation](https://www.zaproxy.org/docs/?utm_source=chatgpt.com)
- [Greenbone Documentation](https://greenbone.github.io/docs/?utm_source=chatgpt.com)
- [ProjectDiscovery Documentation](https://docs.projectdiscovery.io/?utm_source=chatgpt.com)
- [Metasploit Documentation](https://docs.metasploit.com/?utm_source=chatgpt.com)
- [Semgrep Documentation](https://semgrep.dev/docs/?utm_source=chatgpt.com)
- [Wazuh Documentation](https://documentation.wazuh.com/?utm_source=chatgpt.com)

## **2.14 Practical Laboratory — Professional Assessment Preparation**

This laboratory focuses on the planning and governance of an authorized security assessment before performing technical testing.

Beginner practical

### **Lab 01 — Create a Penetration Testing Engagement**

**Objective:** Prepare a professional assessment plan for an intentionally vulnerable web application in an isolated laboratory.

Suggested target: OWASP Juice Shop.

[SC 100: Installing the OWASP Juice Shop in the Cloud (25 pts)](https://images.openai.com/static-rsc-4/k_Dl7fWt_y7VUp3r7CVFXKp-XzAGGdfPVktznbG9gGHh22JnD0-WdNvcRVDKqpAie1h3wWalZ_s2boQfw8NWtT7qVe1hOIw7ooPkZQ1Luw-Px2I1jpFXSoOic5sl8GUpRO8Wvn5HLvKgRAmNPJdKhjOK2CZ6is9fNHq_nV0HdmA?purpose=inline)

[# 5 Install OWASP Juice Shop on Kali Linux — Guide for Burp Suite | by Piyush Kumawat (securitycipher) | Medium](https://images.openai.com/static-rsc-4/jN_hqhIVNUy84lFcZAPae_ANwXZr3neI8ZyFwa6OR_mz9wbSDMzHEwF1yB8wYMtx8-94F6B78K7-1z_RPf3gwMzUwup05ZB395ZG4sqViu37MlgJNcXJEy6ICB89t1uxs4MnCFpEeoC_4fQYZqx2Xsp157r0Ry5vQ98kl5Gse_w?purpose=inline)

[OWASP Juice Shop. This room uses the Juice Shop… | by Ayush Bagde | Medium](https://images.openai.com/static-rsc-4/HR8J21Wgidp6MxdtOlqAeRURO-2od6yG-0kf2CfbvIyz4WHy9lKkgvSFlaB7N4dyjvC-UD6Y1sxJLSYFr2qkosty7KgN4F4p9UoC8t08kF-eOF6W5YwDPSrKSBX8VPrKi5JF0jQ0AZ0bvF7gqrkgUzkhwBLT7QjwzRgNKAi-9hs?purpose=inline)

6

Official project: [OWASP Juice Shop GitHub repository](https://github.com/juice-shop/juice-shop?utm_source=chatgpt.com).

**Step 1 — Define the engagement**

```
Engagement Name:
    Web Application Security Assessment

Assessment Type:
    Grey-Box Penetration Test

Target:
    Local OWASP Juice Shop

Environment:
    Isolated Docker Laboratory

Authorization:
    Local system owner

Testing Scope:
    Application hosted in the laboratory

Excluded:
    External systems
    Third-party services
    Production environments

Deliverables:
    Assessment plan
    Vulnerability register
    Evidence package
    Technical report
    Remediation recommendations
```

**Step 2 — Create an asset inventory**

| Asset ID | Asset        | Type            | Environment |
| -------- | ------------ | --------------- | ----------- |
| AS-001   | Juice Shop   | Web application | Local lab   |
| AS-002   | Docker host  | Infrastructure  | Local lab   |
| AS-003   | Test browser | Client          | Local lab   |

**Step 3 — Create a risk register**

| Risk                           | Likelihood | Impact | Priority |
| ------------------------------ | ---------- | ------ | -------- |
| Unauthorized object access     | Medium     | High   | High     |
| Weak session management        | Medium     | Medium | Medium   |
| Insecure configuration         | Low        | Medium | Low      |
| Sensitive information exposure | Medium     | High   | High     |

These are hypothetical planning examples, not confirmed findings.

**Step 4 — Prepare a rules-of-engagement document**

Define the authorized target, testing window, permitted test types, excluded activities, communication contacts and emergency-stop conditions.

**Step 5 — Create an evidence register**

Create a spreadsheet or Markdown file recording finding IDs, evidence IDs, timestamps, file hashes and validation status.

**Step 6 — Prepare a report template**

Use the report structure in Section 2.12.

### **Lab deliverables**

```
lab-01-professional-assessment/
|
+-- engagement-charter.md
+-- authorization-record.md
+-- scope.md
+-- rules-of-engagement.md
+-- asset-inventory.md
+-- risk-register.md
+-- evidence-register.md
+-- report-template.md
+-- lessons-learned.md
```

## **2.15 Knowledge Assessment**

### **A. Theoretical Questions**

1. Define ethical hacking and explain its objectives.
2. Differentiate ethical hacking and malicious hacking.
3. Explain the major CEH knowledge domains.
4. Compare CEH and practical penetration-testing learning.
5. Differentiate vulnerability assessment, penetration testing and security auditing.
6. Explain Red Team, Blue Team and Purple Team assessments.
7. Compare black-box, grey-box and white-box testing.
8. Explain PTES and its seven phases.
9. What is the OWASP Web Security Testing Guide?
10. Explain NIST SP 800-115.
11. What is a Rules of Engagement document?
12. Explain authorization and scope boundaries.
13. Why are third-party systems a special consideration?
14. What is evidence integrity?
15. Explain chain of custody.
16. What should trigger an emergency stop?
17. Differentiate executive and technical reports.
18. Explain responsible disclosure.
19. How should production security assessments differ from laboratory assessments?
20. Why must agentic penetration-testing systems enforce independent authorization and scope controls?

### **B. Practical Assignments**

| ID  | Assignment                                              | Deliverable   |
| --- | ------------------------------------------------------- | ------------- |
| P01 | Prepare an engagement charter                           | Markdown      |
| P02 | Define a testing scope                                  | Markdown      |
| P03 | Create a Rules of Engagement document                   | Markdown      |
| P04 | Prepare an asset inventory                              | Markdown/CSV  |
| P05 | Create a risk register                                  | Markdown/CSV  |
| P06 | Design an evidence-management system                    | Markdown      |
| P07 | Prepare a technical report template                     | Markdown      |
| P08 | Prepare an executive summary template                   | Markdown      |
| P09 | Compare PTES, OWASP WSTG and NIST 800-115               | Markdown      |
| P10 | Design an agentic assessment authorization architecture | ASCII diagram |

## **2.16 References and Further Learning**

1. [EC-Council — Certified Ethical Hacker](https://www.eccouncil.org/train-certify/certified-ethical-hacker-ceh/?utm_source=chatgpt.com)
2. [Penetration Testing Execution Standard](https://pentest-standard.readthedocs.io/?utm_source=chatgpt.com)
3. [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/?utm_source=chatgpt.com)
4. [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/?utm_source=chatgpt.com)
5. [NIST SP 800-115](https://csrc.nist.gov/pubs/sp/800/115/final?utm_source=chatgpt.com)
6. [CREST](https://www.crest-approved.org/?utm_source=chatgpt.com)
7. [OffSec Training](https://www.offsec.com/?utm_source=chatgpt.com)
8. [PortSwigger Web Security Academy](https://portswigger.net/web-security?utm_source=chatgpt.com)
9. [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/?utm_source=chatgpt.com)
10. [FIRST CVSS](https://www.first.org/cvss/?utm_source=chatgpt.com)

Chapter 02 complete

## **Progress tracker**

**Part I — Professional Foundations**

# **2/4**

1\. Cybersecurity Engineering

Complete

2\. Ethical Hacking and CEH

Complete

3\. Security Assessment Methodologies

Next

4\. Security Laboratory Engineering

Pending

**Next chapter: 03 — Security Assessment Methodologies and Frameworks**

We will study PTES, OWASP WSTG, ASVS, NIST, OSSTMM, CREST, MITRE ATT&CK, D3FEND and CIS Controls in depth, including how to combine them into a practical, repeatable professional security assessment methodology.