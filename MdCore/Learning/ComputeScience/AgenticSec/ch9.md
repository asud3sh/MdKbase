# **Volume VI — Agentic Security Engineering, Advanced OffSec & Autonomous Cyber Defense**

# **Chapter 09 — Intelligence Gathering and Open-Source Intelligence (OSINT)**

**Part III — Reconnaissance, Enumeration and Attack Surface Management**

## **9.1. Introduction to intelligence gathering**

Intelligence gathering is the process of collecting, validating, correlating, and interpreting information about an organization, infrastructure, technology environment, individuals in an authorized assessment context, and potential security threats.

It is one of the earliest activities in security assessments and penetration testing.

The objective is not simply to collect information. It is to convert information into actionable security knowledge.

### **9.1.1. Information versus intelligence**

| Concept                 | Description                                             |
| ----------------------- | ------------------------------------------------------- |
| Data                    | Raw observations                                        |
| Information             | Organized and contextualized data                       |
| Intelligence            | Analyzed information that supports decisions            |
| Actionable intelligence | Intelligence connected to a practical security decision |

Example:

- Data: `example.com` resolves to an IP address.
- Information: The IP belongs to a cloud hosting provider.
- Intelligence: The organization appears to use a cloud-hosted web environment.
- Actionable intelligence: Include the verified domain and associated cloud asset in an authorized attack-surface inventory.

### **9.1.2. Intelligence gathering lifecycle**

```
             REQUIREMENTS
                  |
                  v
             COLLECTION
                  |
                  v
             PROCESSING
                  |
                  v
              ANALYSIS
                  |
                  v
            CORRELATION
                  |
                  v
             VALIDATION
                  |
                  v
           INTELLIGENCE
              REPORT
                  |
                  v
             DECISIONS
                  |
                  v
             FEEDBACK
```

The process is iterative. New findings may create additional intelligence requirements.

## **9.2. OSINT fundamentals**

**Open-Source Intelligence (OSINT)** is the collection and analysis of information from publicly accessible or otherwise lawfully available sources.

OSINT is used in:

- Cybersecurity assessments.
- Threat intelligence.
- Brand protection.
- Fraud investigation.
- Digital investigations.
- Attack-surface discovery.
- Incident response.
- Security architecture reviews.
- Risk assessment.

Publicly accessible does not automatically mean unrestricted to collect, retain, republish, or process. Privacy, contractual, legal, and organizational requirements still apply.

### **9.2.1. OSINT versus other intelligence disciplines**

| Discipline | Description               |
| ---------- | ------------------------- |
| OSINT      | Open-source information   |
| HUMINT     | Human intelligence        |
| SIGINT     | Signals intelligence      |
| GEOINT     | Geospatial intelligence   |
| TECHINT    | Technical intelligence    |
| FININT     | Financial intelligence    |
| CYBINT     | Cyber intelligence        |
| SOCMINT    | Social-media intelligence |

These disciplines may overlap. This volume focuses on cybersecurity-oriented OSINT.

### **9.2.2. OSINT objectives in cybersecurity**

An authorized OSINT assessment may identify:

1. Publicly exposed domains.
2. Subdomains.
3. Public IP address ranges.
4. DNS infrastructure.
5. Certificate information.
6. Public web applications.
7. Technology stacks.
8. Public repositories.
9. Exposed documentation.
10. Public cloud storage references.
11. Leaked organizational credentials reported through legitimate intelligence sources.
12. Third-party service dependencies.
13. Publicly documented vulnerabilities.
14. Historical infrastructure changes.
15. Organizational technology relationships.

Sensitive personal information should not be collected merely because it is technically discoverable.

## **9.3. Passive, active and semi-passive reconnaissance**

Reconnaissance techniques can be classified according to how they interact with target infrastructure.

### **9.3.1. Passive reconnaissance**

Passive reconnaissance uses information already available from public or authorized sources without directly probing the target infrastructure.

Examples:

- Search-engine research.
- Public DNS records.
- Certificate Transparency logs.
- Public code repositories.
- Public documentation.
- Internet registries.
- Public vulnerability databases.
- Historical web archives.
- Public threat intelligence feeds.

Advantages:

- Minimal direct interaction.
- Lower operational impact.
- Useful for initial assessment.
- Often suitable before active testing authorization.

Limitations:

- Data may be stale.
- Findings may be incomplete.
- Third-party information may be inaccurate.
- Public records may not reflect current infrastructure.

### **9.3.2. Active reconnaissance**

Active reconnaissance directly interacts with the target environment.

Examples:

- DNS queries.
- HTTP requests.
- Port discovery.
- Service identification.
- TLS handshake inspection.
- Authorized web crawling.
- Approved vulnerability scanning.

Active reconnaissance requires explicit scope and authorization.

### **9.3.3. Semi-passive reconnaissance**

Semi-passive reconnaissance involves limited or indirect interaction, often designed to resemble ordinary service usage.

Examples include:

- Controlled HTTP requests.
- Low-rate DNS queries.
- Limited website crawling.
- Public endpoint verification.

It should not be treated as inherently harmless. It still generates traffic and may affect monitoring systems or service availability.

### **9.3.4. Comparison**

| Property                  | Passive                                  | Semi-passive | Active       |
| ------------------------- | ---------------------------------------- | ------------ | ------------ |
| Direct target interaction | Usually none                             | Limited      | Direct       |
| Operational impact        | Low                                      | Usually low  | Variable     |
| Data freshness            | Variable                                 | Better       | Often higher |
| Authorization             | Required according to source and context | Required     | Required     |
| Typical stage             | Initial intelligence                     | Verification | Assessment   |

## **9.4. OSINT collection requirements and planning**

A professional assessment starts with intelligence requirements.

Without defined requirements, OSINT can become uncontrolled information collection.

### **9.4.1. Define the assessment scope**

A legitimate assessment should specify:

- Organization or asset owner.
- Approved domains.
- Approved subsidiaries.
- Approved IP ranges.
- Approved applications.
- Third-party exclusions.
- Collection period.
- Permitted sources.
- Prohibited information categories.
- Data retention requirements.
- Reporting audience.

### **9.4.2. Intelligence requirement examples**

| Requirement                | Example question                                                |
| -------------------------- | --------------------------------------------------------------- |
| Domain intelligence        | What domains are officially associated with the organization?   |
| DNS intelligence           | Which authoritative DNS providers are used?                     |
| Certificate intelligence   | Which publicly visible certificates reference approved domains? |
| Technology intelligence    | What technologies are publicly identified?                      |
| Repository intelligence    | Are official repositories exposing configuration or secrets?    |
| Cloud intelligence         | Are public resources referenced by official infrastructure?     |
| Vulnerability intelligence | Are known vulnerabilities relevant to identified technologies?  |
| Third-party intelligence   | Which external service providers are dependencies?              |

### **9.4.3. Collection plan**

For each requirement, record:

- Source.
- Collection method.
- Date and time.
- Expected output.
- Confidence level.
- Validation method.
- Data sensitivity.
- Authorization basis.

## **9.5. Domain and DNS intelligence**

Domain intelligence is one of the most valuable areas of technical OSINT.

### **9.5.1. Domain registration intelligence**

Domain registration information may provide:

- Registrar.
- Registration date.
- Expiration date.
- Nameservers.
- Domain status.
- Registration organization, where publicly available.
- DNSSEC status.

WHOIS data availability and detail vary due to privacy protections, registry policies, and registrar practices.

### **9.5.2. RDAP**

Registration Data Access Protocol (RDAP) is a standardized protocol for accessing domain and IP registration information.

It is designed as a modern alternative to traditional WHOIS services.

Official reference: [ICANN RDAP information](https://www.icann.org/rdap?utm_source=chatgpt.com).

### **9.5.3. DNS record types**

| Record | Purpose                           |
| ------ | --------------------------------- |
| A      | IPv4 address                      |
| AAAA   | IPv6 address                      |
| CNAME  | Canonical name alias              |
| MX     | Mail exchange                     |
| NS     | Nameserver                        |
| TXT    | Text metadata and policy records  |
| SOA    | Zone authority information        |
| PTR    | Reverse DNS                       |
| CAA    | Permitted certificate authorities |
| SRV    | Service location                  |
| DS     | DNSSEC delegation signer          |
| DNSKEY | DNSSEC public key                 |

### **9.5.4. DNS architecture**

```
                 CLIENT
                    |
                    v
             RECURSIVE RESOLVER
                    |
                    v
                ROOT DNS
                    |
                    v
              TLD NAME SERVER
                    |
                    v
             AUTHORITATIVE DNS
                    |
                    v
               DNS RESPONSE
                    |
                    v
                 CLIENT
```

### **9.5.5. DNS intelligence applications**

DNS information can help identify:

- Public service infrastructure.
- Email service providers.
- Cloud hosting providers.
- CDN dependencies.
- Authentication services.
- Legacy infrastructure.
- Misconfigured records.
- DNSSEC adoption.
- Certificate authority restrictions.

### **9.5.6. Useful tools**

| Tool           | Purpose                  |
| -------------- | ------------------------ |
| `dig`          | DNS queries              |
| `host`         | DNS lookup               |
| `nslookup`     | DNS lookup               |
| `whois`        | Registration information |
| `rdap` clients | Registration data        |
| DNSViz         | DNSSEC analysis          |
| dnspython      | Python DNS automation    |

Example:

```
dig example.com A
dig example.com AAAA
dig example.com MX
dig example.com NS
dig example.com TXT
dig example.com CAA
```

These examples query a public example domain. In an assessment, use only approved domains.

## **9.6. Subdomain intelligence**

Organizations frequently operate multiple subdomains for different applications and services.

Examples:

```
example.com
|
+-- www.example.com
+-- api.example.com
+-- auth.example.com
+-- mail.example.com
+-- portal.example.com
+-- staging.example.com
+-- dev.example.com
+-- vpn.example.com
+-- status.example.com
```

Subdomains can reveal application boundaries, technology environments, and infrastructure relationships.

### **9.6.1. Subdomain discovery methods**

**Passive methods:**

- Certificate Transparency.
- Search engines.
- Public DNS datasets.
- Public repositories.
- Historical DNS datasets.
- Passive DNS intelligence providers.

**Active methods:**

- Approved DNS resolution.
- Controlled wordlist-based discovery.
- DNS zone-transfer testing where explicitly authorized.
- DNS record validation.

### **9.6.2. Certificate Transparency**

Certificate Transparency (CT) provides publicly auditable logs of issued TLS certificates.

CT data can reveal domain names included in certificate records.

This can help discover:

- Previously unknown subdomains.
- New application names.
- Certificate issuance patterns.
- Certificate misissuance indicators.
- Unexpected certificate authorities.

Useful resource:

[crt.sh — Certificate Transparency search](https://crt.sh/?utm_source=chatgpt.com).

Important limitations:

- CT does not contain every DNS record.
- A certificate may list multiple hostnames.
- Historical entries may refer to retired systems.
- A hostname appearing in a certificate does not prove that the service is currently active.

### **9.6.3. Subdomain discovery tools**

| Tool              | Purpose                        |
| ----------------- | ------------------------------ |
| Amass             | Attack-surface discovery       |
| Subfinder         | Passive subdomain discovery    |
| Findomain         | Domain intelligence            |
| assetfinder       | Domain and subdomain discovery |
| dnsx              | DNS resolution and validation  |
| OWASP Amass Intel | Domain intelligence workflows  |

Use these tools only against domains within an approved assessment scope. Public data providers may have their own usage policies and API restrictions.

## **9.7. IP address and network intelligence**

IP intelligence helps identify infrastructure ownership, routing relationships, and hosting dependencies.

### **9.7.1. IP address intelligence**

Useful attributes include:

- IPv4 or IPv6 address.
- Autonomous System Number (ASN).
- Organization.
- Network prefix.
- Regional Internet Registry.
- Country-level registration data.
- Routing information.
- Reverse DNS.
- Hosting provider.
- Cloud provider.
- Known service relationships.

### **9.7.2. Autonomous System Number**

An ASN identifies a network participating in inter-domain routing.

An organization may use multiple networks or rely on hosting and transit providers.

### **9.7.3. BGP fundamentals**

Border Gateway Protocol (BGP) exchanges routing information between autonomous systems.

```
           AS 64501
          ORGANIZATION
                |
                v
           AS 64510
          TRANSIT ISP
                |
                v
           AS 64520
          UPSTREAM ISP
                |
                v
          GLOBAL INTERNET
```

Public routing intelligence can help identify network ownership and routing relationships, but advertised routes do not necessarily reveal the complete internal network.

### **9.7.4. IP intelligence resources**

- [ARIN](https://www.arin.net/?utm_source=chatgpt.com)
- [RIPE NCC](https://www.ripe.net/?utm_source=chatgpt.com)
- [APNIC](https://www.apnic.net/?utm_source=chatgpt.com)
- [BGP.Tools](https://bgp.tools/?utm_source=chatgpt.com)
- [RIPEstat](https://stat.ripe.net/?utm_source=chatgpt.com)
- [IANA](https://www.iana.org/?utm_source=chatgpt.com)

### **9.7.5. Important distinction**

An IP address associated with an organization does not necessarily belong exclusively to that organization.

Cloud platforms, CDNs, shared hosting, reverse proxies, and managed service providers frequently host multiple customers.

Asset attribution should therefore be treated as a hypothesis until verified.

## **9.8. Web technology intelligence**

Technology fingerprinting attempts to identify technologies used by a web application.

### **9.8.1. Technology categories**

| Category              | Examples                         |
| --------------------- | -------------------------------- |
| Web server            | Nginx, Apache, Caddy             |
| Application framework | Django, Flask, Laravel, Express  |
| Frontend framework    | Angular, React, Vue              |
| Runtime               | Python, Node.js, Java, PHP       |
| Database              | PostgreSQL, MySQL, Redis         |
| CDN                   | Cloudflare, Fastly, Akamai       |
| Reverse proxy         | Nginx, HAProxy, Envoy            |
| Identity provider     | Keycloak, Auth0, Microsoft Entra |
| Cloud platform        | AWS, Azure, Google Cloud         |

### **9.8.2. Fingerprinting techniques**

- HTTP response headers.
- HTML metadata.
- JavaScript references.
- CSS asset names.
- Cookie names.
- Public API documentation.
- TLS certificate details.
- Public error pages.
- Well-known endpoints.

### **9.8.3. Useful tools**

| Tool       | Purpose                              |
| ---------- | ------------------------------------ |
| WhatWeb    | Web technology identification        |
| Wappalyzer | Technology profiling                 |
| httpx      | HTTP service probing                 |
| curl       | HTTP inspection                      |
| BuiltWith  | Technology intelligence              |
| Netcraft   | Internet infrastructure intelligence |

### **9.8.4. Example: HTTP header inspection**

```
curl -I https://example.com
```

Potentially useful headers include:

- `Server`
- `Via`
- `Content-Type`
- `Strict-Transport-Security`
- `Content-Security-Policy`
- `X-Content-Type-Options`
- `Referrer-Policy`

Headers can be absent, modified, or misleading. They should not be treated as definitive proof of underlying technology.

### **9.8.5. Technology fingerprinting limitations**

- Reverse proxies hide backend details.
- CDN infrastructure obscures origin services.
- Headers may be intentionally removed.
- Frameworks can share similar signatures.
- Application versions may be misidentified.
- Custom applications may resemble known frameworks.

A professional report should distinguish confirmed technologies from inferred technologies.

## **9.9. Search-engine intelligence**

Search engines index content that may be useful for security research.

Search operators can help locate publicly indexed information.

### **9.9.1. Common search operators**

| Operator    | Function                     |
| ----------- | ---------------------------- |
| `site:`     | Restrict results to a domain |
| `filetype:` | Search for a file type       |
| `intitle:`  | Match page titles            |
| `inurl:`    | Match URL content            |
| `before:`   | Restrict publication date    |
| `after:`    | Restrict publication date    |
| `-`         | Exclude a term               |
| `"phrase"`  | Search an exact phrase       |

Examples using a fictional domain:

```
site:example.com
site:example.com filetype:pdf
site:example.com intitle:documentation
site:example.com inurl:api
site:example.com after:2025-01-01
```

These searches are useful for discovering public documentation and understanding an organization's publicly exposed information.

Avoid turning search operators into indiscriminate searches for private credentials, personal records, or sensitive data.

### **9.9.2. Search-engine intelligence sources**

- Google Search.
- Bing.
- DuckDuckGo.
- Brave Search.
- Internet Archive.
- Common Crawl.

### **9.9.3. Search engine limitations**

Search engines:

- Do not index every page.
- May retain stale results.
- May omit restricted content.
- May return duplicates.
- May surface third-party content unrelated to the target.

Search results must be verified against authoritative sources.

## **9.10. Internet-wide service intelligence**

Internet-wide search engines collect information about publicly reachable services.

Examples include:

- Shodan.
- Censys.
- ZoomEye.
- FOFA.
- Netlas.

[Shodan – What to Know About the Internet’s Most Dangerous Search Engine](https://images.openai.com/static-rsc-4/G2X2I4hj_AgI4xyB3fYMHiuunk6EkoADsaAdaapHlCIzA2P6zl3bLZBXjke3ACFDGCXLcZ6ESnhIp2ESSuA49k9Hc6i8dWWsH4NObw_yT_6F2gmVvKkBkRGXmCc4LkbkmPa0Rz-BP9MvdtDsCCFWf1dEkLxbMOXJ4jx09dN6Pec?purpose=inline)

[Information Gathering](https://images.openai.com/static-rsc-4/kCtxRkb3O5q5t6r8F3AAOlPv2WwnGZmSaGcx9ObUKG_m3bUIpAPoiXXaohzkcHIDmW2octzhHq5wWYfU4dkvPzzaNUHGVDnCRM1iJYDKO0hr71ocqe-5bGKZsWLeUYvJl2XxlWYKtu3OjGWsGJBvFBtx0C0enWa0Fa6ORNs8v9I?purpose=inline)

[TOP 10: The best web browsers for cybersecurity specialists – Information Security Newspaper | Hacking News](https://images.openai.com/static-rsc-4/uI1gquc_twTyrHzfP5WV2Phtc1_I6oxW8iLQKbiKFKsluHXgIMFW88F-eNNmKqWJ3l-W17wLZAjO31w-WE-mEw2tfDyFnu076RRoG4RVXmX2Vq4BEIEhuQCnclBMKN9ar8YrzpW0HvjSAQ13EVSXe8i7-MrvZq66qtFj8GjH7TQ?purpose=inline)

8

### **9.10.1. What these platforms provide**

Depending on platform coverage and subscription:

- Public IP addresses.
- Open service metadata.
- TLS certificate information.
- Service banners.
- Internet-connected device metadata.
- Hosting relationships.
- Historical observations.
- Network and service attributes.

### **9.10.2. Security applications**

- Identify approved public-facing infrastructure.
- Compare external asset inventory against internal records.
- Detect unexpected public services.
- Investigate exposed management interfaces.
- Identify outdated services for remediation.
- Monitor changes in an organization's external exposure.

### **9.10.3. Limitations**

Internet-wide search results are observations, not guarantees.

A service may have changed since its last observation. A banner may be inaccurate. A shared IP may host unrelated organizations.

Do not infer vulnerability solely from a product name or version string.

## **9.11. Public code repositories and software intelligence**

Public code repositories can reveal information about an organization's software ecosystem.

### **9.11.1. Relevant platforms**

- GitHub.
- GitLab.
- Bitbucket.
- Codeberg.

### **9.11.2. Useful repository intelligence**

- Public project names.
- Programming languages.
- Dependency manifests.
- Release history.
- Commit metadata.
- Security advisories.
- Public architecture documentation.
- CI/CD configuration.
- Container definitions.
- Infrastructure-as-code files.
- Published SBOMs.

### **9.11.3. Repository security risks**

Potential risks include:

- Accidentally committed secrets.
- Exposed development configurations.
- Hardcoded service endpoints.
- Vulnerable dependencies.
- Publicly exposed internal documentation.
- Insecure deployment workflows.
- Unprotected CI/CD environments.

### **9.11.4. Defensive repository scanning**

Tools:

| Tool        | Purpose                           |
| ----------- | --------------------------------- |
| Gitleaks    | Secret detection                  |
| TruffleHog  | Credential and secret discovery   |
| Semgrep     | Static code analysis              |
| OSV-Scanner | Dependency vulnerability analysis |
| Syft        | SBOM generation                   |
| Grype       | Vulnerability scanning            |

For organizations, prioritize scanning repositories they own or are authorized to assess. Do not attempt to use discovered credentials or access resources without explicit authorization.

## **9.12. Cloud and infrastructure intelligence**

Cloud adoption creates complex infrastructure relationships.

### **9.12.1. Cloud intelligence sources**

- Public cloud documentation.
- DNS records.
- TLS certificates.
- Public application endpoints.
- Public object-storage references.
- Infrastructure-as-code repositories.
- Public service metadata.
- Cloud provider asset inventory where authorized.

### **9.12.2. Cloud providers**

- Amazon Web Services.
- Microsoft Azure.
- Google Cloud.
- Oracle Cloud Infrastructure.

### **9.12.3. Cloud asset relationships**

```
                ORGANIZATION
                      |
            +---------+---------+
            |                   |
            v                   v
        CLOUD A              CLOUD B
            |                   |
      +-----+-----+       +-----+-----+
      |     |     |       |     |     |
      v     v     v       v     v     v
     VM    DB    CDN      VM    DB    Storage
      |     |     |       |     |     |
      +-----+-----+       +-----+-----+
            |                   |
            +---------+---------+
                      |
                      v
                PUBLIC SERVICES
```

### **9.12.4. Cloud security intelligence**

Assess:

- Public exposure.
- Identity configuration.
- Storage access policies.
- Network security groups.
- Internet-facing services.
- API endpoints.
- Certificate lifecycle.
- Cloud asset ownership.
- Third-party integrations.

Tools such as Prowler, ScoutSuite, and cloud-native security posture services can help with authorized configuration assessments.

## **9.13. Historical intelligence and digital footprints**

Historical information provides context that current observations may not show.

### **9.13.1. Historical sources**

- Internet Archive Wayback Machine.
- Common Crawl.
- Historical DNS datasets.
- Certificate Transparency records.
- Public code history.
- Public package registries.
- Historical vulnerability databases.
- Publicly available technical documentation.

### **9.13.2. Applications**

Historical intelligence may reveal:

- Retired application names.
- Legacy domains.
- Old software frameworks.
- Previous infrastructure providers.
- Publicly documented architectural changes.
- Deprecated API versions.
- Old security advisories.

### **9.13.3. Important caution**

Historical exposure does not necessarily mean current exposure.

A retired hostname may no longer resolve. An old application may have been removed. A historical vulnerability may have been patched.

Every finding should include an observation date and current validation status.

## **9.14. Threat intelligence integration**

OSINT becomes particularly valuable when combined with threat intelligence.

Threat intelligence provides contextual information about adversaries, indicators, campaigns, techniques, and vulnerabilities.

### **9.14.1. Threat intelligence types**

| Type        | Focus                              |
| ----------- | ---------------------------------- |
| Strategic   | Business and geopolitical risk     |
| Operational | Campaigns and adversary behavior   |
| Tactical    | Techniques and procedures          |
| Technical   | Indicators and technical artifacts |

### **9.14.2. IOC versus IOA**

**Indicator of Compromise (IOC):** An observable artifact associated with potentially malicious activity.

Examples:

- Malicious IP address.
- Suspicious domain.
- File hash.
- Malicious URL.
- Malware signature.

**Indicator of Attack (IOA):** An observable behavior suggesting an attack process.

Examples:

- Unusual authentication sequences.
- Unexpected privilege changes.
- Suspicious process relationships.
- Abnormal service-account activity.

IOAs often provide more behavioral context than isolated IOCs.

### **9.14.3. Threat intelligence platforms**

[SECURiMENT / Cyber Security Soltutions - Securiment Blog Article Deploy Malware Information Sharing Platform %28MISP%29](https://images.openai.com/static-rsc-4/ry91oFTU2lGjBpYDlZGWd3IglWkqJOxGKpnGD9Ma4D4r9atpDNXrE7rO0bi_KxB7pVHHkjF2CYmmbS6r3PNjMPhez-BTyWp38MoFsGQ-VWyLZFSIXjpzQoUyy6FNt8sTw9lnzek0LWbx0B8ydl98MGuw2xkVqgv7msyOtVCfCLU?purpose=inline)

**MISP**

Threat intelligence collection, correlation, sharing, and event management.

[Official website](https://www.misp-project.org/?utm_source=chatgpt.com)

[Part 4: Advanced Detection Strategies for AI-Synthesized Malware — Kelvin Lomboy](https://images.openai.com/static-rsc-4/grkZLLVjMAngeFOT-p0eOTFZ-q_IM9Q8FBQVkFOwwmD9ZGlMYK8a5EvuAgu0l6lM0I9EpQkNFqDb-qFfvWXxImZzVURviF1q4ryxNJPV8_QxMx1MHiA4H9RqRoRaxitiB2y8tCbksIegUnmIoatrj2Cjc5olwvr02ih-pgL35KU?purpose=inline)

**OpenCTI**

Structured threat intelligence management and relationship analysis.

[Documentation](https://docs.opencti.io/?utm_source=chatgpt.com)

[Incident Response for Windows | Security | eBook](https://images.openai.com/static-rsc-4/V1tQUaUVCUlAk2UNjwozYXgSB0o-03xuryU3TsIktgI94gIglWYLrMLNgfxHiNCtl-fpmxq8IET0LpIYUrH_TQFHLu2bLSKpBlaXGWbyNEn6xFClSocPXB2s3i3F1txuax0cj5AdB0z3q2Pur1vll3Y6cOaWLBXeTduHRhYBHkI?purpose=inline)

**MITRE ATT&CK**

Knowledge base of adversary tactics, techniques, and procedures.

[Official knowledge base](https://attack.mitre.org/?utm_source=chatgpt.com)

### **9.14.4. STIX and TAXII**

STIX (Structured Threat Information Expression) is a language for representing cyber threat intelligence.

TAXII (Trusted Automated Exchange of Intelligence Information) provides a protocol for exchanging threat intelligence.

Together, they support structured sharing between organizations and security platforms.

References:

- [OASIS CTI documentation](https://oasis-open.github.io/cti-documentation/?utm_source=chatgpt.com).
- [OASIS Cyber Threat Intelligence Technical Committee](https://www.oasis-open.org/committees/tc_home.php?wg_abbrev=cti\&utm_source=chatgpt.com).

## **9.15. Vulnerability intelligence and CVE research**

Intelligence gathering should identify vulnerabilities relevant to discovered technologies.

### **9.15.1. Vulnerability intelligence sources**

- [NIST National Vulnerability Database](https://nvd.nist.gov/?utm_source=chatgpt.com).
- [CVE Program](https://www.cve.org/?utm_source=chatgpt.com).
- [CISA Known Exploited Vulnerabilities Catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog?utm_source=chatgpt.com).
- [Open Source Vulnerabilities](https://osv.dev/?utm_source=chatgpt.com).
- [GitHub Security Advisories](https://github.com/advisories?utm_source=chatgpt.com).
- [Exploit Prediction Scoring System](https://www.first.org/epss/?utm_source=chatgpt.com).

### **9.15.2. CVE, CWE, CVSS and EPSS**

| Identifier or framework | Purpose                                                      |
| ----------------------- | ------------------------------------------------------------ |
| CVE                     | Identifies publicly disclosed vulnerabilities                |
| CWE                     | Categorizes software and hardware weakness types             |
| CVSS                    | Scores vulnerability severity                                |
| EPSS                    | Estimates the probability of exploitation                    |
| KEV                     | Identifies vulnerabilities known to be exploited in the wild |

### **9.15.3. Vulnerability intelligence workflow**

```
            TECHNOLOGY IDENTIFIED
                     |
                     v
              VERSION VALIDATION
                     |
                     v
              PRODUCT MATCHING
                     |
                     v
               CVE RESEARCH
                     |
                     v
              CVSS / EPSS / KEV
                     |
                     v
               ENVIRONMENT
                VALIDATION
                     |
                     v
              RISK PRIORITIZATION
                     |
                     v
               REMEDIATION
```

A product version alone does not establish exploitability. Configuration, patch level, exposure, mitigations, and application behavior must be considered.

## **9.16. OSINT data correlation and analysis**

The real value of OSINT comes from correlating observations from multiple sources.

### **9.16.1. Entity relationship analysis**

A simple organization intelligence model may include:

```
                  ORGANIZATION
                       |
          +------------+------------+
          |            |            |
          v            v            v
        DOMAIN       NETWORK       REPOSITORY
          |            |            |
          v            v            v
      SUBDOMAIN       ASN         SOFTWARE
          |            |            |
          v            v            v
       SERVICE        HOST       DEPENDENCY
          |            |            |
          +------------+------------+
                       |
                       v
                ATTACK SURFACE
                       |
                       v
                 RISK ANALYSIS
```

### **9.16.2. Correlation dimensions**

Useful correlation fields:

- Domain.
- IP address.
- ASN.
- Certificate fingerprint.
- Certificate subject.
- Service name.
- Technology.
- Version.
- Repository.
- Cloud provider.
- Observation timestamp.
- Source.
- Confidence.
- Verification status.

### **9.16.3. Data normalization**

Different sources may describe the same asset differently.

Example:

```
api.example.com
API.EXAMPLE.COM
api.example.com.
```

These should be normalized into a consistent representation while preserving the original observation.

### **9.16.4. Deduplication**

Multiple intelligence sources may return the same asset.

Deduplication should consider:

- Canonical domain representation.
- IP address.
- Certificate identity.
- Asset identifier.
- Observation date.
- Source provenance.

Do not discard source history during deduplication.

### **9.16.5. Confidence scoring**

A simple conceptual model:

| Confidence | Meaning                                              |
| ---------- | ---------------------------------------------------- |
| Very high  | Multiple authoritative sources and direct validation |
| High       | Reliable source with independent supporting evidence |
| Medium     | Plausible finding with limited corroboration         |
| Low        | Unverified or indirect observation                   |
| Unknown    | Insufficient evidence                                |

Confidence and risk are different dimensions. A high-risk hypothesis with low confidence should be validated before making operational decisions.

## **9.17. OSINT automation using Python**

Python can integrate public information sources and normalize collected data.

### **9.17.1. Example: DNS intelligence collector**

```
import socketfrom datetime import datetime, timezonedef collect_dns_information(domain: str) -> dict:    if not domain or len(domain) > 253:        raise ValueError("Invalid domain")    try:        results = socket.getaddrinfo(            domain,            None,            type=socket.SOCK_STREAM        )        addresses = sorted({            item[4][0]            for item in results        })        return {            "domain": domain,            "addresses": addresses,            "observed_at": datetime.now(                timezone.utc            ).isoformat(),            "status": "resolved"        }    except socket.gaierror:        return {            "domain": domain,            "addresses": [],            "status": "resolution_failed"        }
```

This example performs a basic DNS resolution. It does not determine asset ownership or verify that a resolved IP belongs exclusively to an organization.

### **9.17.2. Recommended automation architecture**

```
              OSINT CLI
                  |
                  v
             SOURCE MANAGER
                  |
        +---------+---------+
        |         |         |
        v         v         v
       DNS       CT       RDAP
     CONNECTOR CONNECTOR CONNECTOR
        |         |         |
        +---------+---------+
                  |
                  v
             NORMALIZER
                  |
                  v
             CORRELATOR
                  |
                  v
           CONFIDENCE ENGINE
                  |
                  v
             DATA STORE
                  |
                  v
               REPORT
```

### **9.17.3. Data source considerations**

For every integration:

- Use official APIs where possible.
- Respect API limits.
- Store source provenance.
- Record collection timestamps.
- Validate response schemas.
- Avoid collecting unnecessary personal data.
- Secure API keys.
- Handle missing and stale information.
- Respect provider terms of service.

## **9.18. OSINT reporting and evidence management**

An OSINT report should explain what was found, how it was found, and how reliable the finding is.

### **9.18.1. Recommended report structure**

1. Executive summary.
2. Assessment objective.
3. Scope and authorization.
4. Methodology.
5. Information sources.
6. Collection period.
7. Identified domains.
8. Identified network assets.
9. Technology observations.
10. Public repository findings.
11. Cloud infrastructure observations.
12. Vulnerability intelligence.
13. Third-party dependencies.
14. Risk analysis.
15. Confidence assessment.
16. Recommended remediation.
17. Limitations.
18. Evidence register.

### **9.18.2. Evidence register**

| Field        | Description                     |
| ------------ | ------------------------------- |
| Evidence ID  | Unique identifier               |
| Finding ID   | Associated finding              |
| Source       | Source or provider              |
| Observation  | What was observed               |
| Timestamp    | Collection time                 |
| Confidence   | Confidence level                |
| Verification | Validation status               |
| Hash         | Integrity hash where applicable |
| Notes        | Context and limitations         |

### **9.18.3. Evidence quality**

A strong evidence record should be:

- Relevant.
- Accurate.
- Reproducible.
- Time-stamped.
- Traceable.
- Integrity-protected.
- Properly scoped.

Screenshots alone are often insufficient. Preserve structured source responses or exports when permitted.

## **9.19. Practical laboratory — Authorized OSINT assessment**



Practical laboratory

Intermediate



**Project:** Build an OSINT intelligence collection and reporting system.

**Target:** A domain you own, a deliberately configured lab domain, or a domain explicitly authorized by its owner.

### **Phase 1 — Assessment preparation**

Create an assessment charter.

Record:

- Organization.
- Approved root domains.
- Approved collection sources.
- Exclusions.
- Collection period.
- Data-handling rules.
- Reporting requirements.

### **Phase 2 — Domain intelligence**

Collect:

- Domain registration metadata.
- Nameservers.
- A and AAAA records.
- MX records.
- TXT records.
- CAA records.
- DNSSEC observations.

Tools:

- `dig`
- `host`
- RDAP client
- dnspython

### **Phase 3 — Certificate intelligence**

Use CT resources to identify certificates associated with the approved domain.

Record:

- Certificate subject.
- Subject Alternative Names.
- Issuer.
- Validity period.
- Fingerprint.
- Observation date.

Do not assume every hostname in a historical certificate remains active.

### **Phase 4 — Subdomain inventory**

Use passive sources to build an initial list.

Normalize and deduplicate:

- Fully qualified domain names.
- Case.
- Trailing dots.
- Internationalized domain names.

### **Phase 5 — Technology intelligence**

For approved, publicly accessible applications, collect:

- HTTP status.
- TLS information.
- Selected security headers.
- Technology indicators.
- Public documentation references.

Keep active verification low-impact and within the approved scope.

### **Phase 6 — Repository intelligence**

Review repositories belonging to the authorized organization.

Identify:

- Dependency manifests.
- Public architecture documents.
- CI/CD configurations.
- Security advisories.
- Potentially exposed configuration.

Do not use any credentials found during the assessment.

### **Phase 7 — Vulnerability correlation**

Map verified technologies to:

- CVEs.
- CWE categories.
- CVSS scores.
- EPSS estimates.
- KEV entries.

Mark version matches as hypotheses until validated.

### **Phase 8 — Build the intelligence database**

Suggested tables:

| Table             | Purpose                    |
| ----------------- | -------------------------- |
| `assessments`     | Assessment metadata        |
| `domains`         | Domain inventory           |
| `dns_records`     | DNS observations           |
| `certificates`    | Certificate observations   |
| `ip_addresses`    | IP and ASN intelligence    |
| `technologies`    | Technology inventory       |
| `repositories`    | Repository observations    |
| `vulnerabilities` | Vulnerability intelligence |
| `sources`         | Source provenance          |
| `evidence`        | Evidence metadata          |

### **Phase 9 — Reporting**

Generate:

- Executive summary.
- Domain inventory.
- Subdomain inventory.
- Certificate report.
- Technology inventory.
- Vulnerability correlation report.
- Confidence matrix.
- Evidence register.
- Remediation recommendations.

### **Expected deliverables**

- OSINT assessment charter.
- Approved scope file.
- Domain intelligence collector.
- DNS inventory.
- Certificate inventory.
- Subdomain inventory.
- Technology inventory.
- Vulnerability correlation.
- Evidence database.
- JSON and Markdown reports.
- Automated tests.
- Assessment limitations and confidence report.

## **9.20. Advanced practical assignments**

1. Build a Python RDAP collector.
2. Create a DNS inventory utility.
3. Develop a Certificate Transparency data processor.
4. Build a subdomain normalization engine.
5. Correlate IP addresses with ASN information.
6. Develop an authorized external asset inventory.
7. Create a web technology fingerprinting report.
8. Analyze historical website metadata.
9. Build a public repository dependency inventory.
10. Integrate NVD and OSV vulnerability data.
11. Create a CVE-to-technology correlation engine.
12. Develop a STIX JSON parser.
13. Import threat intelligence into MISP.
14. Build an OpenCTI intelligence relationship model.
15. Create a source-confidence scoring system.
16. Develop an OSINT evidence-management database.
17. Build a scheduled change-detection process for approved domains.
18. Generate an automated external attack-surface report.
19. Design an OSINT connector architecture for an agentic security system.
20. Build a complete OSINT assessment platform with scope enforcement and audit logging.

## **9.21. Knowledge assessment**

1. Define OSINT and explain its cybersecurity applications.
2. Differentiate data, information, intelligence, and actionable intelligence.
3. Compare passive, semi-passive, and active reconnaissance.
4. Explain the OSINT intelligence lifecycle.
5. Describe RDAP and its relationship to WHOIS.
6. Explain the purpose of DNS record types.
7. Describe the role of authoritative DNS.
8. Explain Certificate Transparency.
9. Why does a CT hostname not prove a live service exists?
10. Describe subdomain discovery methods.
11. Explain ASN and BGP fundamentals.
12. Differentiate infrastructure ownership and hosting attribution.
13. Explain web technology fingerprinting.
14. Describe search-engine intelligence and its limitations.
15. Explain internet-wide service search platforms.
16. Describe the security value of public repository analysis.
17. Explain cloud infrastructure intelligence.
18. Differentiate IOC and IOA.
19. Explain STIX and TAXII.
20. Differentiate CVE, CWE, CVSS, EPSS, and KEV.
21. Explain intelligence correlation and deduplication.
22. Describe confidence scoring.
23. Explain source provenance and evidence integrity.
24. Describe how OSINT can support attack-surface management.
25. Design a scope-controlled OSINT collection platform.

## **9.22. Recommended tools and references**

### **OSINT and domain intelligence**

| Tool         | Main use                            |
| ------------ | ----------------------------------- |
| Amass        | Attack-surface discovery            |
| Subfinder    | Passive subdomain discovery         |
| Findomain    | Domain intelligence                 |
| theHarvester | Public-source information gathering |
| SpiderFoot   | OSINT automation                    |
| Recon-ng     | Modular reconnaissance framework    |
| Maltego      | Visual intelligence analysis        |
| dnspython    | DNS automation                      |
| crt.sh       | Certificate Transparency search     |
| RDAP clients | Registration intelligence           |

### **Infrastructure intelligence**

| Tool      | Main use                                    |
| --------- | ------------------------------------------- |
| Shodan    | Internet service intelligence               |
| Censys    | Internet asset and certificate intelligence |
| BGP.Tools | Routing and ASN intelligence                |
| RIPEstat  | Internet number resource intelligence       |
| Wireshark | Network protocol analysis                   |
| httpx     | HTTP service identification                 |
| WhatWeb   | Web technology fingerprinting               |

### **Threat intelligence**

| Tool               | Main use                          |
| ------------------ | --------------------------------- |
| MISP               | Threat intelligence sharing       |
| OpenCTI            | Threat intelligence management    |
| YARA               | Pattern-based identification      |
| Sigma              | Detection rule format             |
| MITRE ATT&CK       | Adversary behavior knowledge base |
| OpenCTI connectors | Intelligence integrations         |

### **Essential references**

- [OSINT Framework](https://osintframework.com/?utm_source=chatgpt.com).
- [OWASP](https://www.owasp.org/?utm_source=chatgpt.com).
- [MITRE ATT&CK](https://attack.mitre.org/?utm_source=chatgpt.com).
- [CISA](https://www.cisa.gov/?utm_source=chatgpt.com).
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework?utm_source=chatgpt.com).
- [ICANN RDAP](https://www.icann.org/rdap?utm_source=chatgpt.com).
- [RFC 9162 — Certificate Transparency Version 2.0](https://www.rfc-editor.org/rfc/rfc9162?utm_source=chatgpt.com).
- [RFC 9082 — RDAP Query Format](https://www.rfc-editor.org/rfc/rfc9082?utm_source=chatgpt.com).
- [RFC 9083 — RDAP JSON Responses](https://www.rfc-editor.org/rfc/rfc9083?utm_source=chatgpt.com).

## **9.23. Chapter summary**

This chapter established the intelligence-gathering foundation for reconnaissance and attack-surface management.

Key competencies:

- OSINT fundamentals and methodology.
- Passive and active reconnaissance.
- Domain and DNS intelligence.
- Certificate Transparency.
- Subdomain discovery.
- IP, ASN, and routing intelligence.
- Web technology fingerprinting.
- Search-engine intelligence.
- Internet-wide service intelligence.
- Public repository and cloud intelligence.
- Historical research.
- Threat intelligence and STIX/TAXII.
- Vulnerability intelligence correlation.
- Python-based OSINT automation.
- Evidence management and reporting.

**Core principle:** OSINT findings are observations, not automatically verified facts. Every important finding should retain its source, collection time, confidence, scope, and validation status.

## **Volume VI — Learning progress**

**Part III — Reconnaissance, Enumeration and Attack Surface Management**

# **1 / 4**

In progress

&#x20;Chapter 09 — Intelligence Gathering and OSINT

&#x20;Chapter 10 — Asset Discovery and Attack Surface Management

&#x20;Chapter 11 — Network Reconnaissance and Enumeration

&#x20;Chapter 12 — Vulnerability Intelligence and Management

**Next chapter: Chapter 10 — Asset Discovery and Attack Surface Management**

This will cover external and internal asset discovery, asset ownership, continuous attack-surface management (CAASM/EASM), cloud and hybrid infrastructure inventory, shadow IT, exposure management, asset classification, risk-based prioritization, and continuous monitoring.