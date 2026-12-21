# 16 · SECURITY & CRYPTOGRAPHY

Security and cryptography are foundational disciplines for protecting software, hardware, networks, identities, data, and digital infrastructure. They combine mathematical methods, engineering controls, operational processes, and risk management.

This chapter covers security principles, threat modeling, cryptographic foundations, application and systems security, privacy engineering, modern cryptographic research, and practical defensive techniques.

---

# 16.1 Security Foundations

## 16.1.1 Security Basics

**Information security:** The protection of information and information systems against unauthorized access, use, disclosure, disruption, modification, or destruction.

**Cybersecurity:** The broader discipline of protecting digital systems, networks, devices, applications, and data from cyber threats.

### Core terminology

| Concept          | Meaning                                                   |
| ---------------- | --------------------------------------------------------- |
| Asset            | Something valuable that requires protection               |
| Threat           | Potential cause of harm                                   |
| Threat actor     | Person or entity capable of causing harm                  |
| Vulnerability    | Weakness that could be exploited                          |
| Exploit          | Technique or code that takes advantage of a vulnerability |
| Attack           | Deliberate attempt to compromise a system                 |
| Attack surface   | All exposed interfaces and potential entry points         |
| Risk             | Combination of likelihood and impact                      |
| Control          | Safeguard that reduces risk                               |
| Residual risk    | Risk remaining after controls                             |
| Exposure         | Degree to which an asset is susceptible to a threat       |
| Security posture | Overall security condition of an organization or system   |

A common simplified risk model is:

[\
Risk = Likelihood \times Impact\
]

More sophisticated models also consider threat capability, exposure, vulnerability, asset value, and control effectiveness.

### Threat actors

- **Script kiddies:** Use existing tools with limited technical understanding.
- **Cybercriminals:** Pursue financial or other criminal objectives.
- **Hacktivists:** Operate to promote political or social causes.
- **Insiders:** Employees, contractors, or partners with legitimate access.
- **Nation-state actors:** State-sponsored or state-aligned groups.
- **Competitors:** May seek unauthorized access to confidential business information.
- **Supply-chain attackers:** Compromise vendors, dependencies, infrastructure, or update mechanisms.

### Security domains

1. Information security
2. Application security
3. Network security
4. Endpoint and host security
5. Cloud security
6. Identity and access management
7. Operational security
8. Physical security
9. Product and embedded-device security
10. Privacy engineering
11. Supply-chain security
12. Governance, risk, and compliance

**Recall:** *Protect assets by understanding threats, vulnerabilities, and risk.*

## 16.1.2 Security Principles

### CIA Triad

\<diagram>\
&#x20;             CONFIDENTIALITY\
&#x20;                  /\\\
&#x20;                 /  \\\
&#x20;                /    \\\
&#x20;               /      \\\
&#x20;              /\_\_\_\_\_\_\_\_\\\
&#x20;         INTEGRITY    AVAILABILITY\
\</diagram>

- **Confidentiality:** Information is accessible only to authorized entities.
- **Integrity:** Information remains accurate, complete, and protected from unauthorized modification.
- **Availability:** Systems and information remain accessible when required.

### Additional security properties

| Property        | Meaning                                                                           |
| --------------- | --------------------------------------------------------------------------------- |
| Authenticity    | An entity or message is genuine                                                   |
| Accountability  | Actions can be attributed to responsible entities                                 |
| Non-repudiation | Evidence supports that an action or signature originated from a particular party  |
| Authorization   | An entity may perform only permitted actions                                      |
| Auditability    | Actions and events can be independently examined                                  |
| Resilience      | System can withstand, recover from, and adapt to disruption                       |
| Privacy         | Personal information is handled according to legitimate purposes and expectations |

### Security design principles

- **Least privilege:** Give only the permissions required.
- **Fail securely:** Failure should not expose protected resources.
- **Defense in depth:** Use multiple independent protective layers.
- **Secure defaults:** Initial configurations should be safe.
- **Complete mediation:** Check authorization whenever protected access occurs.
- **Separation of duties:** Divide critical responsibilities.
- **Economy of mechanism:** Prefer simple security mechanisms.
- **Open design:** Security should not depend on hiding the design.
- **Minimize attack surface:** Remove unnecessary interfaces and services.
- **Zero trust:** Do not grant implicit trust based only on network location.
- **Assume breach:** Design to detect, contain, and recover from compromise.

**Recall:** *Security is a system property, not a single feature.*

## 16.1.3 Threat Modeling

**Threat modeling:** A structured process for identifying potential threats, understanding attack paths, and selecting appropriate mitigations before or during system development.

### Threat modeling process

```
Identify assets and security objectives
              |
              v
Understand architecture and data flows
              |
              v
Identify trust boundaries
              |
              v
Identify threats and attack paths
              |
              v
Assess likelihood and impact
              |
              v
Select mitigations
              |
              v
Validate and continuously review
```

### STRIDE

STRIDE is a threat classification framework.

| Threat                 | Meaning                                     | Security property affected |
| ---------------------- | ------------------------------------------- | -------------------------- |
| Spoofing               | Impersonating another identity              | Authentication             |
| Tampering              | Unauthorized modification                   | Integrity                  |
| Repudiation            | Denying an action without adequate evidence | Accountability             |
| Information disclosure | Exposing protected information              | Confidentiality            |
| Denial of service      | Preventing legitimate use                   | Availability               |
| Elevation of privilege | Gaining unauthorized permissions            | Authorization              |

### DREAD

A historical risk-rating framework:

- Damage potential
- Reproducibility
- Exploitability
- Affected users
- Discoverability

DREAD can help structure discussion, but subjective scoring and inconsistent interpretation limit its reliability. Many teams prefer calibrated likelihood-impact models or frameworks such as CVSS for vulnerability severity.

### Attack trees

An attack tree decomposes an attacker's objective into subgoals.

```
Goal: Unauthorized transaction
          |
     +----+----+
     |         |
  Steal     Compromise
 credentials terminal
     |         |
  Phishing   Malicious
  Credential firmware
  theft
```

### Data-flow diagrams

Threat modeling often begins with a data-flow diagram.

Important elements:

- External entities
- Processes
- Data stores
- Data flows
- Trust boundaries

Example:

```
[Customer]
    |
    | Credentials
    v
[Web Application]
    |
    | Authenticated request
    v
[API Gateway]
    |
    +---------> [Identity Service]
    |
    v
[Business Service]
    |
    v
[Database]
```

Each boundary crossing creates questions about authentication, authorization, validation, encryption, and logging.

### Threat modeling frameworks

| Framework                      | Primary use                      |
| ------------------------------ | -------------------------------- |
| STRIDE                         | Threat categorization            |
| PASTA                          | Risk-centric threat analysis     |
| LINDDUN                        | Privacy threat modeling          |
| Attack trees                   | Attack-path decomposition        |
| OCTAVE                         | Organizational risk assessment   |
| MITRE ATT&CK                   | Adversary tactics and techniques |
| NIST Risk Management Framework | System security risk management  |

**Recall:** *Model the system before modeling the attack.*

## 16.1.4 Authentication

**Authentication:** Verification of the identity of a user, device, service, or system.

### Authentication factors

| Factor     | Description        | Example                    |
| ---------- | ------------------ | -------------------------- |
| Knowledge  | Something you know | Password, PIN              |
| Possession | Something you have | Hardware token, smart card |
| Inherence  | Something you are  | Fingerprint, face          |
| Location   | Somewhere you are  | Location-based signal      |
| Behavior   | Something you do   | Typing pattern             |

The first three are conventional authentication factor categories. Location and behavior are generally contextual or adaptive signals rather than universally accepted independent authentication factors.

### MFA

**Multi-factor authentication:** Uses at least two independent authentication factors.

Examples:

- Password + hardware security key
- PIN + smart card
- Password + authenticator application

Two passwords do not constitute MFA because both are knowledge factors.

### Password security

Good password systems should:

- Encourage long, unique passwords.
- Avoid arbitrary composition rules that encourage predictable patterns.
- Support password managers.
- Check passwords against known compromised-password lists.
- Use rate limiting and abuse detection.
- Store passwords using dedicated password-hashing algorithms.

Password hashing:

- Argon2id
- scrypt
- bcrypt
- PBKDF2

A password hash should use a unique random salt. A salt is not a secret; it prevents identical passwords from producing identical stored hashes and makes precomputed attacks less useful.

### Authentication protocols

| Protocol         | Purpose                                                           |
| ---------------- | ----------------------------------------------------------------- |
| OAuth 2.0        | Authorization framework                                           |
| OpenID Connect   | Identity layer built on OAuth 2.0                                 |
| SAML 2.0         | Federated identity and enterprise SSO                             |
| Kerberos         | Ticket-based network authentication                               |
| FIDO2 / WebAuthn | Public-key-based passwordless authentication                      |
| RADIUS           | Centralized network access authentication                         |
| LDAP             | Directory access protocol; often used with authentication systems |

**Important distinction:** OAuth 2.0 is primarily an authorization framework. OpenID Connect adds authentication and standardized identity information.

### Session management

Authentication normally establishes a session or token-based security context.

Important protections:

- Secure session generation
- Session expiration
- Session rotation after authentication
- Logout and revocation
- Protection against session fixation
- Protection against session theft
- Secure cookie attributes
- Reauthentication for sensitive actions

**Recall:** *Authentication establishes identity; session management preserves the security context.*

## 16.1.5 Authorization and Access Control

**Authorization:** Determines which operations an authenticated identity is permitted to perform.

### Access-control models

| Model            | Description                                                       |
| ---------------- | ----------------------------------------------------------------- |
| DAC              | Discretionary Access Control; resource owners control permissions |
| MAC              | Mandatory Access Control; centrally enforced security labels      |
| RBAC             | Role-Based Access Control                                         |
| ABAC             | Attribute-Based Access Control                                    |
| ReBAC            | Relationship-Based Access Control                                 |
| ACL              | Access Control List                                               |
| Capability-based | Possession of an unforgeable capability grants access             |

### RBAC

```
User
  |
  v
Role
  |
  v
Permissions
  |
  v
Resources / Operations
```

Example:

- Administrator → system configuration
- Operator → transaction processing
- Auditor → read-only audit records

### ABAC

An authorization decision can depend on:

- User attributes
- Resource attributes
- Action
- Environment
- Context

Example policy:

```
Allow transaction approval when:
    user.department = "Finance"
    AND transaction.amount <= user.approval_limit
    AND device.trusted = true
```

### Least privilege

A process, user, or service should receive only the permissions needed for its task.

Useful practices:

- Separate service accounts.
- Short-lived credentials.
- Scoped API tokens.
- Restricted database roles.
- Privileged access management.
- Periodic access reviews.
- Just-in-time privilege elevation.

**Recall:** *Authentication asks who; authorization asks what.*

---

# 16.2 Cryptographic Foundations

## 16.2.1 Cryptography

**Cryptography:** The study and application of mathematical techniques for protecting information and enabling secure communication.

### Cryptographic objectives

| Objective                | Mechanism                                                         |
| ------------------------ | ----------------------------------------------------------------- |
| Confidentiality          | Encryption                                                        |
| Integrity                | Cryptographic hashes, MACs, signatures                            |
| Authentication           | MACs, signatures, challenge-response                              |
| Key establishment        | Diffie–Hellman, KEMs                                              |
| Non-repudiation evidence | Digital signatures plus identity, key custody, and audit controls |
| Privacy                  | Encryption, ZK proofs, differential privacy and other techniques  |

Cryptography does not automatically provide every security property. Correct protocols, key management, implementation, and operational controls are equally important.

### Main cryptographic primitives

1. Symmetric encryption
2. Asymmetric cryptography
3. Cryptographic hash functions
4. Message Authentication Codes
5. Key derivation functions
6. Key exchange and encapsulation
7. Digital signatures
8. Random number generation

## 16.2.2 Symmetric Encryption

**Definition:** Encryption in which the same secret key, or closely related secret key material, is used for encryption and decryption.

```
           Secret key
               |
Plaintext ---> Encrypt ---> Ciphertext
                              |
                              v
                         Decrypt
                              |
                              v
                          Plaintext
```

### Algorithms

| Algorithm | Type          | Notes                               |
| --------- | ------------- | ----------------------------------- |
| AES       | Block cipher  | 128-bit block; 128/192/256-bit keys |
| ChaCha20  | Stream cipher | Efficient in software               |
| 3DES      | Block cipher  | Legacy; deprecated                  |
| Camellia  | Block cipher  | Alternative standardized cipher     |
| Twofish   | Block cipher  | AES competition finalist            |

### Block cipher vs stream cipher

- **Block cipher:** Transforms fixed-size blocks of data.
- **Stream cipher:** Generates a keystream combined with plaintext.

AES is a block cipher. ChaCha20 is a stream cipher.

### AES

AES uses a 128-bit block size and supports three key sizes:

- AES-128
- AES-192
- AES-256

Its internal operations include:

- SubBytes
- ShiftRows
- MixColumns
- AddRoundKey

AES is a substitution-permutation network.

### Encryption modes

| Mode | Characteristics                 | Security considerations                                          |
| ---- | ------------------------------- | ---------------------------------------------------------------- |
| ECB  | Independent block encryption    | Reveals repeated patterns; generally avoid                       |
| CBC  | Block chaining                  | Requires unpredictable IV and separate authentication            |
| CTR  | Counter-based stream generation | Nonce/counter reuse is catastrophic                              |
| GCM  | Authenticated encryption        | Provides confidentiality and integrity                           |
| XTS  | Storage-sector encryption       | Designed for storage devices, not general message authentication |

### AEAD

**Authenticated Encryption with Associated Data** combines encryption and authentication.

Examples:

- AES-GCM
- ChaCha20-Poly1305

AEAD protects:

- Confidentiality of encrypted plaintext
- Integrity and authenticity of ciphertext
- Integrity of associated, unencrypted metadata

Associated data might include protocol headers or record identifiers.

**Critical rule:** Never reuse a nonce with the same key where the selected algorithm requires nonce uniqueness. Nonce misuse can seriously compromise security.

### Key management

- Generate keys using cryptographically secure random number generators.
- Restrict access to key material.
- Separate keys by purpose.
- Rotate according to risk and policy.
- Revoke compromised keys.
- Maintain protected backups where required.
- Destroy keys securely when no longer needed.

**Recall:** *Symmetric encryption is efficient but requires secure shared-key management.*

## 16.2.3 Asymmetric Cryptography

**Definition:** Cryptography based on mathematically related public and private keys.

```
          Key pair
             |
      +------+------+
      |             |
  Public key    Private key
      |             |
  Shared openly   Kept secret
```

### Common algorithms

| Algorithm | Purpose                   | Mathematical foundation           |
| --------- | ------------------------- | --------------------------------- |
| RSA       | Encryption and signatures | Integer factorization             |
| ECDSA     | Digital signatures        | Elliptic-curve discrete logarithm |
| EdDSA     | Digital signatures        | Edwards-curve cryptography        |
| ECDH      | Key agreement             | Elliptic-curve discrete logarithm |
| DH        | Key agreement             | Discrete logarithm                |
| ML-KEM    | Key encapsulation         | Module-lattice problems           |

### RSA mathematical foundation

RSA uses two large primes (p) and (q).

[\
n = pq\
]

[\
\phi(n)=(p-1)(q-1)\
]

Choose public exponent (e) such that:

[\
\gcd(e,\phi(n))=1\
]

Compute private exponent:

[\
d=e^{-1}\pmod{\phi(n)}\
]

Public key:

[\
(e,n)\
]

Private key:

[\
(d,n)\
]

Textbook RSA mathematics:

[\
c=m^e \bmod n\
]

[\
m=c^d \bmod n\
]

**Important:** Textbook RSA is not safe for practical use. Real systems use standardized padding schemes:

- RSA-OAEP for encryption.
- RSA-PSS for signatures.

RSA should not be used to directly encrypt large application messages. Hybrid encryption is preferred.

### Elliptic-curve cryptography

ECC uses mathematical operations on elliptic curves over finite fields.

Common curves include:

- NIST P-256
- P-384
- Curve25519
- Ed25519

ECC offers strong security with comparatively small keys.

A rough classical-security comparison:

| Security strength     | RSA       | ECC     |
| --------------------- | --------- | ------- |
| Approximately 128-bit | 3072-bit  | 256-bit |
| Approximately 192-bit | 7680-bit  | 384-bit |
| Approximately 256-bit | 15360-bit | 512-bit |

These are approximate equivalences, not universal implementation guarantees.

### Key agreement vs encryption

Diffie–Hellman and ECDH establish shared secrets. They do not directly encrypt application data.

A typical secure protocol:

```
Client                         Server
  |                               |
  |------ Ephemeral key share --->|
  |                               |
  |<----- Ephemeral key share ----|
  |                               |
  |  Derive shared secret         |
  |                               |
  |  Derive symmetric keys        |
  |                               |
  |<==== Encrypted communication=>|
```

**Recall:** *Asymmetric cryptography establishes trust and keys; symmetric cryptography efficiently protects data.*

## 16.2.4 Cryptographic Hash Functions

**Definition:** A deterministic function that maps arbitrary-length input to a fixed-length digest.

[\
h=H(m)\
]

### Security properties

1. **Preimage resistance:** Given a digest, finding an input that produces it is computationally infeasible.
2. **Second-preimage resistance:** Given an input, finding a different input with the same digest is infeasible.
3. **Collision resistance:** Finding any two distinct inputs with the same digest is infeasible.
4. **Avalanche effect:** Small input changes produce substantially different outputs.

### Algorithms

| Algorithm | Digest size     | Status                                  |
| --------- | --------------- | --------------------------------------- |
| MD5       | 128-bit         | Broken for collision resistance         |
| SHA-1     | 160-bit         | Deprecated for collision-sensitive uses |
| SHA-256   | 256-bit         | Widely used                             |
| SHA-512   | 512-bit         | Widely used                             |
| SHA-3     | Variable        | Standardized Keccak family              |
| BLAKE2    | Variable        | High-performance hash family            |
| BLAKE3    | 256-bit default | Parallelizable modern hash              |

### Common uses

- File integrity
- Digital signatures
- Message authentication constructions
- Content-addressed storage
- Merkle trees
- Software artifact verification
- Blockchain structures

### Hashing is not encryption

| Hashing                      | Encryption              |
| ---------------------------- | ----------------------- |
| One-way operation            | Reversible with key     |
| No decryption key            | Requires decryption key |
| Integrity and fingerprinting | Confidentiality         |
| Example: SHA-256             | Example: AES-GCM        |

### Password hashing

General-purpose hashes such as SHA-256 are too fast for password storage.

Use dedicated password-hashing algorithms:

- Argon2id
- scrypt
- bcrypt
- PBKDF2

These deliberately increase computational cost, and some also consume substantial memory.

**Recall:** *A hash is a fingerprint, not a secret container.*

## 16.2.5 Message Authentication Codes

**MAC:** A cryptographic construction that verifies message integrity and authenticity using a shared secret key.

[\
MAC=F(K,m)\
]

Both communicating parties possess the shared key.

### HMAC

HMAC combines a cryptographic hash function with a secret key.

Examples:

- HMAC-SHA-256
- HMAC-SHA-512

Typical applications:

- API request authentication
- Webhook verification
- Secure protocol records
- Message integrity

### MAC vs digital signature

| Property        | MAC               | Digital signature                      |
| --------------- | ----------------- | -------------------------------------- |
| Key model       | Shared secret     | Public/private pair                    |
| Verification    | Secret-key holder | Public-key holder                      |
| Non-repudiation | Generally no      | Can provide supporting evidence        |
| Performance     | Usually efficient | Usually more computationally expensive |

**Recall:** *A MAC proves possession of a shared secret; a signature can be publicly verified.*

## 16.2.6 Digital Signatures

**Definition:** A cryptographic mechanism that allows a signer to generate a signature verifiable using a corresponding public key.

### Signing process

```
Message
   |
   v
Hash function
   |
   v
Message digest
   |
   v
Private-key signing operation
   |
   v
Digital signature
```

Verification:

```
Message + Signature + Public key
                |
                v
          Verification
                |
          +-----+-----+
          |           |
        Valid       Invalid
```

### Signature algorithms

- RSA-PSS
- ECDSA
- Ed25519 / EdDSA
- ML-DSA
- SLH-DSA

### Important properties

- Message integrity
- Signer-key authenticity
- Public verifiability
- Evidence supporting accountability and non-repudiation

Non-repudiation is not guaranteed by mathematics alone. Identity proofing, private-key custody, certificate validity, timestamping, audit trails, and legal context matter.

### Common applications

- Software signing
- Firmware updates
- Digital certificates
- Document signing
- Secure API authentication
- Payment-message authentication
- Code-signing and release pipelines

**Recall:** *A digital signature binds a message to a signing key.*

## 16.2.7 Key Derivation and Randomness

### Key Derivation Functions

A KDF derives cryptographic keys from input key material.

Examples:

- HKDF
- PBKDF2
- scrypt
- Argon2

Uses:

- Deriving encryption keys from a shared secret.
- Separating keys by purpose.
- Deriving password-based keys.
- Producing multiple session keys from one master secret.

### Random number generation

Cryptographic security depends on unpredictable values.

Types:

- PRNG: Pseudorandom Number Generator
- CSPRNG: Cryptographically Secure Pseudorandom Number Generator
- TRNG: True Random Number Generator, based on physical entropy sources

Common requirements:

- Adequate entropy
- Secure initialization
- Proper reseeding
- Unpredictable output
- Safe handling of generator state

Never use ordinary simulation-oriented random functions for cryptographic keys, tokens, or nonces.

**Recall:** *Strong cryptography cannot compensate for weak randomness.*

---

# 16.3 PKI, TLS and Secure Communication

## 16.3.1 Public Key Infrastructure

**PKI:** A framework for managing public keys, digital certificates, identities, trust relationships, and revocation.

### Components

| Component       | Purpose                                                |
| --------------- | ------------------------------------------------------ |
| CA              | Certificate Authority; issues and signs certificates   |
| RA              | Registration Authority; validates certificate requests |
| Certificate     | Binds a public key to an identity or subject           |
| CRL             | Certificate Revocation List                            |
| OCSP            | Online Certificate Status Protocol                     |
| Root CA         | Trust anchor                                           |
| Intermediate CA | Delegated certificate issuer                           |
| Repository      | Stores certificates and revocation information         |

### Certificate chain

```
             Root CA
                |
                | signs
                v
          Intermediate CA
                |
                | signs
                v
           Server Certificate
                |
                v
          Server Public Key
```

A verifier checks:

- Certificate signature chain
- Validity period
- Subject Alternative Name
- Key usage and extended key usage
- Certificate constraints
- Revocation status where applicable
- Trust anchor

### X.509 certificate structure

Common fields:

- Version
- Serial number
- Signature algorithm
- Issuer
- Validity period
- Subject
- Subject public key information
- Extensions
- CA signature

### Certificate formats

| Format    | Typical use                                   |
| --------- | --------------------------------------------- |
| PEM       | Base64-encoded certificate/key container      |
| DER       | Binary ASN.1 encoding                         |
| CER       | Common certificate file extension             |
| CRT       | Common certificate file extension             |
| P12 / PFX | PKCS#12 certificate and private-key container |
| CSR       | Certificate Signing Request                   |
| JKS       | Java KeyStore                                 |
| PKCS#8    | Private-key information format                |

A file extension does not always identify the actual encoding or contents. Inspect the format and protect private-key material.

**Recall:** *PKI connects identities, public keys, certificates, and trust.*

## 16.3.2 TLS

**TLS:** Transport Layer Security protects communication between network endpoints.

It provides:

- Confidentiality
- Integrity
- Server authentication
- Optional client authentication

### TLS 1.3 handshake

Simplified handshake:

```
Client                              Server
  |                                    |
  |--------- ClientHello ------------>|
  |          key share                 |
  |                                    |
  |<-------- ServerHello --------------|
  |          key share                 |
  |<-------- EncryptedExtensions ------|
  |<-------- Certificate --------------|
  |<-------- CertificateVerify --------|
  |<-------- Finished -----------------|
  |                                    |
  |--------- Finished ---------------->|
  |                                    |
  |<====== Encrypted application =====>|
```

TLS 1.3 normally uses ephemeral key agreement to derive session keys.

### Forward secrecy

Forward secrecy means compromise of a long-term authentication private key does not, by itself, reveal previously established session keys.

Ephemeral Diffie–Hellman key exchange is commonly used to achieve this property.

### Mutual TLS

**mTLS:** Both client and server authenticate using certificates.

```
Client certificate  ---> Server verifies
Server certificate  ---> Client verifies
```

Typical applications:

- Service-to-service authentication
- Device identity
- Payment terminal communication
- Internal APIs
- Zero-trust architectures

### TLS operational best practices

- Prefer TLS 1.3; support TLS 1.2 only where necessary.
- Disable obsolete protocols and weak cipher suites.
- Validate certificates and hostnames.
- Protect private keys.
- Use secure certificate renewal.
- Monitor expiration and revocation.
- Avoid disabling certificate verification in production.
- Use secure random number generation.
- Configure appropriate client authentication where needed.

**Recall:** *TLS protects the channel; application authorization still protects the resource.*

## 16.3.3 Secure Communication Protocols

| Protocol  | Security mechanism / use                     |
| --------- | -------------------------------------------- |
| HTTPS     | HTTP over TLS                                |
| SSH       | Secure remote administration and tunneling   |
| SFTP      | File transfer over SSH                       |
| IPsec     | Network-layer security                       |
| WireGuard | Modern VPN protocol                          |
| WPA3      | Wireless network security                    |
| DNSSEC    | DNS data origin authentication and integrity |
| DoT       | DNS over TLS                                 |
| DoH       | DNS over HTTPS                               |
| SNMPv3    | Secure network management                    |

Secure transport does not eliminate application-layer threats such as authorization failures, injection, or insecure business logic.

## 16.3.4 Key Management

Cryptographic key lifecycle:

```
Generate
   |
   v
Register / Provision
   |
   v
Distribute securely
   |
   v
Store and protect
   |
   v
Use and monitor
   |
   v
Rotate / Renew
   |
   v
Revoke when necessary
   |
   v
Destroy securely
```

### HSM

**Hardware Security Module:** A specialized device that protects cryptographic keys and performs cryptographic operations within a controlled hardware boundary.

Typical functions:

- Key generation
- Key storage
- Cryptographic signing
- Encryption and decryption
- PIN-related operations
- Key derivation
- Secure key import and export under controlled policies

### KMS

**Key Management Service:** A service that manages cryptographic keys and access policies, often integrated with cloud infrastructure.

### HSM vs KMS

| HSM                                         | KMS                                                   |
| ------------------------------------------- | ----------------------------------------------------- |
| Hardware-backed cryptographic protection    | Key lifecycle management service                      |
| Can operate as dedicated hardware           | Often a managed service                               |
| Provides protected cryptographic operations | Provides policy, audit, and key-management interfaces |
| May be integrated with KMS                  | May use HSM-backed key protection                     |

### Payment cryptography concepts

Payment systems commonly involve:

- PIN encryption
- PIN blocks
- DUKPT
- TMK and working keys
- Remote Key Injection
- Remote Key Loading
- TR-31 key blocks
- TR-34 key distribution
- HSM-based key operations
- EMV cryptographic functions

These require strict key separation, controlled ceremonies, tamper protection, access logging, and compliance with applicable payment-security standards.

**Recall:** *Cryptographic key custody is as important as the algorithm.*

---

# 16.4 Application and Web Security

## 16.4.1 Web Security Model

### Same-Origin Policy

The browser's Same-Origin Policy restricts how scripts from one origin interact with resources from another.

An origin consists of:

[\
Origin = Scheme + Host + Port\
]

For example, these are different origins:

```
https://example.com
http://example.com
https://api.example.com
https://example.com:8443
```

### CORS

**Cross-Origin Resource Sharing:** A browser mechanism allowing servers to declare which cross-origin requests are permitted.

CORS is not an authentication mechanism or a replacement for server-side authorization.

### CSP

**Content Security Policy:** A browser security mechanism restricting the sources and execution of content.

Useful directives:

- `default-src`
- `script-src`
- `style-src`
- `img-src`
- `connect-src`
- `frame-ancestors`
- `object-src`

A restrictive policy can reduce the impact of some XSS attacks.

### Cookie security

Important attributes:

| Attribute         | Purpose                                     |
| ----------------- | ------------------------------------------- |
| HttpOnly          | Prevents JavaScript from reading the cookie |
| Secure            | Sends cookie only over secure transport     |
| SameSite          | Restricts cross-site cookie sending         |
| Domain            | Controls applicable domains                 |
| Path              | Controls applicable URL paths               |
| Max-Age / Expires | Controls lifetime                           |

**Recall:** *Browser security controls reduce cross-origin and script-related risks.*

## 16.4.2 OWASP Top 10

The OWASP Top 10 is an awareness document identifying important web application security risks. The 2021 edition contains:

| Rank | Category                                   |
| ---- | ------------------------------------------ |
| A01  | Broken Access Control                      |
| A02  | Cryptographic Failures                     |
| A03  | Injection                                  |
| A04  | Insecure Design                            |
| A05  | Security Misconfiguration                  |
| A06  | Vulnerable and Outdated Components         |
| A07  | Identification and Authentication Failures |
| A08  | Software and Data Integrity Failures       |
| A09  | Security Logging and Monitoring Failures   |
| A10  | Server-Side Request Forgery (SSRF)         |

The OWASP Top 10 is not an exhaustive security standard or a complete testing methodology.

Related resources:

- OWASP ASVS — Application Security Verification Standard
- OWASP Testing Guide
- OWASP Cheat Sheet Series
- OWASP API Security Top 10
- OWASP SAMM — Software Assurance Maturity Model

**Recall:** *Use OWASP to structure application-security awareness and verification.*

## 16.4.3 Injection Attacks

**Injection:** An attacker causes untrusted input to be interpreted as part of a command, query, or executable expression.

### Main categories

- SQL injection
- NoSQL injection
- OS command injection
- LDAP injection
- XML injection
- Server-side template injection
- Expression-language injection
- Header injection

### SQL injection

The root cause is usually unsafe construction of SQL statements using untrusted input.

**Prevention:**

- Parameterized queries.
- Prepared statements.
- Safe ORM/query-builder usage.
- Least-privilege database accounts.
- Input validation.
- Restricted database functions and permissions.
- Security testing.

### Command injection

The root cause is allowing untrusted input to influence operating-system command interpretation.

**Prevention:**

- Avoid shell execution where possible.
- Prefer direct APIs and library calls.
- Pass arguments separately rather than building shell strings.
- Validate against strict allowlists.
- Run processes with restricted privileges.
- Isolate execution environments.

**Recall:** *Separate data from executable instructions.*

## 16.4.4 Cross-Site Scripting

**XSS:** A vulnerability that allows attacker-controlled script content to execute in a victim's browser context.

### Types

| Type          | Description                                                       |
| ------------- | ----------------------------------------------------------------- |
| Stored XSS    | Malicious content is stored and later served                      |
| Reflected XSS | Input is reflected in a response                                  |
| DOM-based XSS | Client-side code processes unsafe data into an executable context |

### Prevention

- Context-aware output encoding.
- Safe DOM APIs.
- Avoid unsafe HTML insertion.
- Sanitize HTML when rich text is required.
- Use CSP as defense in depth.
- Validate input according to business rules.
- Use secure framework defaults.

Input validation alone does not replace output encoding.

**Recall:** *Untrusted content must not become executable browser code.*

## 16.4.5 Cross-Site Request Forgery

**CSRF:** An attacker causes a user's authenticated browser to submit an unintended request to a website.

### Defenses

- Anti-CSRF tokens.
- SameSite cookies.
- Origin and Referer validation where appropriate.
- Reauthentication for sensitive operations.
- Avoid state-changing GET requests.
- Proper session handling.

CSRF is distinct from XSS. XSS can often undermine CSRF defenses because malicious script may operate within the application's origin.

**Recall:** *CSRF abuses the browser's authenticated session.*

## 16.4.6 Other Application Security Threats

| Threat                | Description                               | Main defenses                                                |
| --------------------- | ----------------------------------------- | ------------------------------------------------------------ |
| SSRF                  | Server makes attacker-influenced requests | Egress controls, destination allowlists, metadata protection |
| IDOR / BOLA           | User accesses another user's object       | Object-level authorization                                   |
| Path traversal        | Access outside intended filesystem paths  | Canonicalization, allowlists, safe APIs                      |
| File upload abuse     | Malicious or unexpected uploaded files    | Type validation, scanning, isolated storage                  |
| Deserialization flaws | Unsafe reconstruction of objects          | Safe formats, integrity checks, strict types                 |
| Open redirect         | Redirect to untrusted destination         | Allowlisted redirect targets                                 |
| Request smuggling     | Inconsistent HTTP message interpretation  | Consistent parsing and proxy configuration                   |
| Clickjacking          | UI is framed to deceive users             | CSP `frame-ancestors`, appropriate frame controls            |
| Race condition        | Timing permits an unintended state        | Atomic operations, locking, transaction design               |
| Business logic abuse  | Valid features used in unintended ways    | Domain-level controls and abuse testing                      |

## 16.4.7 API Security

### API security requirements

- Strong authentication.
- Object-level and function-level authorization.
- Input and output validation.
- Rate limiting and quotas.
- Secure error handling.
- TLS.
- Audit logging.
- Secret protection.
- API inventory and version management.
- Protection against replay and abuse.
- Safe pagination and resource limits.

### Common API vulnerabilities

- Broken Object Level Authorization (BOLA)
- Broken Function Level Authorization
- Excessive data exposure
- Mass assignment
- Unrestricted resource consumption
- Weak authentication
- SSRF
- Security misconfiguration
- Unsafe API consumption

### API security architecture

```
Client
  |
  v
TLS
  |
  v
API Gateway
  |
  +---- Authentication
  |
  +---- Rate limiting
  |
  +---- Request validation
  |
  v
Application service
  |
  +---- Authorization
  |
  +---- Business rules
  |
  v
Database / External service
```

**Recall:** *An authenticated API request is not automatically an authorized request.*

---

# 16.5 Systems, Network and Endpoint Security

## 16.5.1 Operating System Security

Operating-system security protects processes, memory, files, devices, users, and privileged operations.

### Core mechanisms

- User and group permissions
- Process isolation
- Memory protection
- System-call restrictions
- Mandatory access control
- Secure boot
- Kernel hardening
- Filesystem permissions
- Auditing
- Patch management

### Linux security mechanisms

| Mechanism          | Purpose                                                         |
| ------------------ | --------------------------------------------------------------- |
| DAC                | Traditional user/group permissions                              |
| SELinux            | Mandatory access control                                        |
| AppArmor           | Profile-based mandatory access control                          |
| seccomp            | Restricts system calls                                          |
| Linux capabilities | Divides root privileges into smaller units                      |
| Namespaces         | Isolate resource views                                          |
| cgroups            | Control and account for resource usage                          |
| Linux audit        | Records security-relevant events                                |
| eBPF               | Programmable kernel-level observation and enforcement use cases |

### Privilege separation

Separate privileged operations from ordinary application processing.

Example:

```
Unprivileged application
          |
          v
Narrow privileged interface
          |
          v
Restricted privileged helper
          |
          v
Protected resource
```

This reduces the impact of application compromise.

## 16.5.2 Sandboxing and Isolation

**Sandboxing:** Restricting the capabilities and resources of an application or process to limit damage.

### Techniques

- Process isolation
- Filesystem isolation
- Network isolation
- Namespaces
- seccomp
- SELinux / AppArmor
- Containers
- Virtual machines
- WebAssembly sandboxes
- MicroVMs

### Containers vs virtual machines

| Containers                                            | Virtual machines                                   |
| ----------------------------------------------------- | -------------------------------------------------- |
| Share host kernel                                     | Run a guest OS kernel                              |
| Lightweight                                           | Higher overhead                                    |
| Fast startup                                          | Usually slower startup                             |
| Process-level isolation                               | Hardware-virtualized isolation                     |
| Kernel vulnerabilities can affect multiple containers | Stronger kernel boundary when correctly configured |

Containers are not a complete security boundary in every threat model.

### WebAssembly

WebAssembly provides a portable execution format with a constrained execution environment.

Applications include:

- Plugin systems
- Edge computing
- Sandboxed extensions
- Portable application components

**Recall:** *Isolation limits the blast radius of compromise.*

## 16.5.3 Exploit Mitigations

| Mitigation            | Purpose                                       |
| --------------------- | --------------------------------------------- |
| ASLR                  | Randomizes memory layout                      |
| DEP / NX              | Prevents execution from non-executable memory |
| Stack canaries        | Detects certain stack corruption              |
| CFI                   | Restricts control-flow transfers              |
| PIE                   | Enables executable address randomization      |
| RELRO                 | Protects relocation-related memory            |
| SafeStack             | Separates selected stack data                 |
| Shadow stacks         | Protect return-address integrity              |
| Memory-safe languages | Eliminate or reduce classes of memory errors  |

### ASLR

Address Space Layout Randomization makes memory addresses less predictable.

### DEP / NX

Marks memory regions as non-executable, helping prevent execution of injected data.

### Stack canaries

A guard value is placed near sensitive stack data. Unexpected modification can indicate memory corruption.

### Control Flow Integrity

CFI restricts execution to valid control-flow paths.

### Memory safety

Languages such as Rust provide strong memory-safety guarantees under safe-language rules. Unsafe blocks, FFI, hardware interfaces, and logic errors still require careful review.

**Recall:** *Exploit mitigations make vulnerability exploitation harder; they do not remove the underlying bug.*

## 16.5.4 Malware and Malicious Code

### Malware categories

| Type             | Description                                                       |
| ---------------- | ----------------------------------------------------------------- |
| Virus            | Attaches to files or programs and replicates when executed        |
| Worm             | Self-propagates between systems                                   |
| Trojan           | Appears legitimate but performs malicious actions                 |
| Ransomware       | Denies access to data or systems, often demanding payment         |
| Rootkit          | Conceals malicious activity or privileged access                  |
| Spyware          | Collects information without authorization                        |
| Keylogger        | Captures keystrokes                                               |
| Bot              | Compromised device controlled remotely                            |
| Backdoor         | Hidden or unauthorized access mechanism                           |
| Wiper            | Destroys data or disrupts systems                                 |
| Bootkit          | Targets boot processes or firmware                                |
| Fileless malware | Operates primarily through legitimate system mechanisms or memory |

### Malware analysis

Two broad approaches:

- **Static analysis:** Inspect files without executing them.
- **Dynamic analysis:** Observe behavior in a controlled environment.

Additional techniques:

- Memory analysis
- Network traffic analysis
- Behavioral analysis
- Sandbox execution
- Reverse engineering
- Threat intelligence correlation

### Defensive controls

- Endpoint detection and response
- Application allowlisting
- Email security
- Network segmentation
- Secure backups
- Patch management
- Least privilege
- Threat hunting
- Incident response preparation

**Recall:** *Understand malware behavior to detect and contain it.*

## 16.5.5 Reverse Engineering

**Reverse engineering:** Analyzing software or hardware to understand its structure, behavior, interfaces, and implementation.

### Techniques

- Disassembly
- Decompilation
- Debugging
- Dynamic instrumentation
- Binary format analysis
- Protocol analysis
- Firmware analysis
- Memory inspection

### Tools

| Tool         | Purpose                               |
| ------------ | ------------------------------------- |
| Ghidra       | Reverse engineering and decompilation |
| IDA          | Disassembly and analysis              |
| Binary Ninja | Binary analysis                       |
| GDB          | Debugging                             |
| LLDB         | Debugging                             |
| x64dbg       | Windows debugging                     |
| radare2      | Binary analysis framework             |
| Cutter       | GUI for radare2                       |
| Frida        | Dynamic instrumentation               |
| Wireshark    | Network protocol analysis             |
| Binwalk      | Firmware analysis                     |

Perform analysis only on software and devices you own or are authorized to inspect.

### Static vs dynamic analysis

| Static                              | Dynamic                             |
| ----------------------------------- | ----------------------------------- |
| No execution required               | Executes the target                 |
| Examines structure and instructions | Observes runtime behavior           |
| Can miss runtime-dependent behavior | Can miss unexecuted paths           |
| Useful for broad code inspection    | Useful for behavioral understanding |

**Recall:** *Reverse engineering reveals how a system behaves beneath its interface.*

---

# 16.6 Network and Infrastructure Security

## 16.6.1 Network Security Foundations

Network security protects communication, network devices, infrastructure, and services.

### Security controls

- Firewalls
- Network segmentation
- IDS
- IPS
- VPNs
- Secure routing
- DNS security
- NAC
- DDoS protection
- Network access monitoring

### Firewall types

| Type                     | Description                                |
| ------------------------ | ------------------------------------------ |
| Packet filtering         | Filters by IP, protocol, and port          |
| Stateful                 | Tracks connection state                    |
| Application proxy        | Intermediates application traffic          |
| Next-generation firewall | Adds application and threat-aware controls |
| Host firewall            | Protects an individual endpoint            |
| Web Application Firewall | Filters HTTP application traffic           |

### IDS vs IPS

- **IDS:** Detects suspicious activity and generates alerts.
- **IPS:** Can actively block suspicious traffic.

### Network segmentation

Divide networks into controlled security zones.

```
Internet
   |
   v
Perimeter firewall
   |
   +-------- DMZ
   |           |
   |        Public API
   |
   v
Internal firewall
   |
   +-------- Application zone
   |
   +-------- Database zone
   |
   +-------- Management zone
```

Segmentation limits lateral movement and restricts access between systems.

## 16.6.2 VPN and Secure Tunneling

**VPN:** A virtual private network creates a protected communication tunnel over another network.

Common technologies:

- IPsec
- WireGuard
- OpenVPN
- SSL/TLS VPN solutions

VPN security depends on authentication, key management, endpoint security, configuration, and traffic policy.

## 16.6.3 Wireless Security

### Wi-Fi security

| Standard | Notes                                          |
| -------- | ---------------------------------------------- |
| WEP      | Broken; obsolete                               |
| WPA      | Legacy improvement over WEP                    |
| WPA2     | Commonly uses AES-CCMP                         |
| WPA3     | Stronger modern authentication and protections |

### Wireless security practices

- Use WPA3 where supported.
- Disable WPS where unnecessary.
- Use strong authentication.
- Separate guest and internal networks.
- Monitor unauthorized access points.
- Keep firmware updated.
- Use enterprise authentication where appropriate.

## 16.6.4 Network Monitoring and Detection

Useful technologies:

- Zeek
- Suricata
- Snort
- Wireshark
- tcpdump
- Security Onion
- Wazuh
- Elastic Security

Detection sources:

- DNS logs
- Firewall logs
- Proxy logs
- Flow records
- Authentication logs
- Endpoint telemetry
- Network packet metadata

**Recall:** *Secure networks through segmentation, controlled access, and continuous visibility.*

---

# 16.7 Security Engineering and Secure Development

## 16.7.1 Secure Software Development Lifecycle

Security should be integrated throughout software development.

```
Requirements
     |
     v
Threat modeling
     |
     v
Secure architecture
     |
     v
Secure implementation
     |
     v
Security testing
     |
     v
Secure release
     |
     v
Monitoring and response
     |
     +------> Continuous improvement
```

### Secure SDLC practices

| Phase          | Security activity                         |
| -------------- | ----------------------------------------- |
| Requirements   | Define security and privacy requirements  |
| Design         | Threat modeling and architecture review   |
| Implementation | Secure coding and code review             |
| Testing        | SAST, DAST, SCA, fuzzing                  |
| Deployment     | Secure configuration and artifact signing |
| Operations     | Monitoring, patching, incident response   |

## 16.7.2 Security Testing

### Testing categories

- SAST: Static Application Security Testing
- DAST: Dynamic Application Security Testing
- IAST: Interactive Application Security Testing
- SCA: Software Composition Analysis
- MAST: Mobile Application Security Testing
- Fuzz testing
- Penetration testing
- Configuration assessment
- Infrastructure security testing

### Tools

| Tool                 | Purpose                            |
| -------------------- | ---------------------------------- |
| Semgrep              | Static analysis                    |
| CodeQL               | Code security analysis             |
| SonarQube            | Code quality and security analysis |
| Bandit               | Python security linting            |
| Gitleaks             | Secret detection                   |
| Trivy                | Container and dependency scanning  |
| OWASP ZAP            | Web security testing               |
| Burp Suite Community | Web application testing            |
| Nuclei               | Template-based security scanning   |
| Syft                 | SBOM generation                    |
| Grype                | Vulnerability scanning             |

### Testing comparison

| SAST                                    | DAST                                   |
| --------------------------------------- | -------------------------------------- |
| Analyzes source or compiled code        | Tests a running application            |
| Finds certain implementation weaknesses | Finds externally observable weaknesses |
| Can run early in development            | Requires a testable deployment         |
| May produce false positives             | May miss unreachable code paths        |

No single testing method can prove an application secure.

## 16.7.3 Secure Coding

Important practices:

- Validate untrusted input.
- Encode output appropriately.
- Use parameterized database queries.
- Avoid unsafe deserialization.
- Use memory-safe APIs and languages.
- Handle errors securely.
- Protect secrets.
- Avoid hardcoded credentials.
- Apply least privilege.
- Use cryptographic libraries correctly.
- Avoid custom cryptographic algorithms.
- Use secure randomness.
- Review dependencies.
- Protect against race conditions.
- Apply secure defaults.

### Memory safety in C and embedded systems

C provides low-level control but requires disciplined memory management.

Common risk classes:

- Buffer overflow
- Use-after-free
- Double free
- Integer overflow
- Out-of-bounds access
- Format-string vulnerabilities
- Uninitialized memory
- Race conditions

Mitigations:

- Bounds checking
- Defensive parsing
- Static analysis
- Compiler hardening
- Stack protection
- Fuzz testing
- Code review
- Memory-safe abstractions
- Careful handling of DMA and shared memory

### Rust security considerations

Rust reduces many memory-safety risks through ownership and borrowing rules.

However, security still requires attention to:

- Unsafe blocks
- FFI boundaries
- Dependency vulnerabilities
- Authorization logic
- Cryptographic protocol design
- Input validation
- Concurrency logic
- Resource exhaustion

**Recall:** *Memory safety is essential, but secure business logic is equally important.*

## 16.7.4 Supply-Chain Security

Software supply-chain security protects dependencies, build systems, development tools, artifacts, and deployment infrastructure.

### Main risks

- Vulnerable dependencies
- Malicious packages
- Compromised build pipelines
- Dependency confusion
- Typosquatting
- Compromised signing keys
- Untrusted binaries
- Build-system compromise
- Unverified updates

### Defensive practices

- SBOM generation
- Dependency pinning
- Vulnerability scanning
- Package provenance
- Reproducible builds
- Artifact signing
- Trusted registries
- Protected CI/CD identities
- Short-lived build credentials
- Dependency review
- Release verification

### Important technologies

| Technology          | Purpose                                      |
| ------------------- | -------------------------------------------- |
| SBOM                | Software Bill of Materials                   |
| SPDX                | SBOM and software-license specification      |
| CycloneDX           | SBOM and software-supply-chain specification |
| Sigstore            | Signing and verification ecosystem           |
| SLSA                | Supply-chain Levels for Software Artifacts   |
| in-toto             | Supply-chain integrity framework             |
| Reproducible builds | Rebuild artifacts from controlled inputs     |
| Cosign              | Artifact signing and verification            |

**Recall:** *Trust must extend from source code to the final deployed artifact.*

---

# 16.8 Security Operations and Governance

## 16.8.1 Security Operations Center

**SOC:** A Security Operations Center monitors, detects, investigates, and coordinates responses to security events.

### SOC components

- SIEM
- SOAR
- EDR
- XDR
- IDS/IPS
- Threat intelligence
- Vulnerability management
- Case management
- Incident response

### SIEM

Security Information and Event Management aggregates and correlates logs and security events.

### SOAR

Security Orchestration, Automation and Response coordinates repeatable security workflows.

### EDR and XDR

- **EDR:** Endpoint detection and response.
- **XDR:** Correlates security telemetry across multiple domains.

### SOC workflow

```
Collect telemetry
       |
       v
Normalize and correlate
       |
       v
Detect suspicious activity
       |
       v
Triage alert
       |
       v
Investigate
       |
       v
Contain and remediate
       |
       v
Document and improve
```

## 16.8.2 Incident Response

Incident response is the organized process for handling security incidents.

### Main phases

1. Preparation
2. Detection and analysis
3. Containment
4. Eradication
5. Recovery
6. Lessons learned

### Incident response considerations

- Preserve evidence.
- Maintain chain of custody.
- Establish incident severity.
- Identify affected assets.
- Contain compromised identities and systems.
- Rotate exposed credentials and keys.
- Restore from trusted backups.
- Validate recovery.
- Notify stakeholders according to applicable requirements.
- Conduct post-incident analysis.

### Digital forensics

Digital forensics involves collecting, preserving, examining, and presenting digital evidence.

Domains:

- Disk forensics
- Memory forensics
- Network forensics
- Mobile forensics
- Cloud forensics
- Malware forensics

Evidence integrity requires careful handling, documentation, and cryptographic verification where appropriate.

## 16.8.3 Vulnerability Management

A vulnerability management lifecycle:

```
Asset inventory
      |
      v
Vulnerability discovery
      |
      v
Risk assessment
      |
      v
Prioritization
      |
      v
Remediation
      |
      v
Validation
      |
      v
Continuous monitoring
```

### CVE and CVSS

- **CVE:** Common Vulnerabilities and Exposures; identifies publicly disclosed vulnerabilities.
- **CVSS:** Common Vulnerability Scoring System; measures vulnerability severity.

CVSS is not the same as organizational risk. Actual priority also depends on exposure, exploit availability, asset importance, business impact, and compensating controls.

### Other useful concepts

- CWE: Common Weakness Enumeration
- CPE: Common Platform Enumeration
- EPSS: Exploit Prediction Scoring System
- KEV: Known Exploited Vulnerabilities catalog
- VEX: Vulnerability Exploitability eXchange

## 16.8.4 Security Frameworks and Standards

| Framework / Standard         | Scope                                             |
| ---------------------------- | ------------------------------------------------- |
| NIST Cybersecurity Framework | Cybersecurity risk management                     |
| NIST SP 800-53               | Security and privacy controls                     |
| NIST SP 800-61               | Incident handling guidance                        |
| ISO/IEC 27001                | Information security management system            |
| ISO/IEC 27002                | Security controls guidance                        |
| CIS Controls                 | Prioritized cybersecurity safeguards              |
| SOC 2                        | Controls and assurance reporting                  |
| PCI DSS                      | Payment card data security                        |
| PCI PIN Security             | PIN processing and key-management security        |
| PCI PTS                      | Payment terminal security                         |
| PCI P2PE                     | Point-to-point encryption                         |
| OWASP ASVS                   | Application security verification                 |
| IEC 62443                    | Industrial automation and control-system security |
| Common Criteria              | Security evaluation framework                     |

Standards and compliance programs have different scopes. Compliance does not guarantee that a system is secure.

## 16.8.5 Security Governance and Risk

Security governance aligns security objectives with business, legal, operational, and technical requirements.

Key activities:

- Security policies
- Risk assessments
- Control ownership
- Audit and assurance
- Third-party risk management
- Data classification
- Security awareness
- Regulatory compliance
- Business continuity
- Disaster recovery

### Risk treatment

| Strategy | Meaning                            |
| -------- | ---------------------------------- |
| Avoid    | Stop the risky activity            |
| Mitigate | Reduce likelihood or impact        |
| Transfer | Shift some financial risk          |
| Accept   | Retain risk within approved limits |

**Recall:** *Security operations detect and respond; governance defines how risk is managed.*

---

# 16.9 Advanced Cryptography and Privacy Engineering

## 16.9.1 Zero Trust Architecture

**Zero Trust:** A security architecture that avoids implicit trust based on network location or previous access.

Core principles:

- Verify explicitly.
- Use least privilege.
- Assume breach.

### Components

- Identity provider
- Device posture assessment
- Policy engine
- Policy administrator
- Policy enforcement point
- Resource gateway
- Continuous monitoring

```
User + Device
      |
      v
Identity and device verification
      |
      v
Policy decision
      |
      v
Policy enforcement
      |
      v
Protected resource
```

### Microsegmentation

Divides infrastructure into smaller security zones with fine-grained communication policies.

Benefits:

- Limits lateral movement.
- Reduces unnecessary trust.
- Restricts compromised workloads.
- Improves policy visibility.

Zero trust is not a product or a single deployment. It is an architectural and operational approach.

## 16.9.2 Post-Quantum Cryptography

**Post-Quantum Cryptography (PQC):** Cryptographic algorithms designed to resist attacks from both classical and sufficiently capable quantum computers.

### Quantum threat

Shor's algorithm can efficiently solve the mathematical problems underlying widely used RSA and elliptic-curve public-key systems on a sufficiently capable fault-tolerant quantum computer.

Grover's algorithm offers a quadratic speedup for unstructured search, affecting the security margins of symmetric cryptography and hash-based constructions.

### Main PQC families

| Family        | Mathematical basis     | Typical use                         |
| ------------- | ---------------------- | ----------------------------------- |
| Lattice-based | Lattice problems       | KEMs and signatures                 |
| Hash-based    | Hash-function security | Digital signatures                  |
| Code-based    | Error-correcting codes | Key encapsulation                   |
| Multivariate  | Polynomial systems     | Research and selected constructions |

### Important standardized algorithms

The following NIST standards are central to the current PQC transition:

| Standard | Algorithm | Purpose                         |
| -------- | --------- | ------------------------------- |
| FIPS 203 | ML-KEM    | Key encapsulation               |
| FIPS 204 | ML-DSA    | Digital signatures              |
| FIPS 205 | SLH-DSA   | Stateless hash-based signatures |

Other algorithm families, including code-based cryptography, remain relevant to the broader PQC landscape.

Historical names:

- CRYSTALS-Kyber → ML-KEM
- CRYSTALS-Dilithium → ML-DSA
- SPHINCS+ → SLH-DSA

### Hybrid cryptography

A hybrid design combines classical and post-quantum mechanisms during migration.

Example:

```
Classical key agreement
          +
Post-quantum KEM
          |
          v
Combined key material
          |
          v
Key derivation
          |
          v
Symmetric session encryption
```

### Migration concerns

- Cryptographic inventory.
- Long-lived encrypted data.
- Certificate and protocol compatibility.
- Hardware support.
- Performance and memory constraints.
- Secure firmware updates.
- Key lifecycle changes.
- Interoperability testing.

**Recall:** *PQC protects public-key cryptography against future quantum capabilities.*

## 16.9.3 Zero-Knowledge Proofs

**Zero-Knowledge Proof (ZKP):** A protocol that allows one party to prove a statement is true without revealing the underlying secret information.

### Three classical properties

1. **Completeness:** A valid statement can be proven by an honest prover.
2. **Soundness:** An invalid statement should not be accepted except with negligible probability.
3. **Zero knowledge:** The verifier learns nothing beyond the truth of the statement.

### Example

A user proves that they satisfy an age requirement without disclosing their exact birth date.

### ZKP categories

| Type                | Description                                           |
| ------------------- | ----------------------------------------------------- |
| Interactive ZKP     | Prover and verifier exchange messages                 |
| Non-interactive ZKP | Proof can be verified without an interactive exchange |
| zk-SNARK            | Succinct non-interactive argument of knowledge        |
| zk-STARK            | Scalable transparent argument of knowledge            |

### Applications

- Privacy-preserving identity
- Confidential transactions
- Blockchain scaling
- Private membership proofs
- Selective disclosure
- Verifiable computation

### Trade-offs

- Proof-generation cost
- Verification cost
- Proof size
- Trusted setup requirements for some constructions
- Implementation complexity
- Circuit and constraint design

**Recall:** *Prove a claim without revealing the secret behind it.*

## 16.9.4 Differential Privacy

**Differential Privacy (DP):** A mathematical framework for limiting how much the output of a computation reveals about an individual in a dataset.

### Formal definition

A randomized mechanism (M) satisfies (\epsilon)-differential privacy if, for every pair of adjacent datasets (D,D') and every possible output set (S):

[\
P[M(D)\in S]\
\leq\
e^\epsilon P[M(D')\in S]\
]

Here:

- (D,D'): Datasets differing by one protected individual's record.
- (M): Randomized mechanism.
- (\epsilon): Privacy-loss parameter.
- (S): A set of possible outputs.

Smaller (\epsilon) generally provides stronger privacy, with utility trade-offs.

### Mechanisms

- Laplace mechanism
- Gaussian mechanism
- Exponential mechanism

### Important concepts

- Global sensitivity
- Local sensitivity
- Privacy budget
- Composition
- Central DP
- Local DP
- Rényi differential privacy

### Applications

- Population statistics
- Privacy-preserving analytics
- Machine-learning training
- Telemetry collection
- Public statistical reporting

Differential privacy is not equivalent to anonymization or encryption. It provides a quantifiable bound on information leakage through released outputs.

**Recall:** *Add carefully calibrated randomness to limit individual disclosure.*

## 16.9.5 Homomorphic Encryption

**Homomorphic Encryption (HE):** Enables computation on encrypted data without first decrypting it.

Conceptually:

[\
Enc(a)\ \circ\ Enc(b)\
]

can produce an encrypted result corresponding to a supported operation on (a) and (b).

### Categories

| Type                  | Capability                                  |
| --------------------- | ------------------------------------------- |
| Partially homomorphic | Supports a limited operation                |
| Somewhat homomorphic  | Supports limited combinations of operations |
| Leveled homomorphic   | Supports circuits up to a selected depth    |
| Fully homomorphic     | Supports arbitrary supported computations   |

### Applications

- Privacy-preserving cloud computation
- Confidential analytics
- Private machine learning
- Encrypted database operations
- Secure multi-party workflows

### Limitations

- High computational overhead
- Large ciphertexts
- Complex parameter selection
- Restricted practical workloads
- Difficult implementation and verification

**Recall:** *Compute on ciphertext without exposing plaintext.*

## 16.9.6 Secure Multi-Party Computation

**MPC:** A collection of cryptographic protocols allowing multiple parties to jointly compute a function without revealing their private inputs to one another beyond the permitted output.

Example:

Two organizations calculate a shared statistic without exchanging their raw customer records.

### Techniques

- Secret sharing
- Garbled circuits
- Oblivious transfer
- Threshold cryptography
- Distributed key generation

### Applications

- Collaborative analytics
- Private financial computation
- Distributed signing
- Privacy-preserving machine learning

MPC and homomorphic encryption solve related but different problems and may be combined.

## 16.9.7 Confidential Computing

**Confidential Computing:** Protects data while it is being processed using hardware-supported trusted execution environments.

### Security states of data

| State      | Protection                                     |
| ---------- | ---------------------------------------------- |
| At rest    | Storage encryption                             |
| In transit | Transport encryption                           |
| In use     | Confidential computing and related protections |

### Trusted Execution Environments

A TEE provides an isolated execution environment designed to protect selected code and data from other software, including some privileged software.

Examples of technology families:

- Intel SGX
- AMD SEV
- ARM TrustZone
- ARM Confidential Compute Architecture
- RISC-V confidential-computing research

### Remote attestation

Attestation allows a remote party to evaluate evidence about the platform and the code running within a protected environment.

It can support decisions such as whether sensitive data should be released to a workload.

### Limitations

- Side-channel risks
- Hardware trust assumptions
- Firmware and microcode vulnerabilities
- Attestation complexity
- Deployment and lifecycle management

**Recall:** *Confidential computing protects selected data and code during execution.*

## 16.9.8 Privacy Engineering

Privacy engineering embeds privacy controls into systems from design through retirement.

### Core concepts

- Data minimization
- Purpose limitation
- Consent and lawful basis
- Retention limitation
- Pseudonymization
- Anonymization
- Encryption
- Access control
- Data subject rights
- Privacy impact assessments

### Privacy techniques

| Technique            | Purpose                                                |
| -------------------- | ------------------------------------------------------ |
| Encryption           | Protects confidentiality                               |
| Tokenization         | Replaces sensitive values with tokens                  |
| Pseudonymization     | Reduces direct identifiability                         |
| Anonymization        | Attempts to prevent re-identification                  |
| Differential privacy | Limits individual influence on released outputs        |
| Data minimization    | Reduces collected information                          |
| Synthetic data       | Creates artificial datasets with controlled properties |

Pseudonymized data may still be personal data if re-identification is possible.

**Recall:** *Collect less, retain less, expose less.*

---

# 16.10 Specialized Security Domains

## 16.10.1 Cloud Security

Cloud security covers infrastructure, platforms, workloads, identities, storage, networking, and managed services.

### Shared responsibility model

Cloud providers and customers share security responsibilities, with exact boundaries depending on the service model.

| Layer                           | IaaS     | PaaS              | SaaS                                        |
| ------------------------------- | -------- | ----------------- | ------------------------------------------- |
| Physical infrastructure         | Provider | Provider          | Provider                                    |
| Virtualization                  | Provider | Provider          | Provider                                    |
| Operating system                | Customer | Usually provider  | Provider                                    |
| Application                     | Customer | Shared / customer | Provider                                    |
| Data and identity configuration | Customer | Customer          | Customer responsibility remains significant |

### Key controls

- Cloud IAM
- Network security groups
- Private endpoints
- Secrets management
- Storage encryption
- Workload identity
- Cloud audit logs
- Configuration monitoring
- Container and image scanning
- Cloud security posture management

## 16.10.2 Container and Kubernetes Security

Important controls:

- Trusted base images
- Image scanning
- Non-root containers
- Read-only filesystems where possible
- Restricted Linux capabilities
- Resource limits
- Network policies
- RBAC
- Admission controls
- Secret management
- Runtime detection
- Cluster audit logging

### Kubernetes security layers

```
Cloud / Infrastructure
          |
          v
Kubernetes control plane
          |
          v
Cluster RBAC and policies
          |
          v
Node and container runtime
          |
          v
Workload security
          |
          v
Application and data security
```

## 16.10.3 Embedded and IoT Security

Embedded systems introduce constraints involving hardware, firmware, physical access, connectivity, and long device lifecycles.

### Main security concerns

- Insecure boot
- Unsigned firmware
- Debug interfaces
- Weak device identity
- Hardcoded credentials
- Insecure key storage
- Unsafe update mechanisms
- Unencrypted communication
- Physical tampering
- Insecure recovery modes
- Unsupported legacy components

### Secure boot

A chain of trust verifies each boot stage before executing the next.

```
Hardware Root of Trust
          |
          v
Boot ROM verification
          |
          v
Bootloader verification
          |
          v
Operating system verification
          |
          v
Application / firmware verification
```

### Secure firmware update

A robust update system should include:

- Cryptographic signature verification
- Authenticity and integrity checks
- Anti-rollback controls
- Protected update keys
- Atomic installation or recovery
- Power-failure handling
- Version and compatibility checks
- Auditability

### Device identity

Each device should have a unique cryptographic identity, provisioned and protected appropriately.

Possible approaches:

- X.509 device certificates
- Hardware-backed keys
- Secure elements
- TPMs
- HSM-assisted provisioning

### IoT protocol security

- MQTT over TLS
- HTTPS
- DTLS where appropriate
- Secure CoAP deployments
- Mutual TLS
- Per-device credentials
- Certificate rotation
- Broker authorization
- Message-level integrity where required

**Recall:** *An IoT device is a computer with a physical attack surface.*

## 16.10.4 Payment and Financial Security

Payment systems combine cryptography, device security, identity, transaction integrity, network security, and compliance.

### Security layers

```
Card / Payment Credential
          |
          v
Secure Payment Terminal
          |
          v
PIN and Key Protection
          |
          v
Secure Transport
          |
          v
Payment Gateway / Switch
          |
          v
Acquirer / Network / Issuer
          |
          v
Transaction Processing
```

### Important concepts

- PCI DSS
- PCI PTS
- PCI PIN Security
- PCI P2PE
- EMV security
- Secure key injection
- DUKPT
- TR-31
- TR-34
- HSM operations
- TLS and mutual authentication
- Certificate lifecycle
- Transaction signing
- Replay prevention
- Audit logging
- Fraud detection
- Secure software lifecycle

### Transaction integrity

A payment transaction may require protection of:

- Amount
- Currency
- Merchant identity
- Terminal identity
- Transaction identifier
- Timestamp
- Reference transaction
- Transaction type
- Cryptographic authentication data

Security design should prevent unauthorized alteration, replay, duplication, and improper state transitions.

### Important distinction

TLS protects communication between endpoints, but it does not automatically prove that a transaction is valid or authorized. Business rules, message authentication, device identity, key management, and transaction-state controls remain necessary.

**Recall:** *Payment security protects the device, keys, message, transaction, and processing chain.*

---

# 16.11 Security Testing and Practical Tooling

## 16.11.1 Security Testing Methodology

A general authorized assessment process:

```
Define scope and authorization
            |
            v
Understand architecture
            |
            v
Identify assets and exposure
            |
            v
Assess configuration and controls
            |
            v
Perform authorized testing
            |
            v
Validate findings
            |
            v
Prioritize risk
            |
            v
Remediate and retest
            |
            v
Report results
```

Testing must stay within an explicitly authorized scope.

## 16.11.2 Open-Source Security Tools

| Domain                 | Tools                         |
| ---------------------- | ----------------------------- |
| Network analysis       | Wireshark, tcpdump            |
| Network discovery      | Nmap                          |
| Network IDS            | Suricata, Snort               |
| Network monitoring     | Zeek                          |
| Web testing            | OWASP ZAP                     |
| Proxy testing          | mitmproxy                     |
| Vulnerability scanning | OpenVAS / Greenbone           |
| Static analysis        | Semgrep, CodeQL               |
| Secret scanning        | Gitleaks                      |
| Dependency scanning    | Trivy, Grype                  |
| Container security     | Trivy, Dockle                 |
| SBOM                   | Syft                          |
| Reverse engineering    | Ghidra, radare2               |
| Memory forensics       | Volatility                    |
| Digital forensics      | Autopsy                       |
| Endpoint monitoring    | Wazuh                         |
| SIEM / analytics       | Elastic Stack, OpenSearch     |
| Threat intelligence    | MISP                          |
| Incident response      | TheHive                       |
| Cloud security         | Prowler, ScoutSuite           |
| Kubernetes security    | kube-bench, Kubescape         |
| Fuzzing                | AFL++, libFuzzer              |
| Cryptographic testing  | OpenSSL tooling, test vectors |

Tool selection should be based on assessment objectives, coverage, maintenance, licensing, and operational fit.

## 16.11.3 Practical Security Labs

Use local virtual machines, containers, intentionally vulnerable applications, and isolated test networks. Do not test systems without authorization.

| Lab                      | Objective                               | Suggested tools                         |
| ------------------------ | --------------------------------------- | --------------------------------------- |
| 1. Linux hardening       | Users, permissions, services, SSH       | Linux, Lynis                            |
| 2. Network inspection    | Understand protocols and traffic        | Wireshark, tcpdump                      |
| 3. Firewall policy       | Build and validate access rules         | nftables, UFW                           |
| 4. TLS inspection        | Examine certificates and handshakes     | OpenSSL, Wireshark                      |
| 5. PKI lab               | Create a local CA and test certificates | OpenSSL                                 |
| 6. Password storage      | Compare password-hashing approaches     | Argon2, bcrypt                          |
| 7. Web security          | Study common web vulnerabilities        | OWASP Juice Shop, ZAP                   |
| 8. API security          | Test authentication and authorization   | OWASP crAPI, ZAP                        |
| 9. Secure coding         | Analyze intentionally vulnerable code   | Semgrep, CodeQL                         |
| 10. Dependency security  | Generate SBOM and scan dependencies     | Syft, Grype                             |
| 11. Container hardening  | Inspect images and runtime settings     | Docker, Trivy                           |
| 12. IDS lab              | Detect controlled test traffic          | Suricata, Zeek                          |
| 13. Endpoint monitoring  | Collect and investigate events          | Wazuh                                   |
| 14. Malware analysis     | Inspect safe sample artifacts           | Ghidra, isolated sandbox                |
| 15. Memory forensics     | Analyze a prepared memory image         | Volatility                              |
| 16. Fuzzing              | Find parser robustness issues           | AFL++, libFuzzer                        |
| 17. Secure boot concepts | Validate a signed boot chain in a lab   | QEMU, UEFI tools                        |
| 18. IoT security         | Examine a simulated device update flow  | MQTT broker, OpenSSL                    |
| 19. PQC exploration      | Test standardized PQC implementations   | OpenSSL providers / supported libraries |
| 20. Privacy engineering  | Explore differential privacy            | Open-source DP libraries                |

### Suggested portfolio projects

1. Secure REST API with authentication, authorization, rate limiting, and audit logging.
2. Local PKI with root and intermediate CAs, certificate issuance, and revocation.
3. TLS-enabled MQTT IoT system with per-device identity.
4. Linux hardening baseline and automated compliance checks.
5. SBOM and vulnerability-scanning pipeline.
6. Container security assessment and remediation report.
7. Local SIEM lab with alert rules and incident workflows.
8. Secure firmware update demonstrator with signature verification.
9. Payment-message integrity demonstrator using test keys and synthetic transaction data.
10. Privacy-preserving analytics prototype using differential privacy.

---

# 16.12 Security Architecture and Modern Frontiers

## 16.12.1 Security Architecture

Security architecture organizes controls across identities, applications, infrastructure, data, and operations.

### Layered architecture

```
             Governance and Risk
                     |
             Identity Security
                     |
          Application Security
                     |
             Data Security
                     |
          Network and Endpoint
                     |
        Infrastructure / Hardware
                     |
          Monitoring and Response
```

The layers must reinforce one another. A strong network perimeter cannot compensate for broken application authorization, and strong encryption cannot compensate for exposed private keys.

## 16.12.2 AI and Machine Learning Security

AI introduces new attack surfaces involving data, models, prompts, tools, agents, and inference infrastructure.

### Threat categories

- Data poisoning
- Model extraction
- Model inversion
- Membership inference
- Adversarial examples
- Prompt injection
- Insecure tool execution
- Training-data leakage
- Model supply-chain compromise
- Excessive agent permissions
- Insecure model serialization

### AI system security layers

```
User input
    |
    v
Input validation and policy
    |
    v
Model / inference layer
    |
    v
Agent planning and reasoning
    |
    v
Tool authorization boundary
    |
    v
External tools and data
    |
    v
Output validation and audit
```

### Agentic AI security

An agent may:

- Read files.
- Call APIs.
- Execute tools.
- Access databases.
- Modify external state.
- Delegate tasks to other agents.

Important controls:

- Tool allowlists.
- Least-privilege credentials.
- Sandboxed execution.
- Human approval for high-impact actions.
- Output validation.
- Data-access boundaries.
- Prompt-injection defenses.
- Audit trails.
- Resource and execution limits.
- Separation of planning and privileged execution.

### AI security frameworks

- OWASP Top 10 for LLM Applications
- MITRE ATLAS
- NIST AI Risk Management Framework
- Secure AI system development guidance
- Model and dataset provenance frameworks

**Recall:** *AI security protects the model, data, prompts, tools, and autonomous actions.*

## 16.12.3 AI-Assisted Security Engineering

AI can support:

- Code review
- Vulnerability triage
- Security documentation
- Log summarization
- Threat intelligence analysis
- Detection-rule generation
- Test-case generation
- Fuzzing assistance
- Incident investigation
- Configuration review

Limitations:

- False positives and false negatives.
- Hallucinated vulnerabilities.
- Unsafe generated code.
- Missing environmental context.
- Confidential-data exposure.
- Prompt injection.
- Overreliance on generated findings.

AI output must be validated by reproducible tests, trusted references, and human review.

## 16.12.4 Confidential and Privacy-Preserving AI

Relevant approaches:

- Differentially private machine learning
- Federated learning
- Secure multi-party computation
- Homomorphic encryption
- Confidential computing
- Trusted execution environments
- Synthetic data

Each approach has different threat assumptions and utility costs. They are complementary rather than interchangeable.

## 16.12.5 Security Research Frontiers

Important research directions:

- Post-quantum cryptography migration
- Cryptographic agility
- Formal verification of protocols
- Memory-safe systems programming
- Confidential computing
- Hardware root of trust
- Side-channel-resistant implementations
- Privacy-preserving computation
- Verifiable software supply chains
- AI model security
- Agentic system authorization
- Automated vulnerability discovery
- Security of autonomous infrastructure
- Secure-by-construction software
- Quantum-safe identity and PKI

### Cryptographic agility

Cryptographic agility is the ability to replace algorithms, keys, protocols, and cryptographic implementations without redesigning the entire system.

This is increasingly important as algorithms evolve and post-quantum migration progresses.

---

# 16.13 Security Mastery Checklist

## Foundations

- Understand CIA and extended security properties.
- Distinguish threats, vulnerabilities, exploits, and risks.
- Apply threat modeling.
- Understand STRIDE and attack trees.
- Explain authentication and authorization.
- Compare RBAC, ABAC, ACL, and capabilities.
- Apply least privilege and defense in depth.

## Cryptography

- Explain symmetric and asymmetric cryptography.
- Understand AES, ChaCha20, and AEAD.
- Explain RSA and ECC fundamentals.
- Understand hash properties and password hashing.
- Compare MACs and digital signatures.
- Understand KDFs and secure randomness.
- Explain PKI and certificate chains.
- Understand TLS 1.3 and forward secrecy.
- Explain HSM, KMS, and key lifecycle management.

## Application and Systems Security

- Understand SOP, CSP, CORS, and cookie controls.
- Recognize injection, XSS, CSRF, and SSRF.
- Understand API authorization failures.
- Explain sandboxing and operating-system isolation.
- Understand ASLR, DEP, stack canaries, and CFI.
- Perform basic static and dynamic analysis.
- Understand malware analysis and reverse engineering.

## Engineering and Operations

- Integrate security into SDLC.
- Compare SAST, DAST, IAST, and SCA.
- Apply secure coding practices.
- Understand SBOM and supply-chain integrity.
- Explain SOC, SIEM, SOAR, EDR, and XDR.
- Understand incident response and digital forensics.
- Explain CVE, CVSS, CWE, and EPSS.
- Understand security governance and compliance.

## Advanced Topics

- Explain Zero Trust.
- Understand PQC and NIST standards.
- Explain zero-knowledge proofs.
- Understand differential privacy.
- Explain homomorphic encryption and MPC.
- Understand confidential computing.
- Apply privacy engineering concepts.
- Understand cloud, container, and IoT security.
- Recognize AI and agentic-system threats.

---

# 16.14 Quick Revision

| Concept                 | Core idea                                          |
| ----------------------- | -------------------------------------------------- |
| CIA                     | Confidentiality, Integrity, Availability           |
| STRIDE                  | Threat classification                              |
| Authentication          | Verify identity                                    |
| Authorization           | Decide permissions                                 |
| RBAC                    | Role-based permissions                             |
| ABAC                    | Attribute-based policy                             |
| Symmetric encryption    | Shared secret key                                  |
| Asymmetric cryptography | Public/private key pair                            |
| Hash                    | One-way digest                                     |
| HMAC                    | Shared-key message authentication                  |
| Digital signature       | Publicly verifiable signature                      |
| KDF                     | Derive cryptographic keys                          |
| AES                     | Symmetric block cipher                             |
| ChaCha20                | Stream cipher                                      |
| RSA                     | Factoring-based public-key cryptography            |
| ECC                     | Elliptic-curve cryptography                        |
| PKI                     | Certificate and trust infrastructure               |
| TLS                     | Secure transport                                   |
| HSM                     | Hardware-backed key protection                     |
| KMS                     | Key lifecycle management                           |
| XSS                     | Script execution in browser context                |
| CSRF                    | Abuse of authenticated browser requests            |
| SQL injection           | Untrusted input changes query structure            |
| SSRF                    | Server makes attacker-influenced requests          |
| ASLR                    | Randomize memory layout                            |
| DEP / NX                | Prevent execution from data memory                 |
| CFI                     | Restrict control flow                              |
| IDS                     | Detect suspicious activity                         |
| IPS                     | Detect and block suspicious activity               |
| SIEM                    | Aggregate and correlate security events            |
| SOAR                    | Automate security workflows                        |
| EDR                     | Endpoint detection and response                    |
| SBOM                    | Inventory software components                      |
| Zero Trust              | No implicit trust                                  |
| PQC                     | Quantum-resistant cryptography                     |
| ZKP                     | Prove without revealing the secret                 |
| DP                      | Limit individual information leakage               |
| HE                      | Compute on encrypted data                          |
| MPC                     | Joint computation without revealing private inputs |
| TEE                     | Isolated execution environment                     |
| Confidential computing  | Protect data while in use                          |

---

# 16.15 Transition to Next Topic

**Next: # 17 · OFFENSIVE SECURITY & PENETRATION TESTING**

The next topic applies security fundamentals from an authorized attacker's and defender's perspectives.

It will cover:

- Ethical hacking methodology and rules of engagement
- Reconnaissance and OSINT
- Asset discovery and attack surface management
- Vulnerability assessment
- Network penetration testing
- Web and API penetration testing
- Authentication and authorization testing
- Cloud and infrastructure security assessment
- Wireless and IoT security testing
- Exploit validation and controlled proof-of-concept work
- Reporting, remediation, and retesting
- Defensive validation and purple-team exercises
- Open-source security tools and practical laboratories
- AI-assisted and agentic security testing

**Core progression:**

```
Security Foundations
        |
        v
Cryptography and Secure Communication
        |
        v
Application and Systems Security
        |
        v
Security Engineering and Operations
        |
        v
Offensive Security and Penetration Testing
```

**Final recall:** *Understand the system, identify its risks, protect its assets, verify its defenses, and continuously improve its security.*