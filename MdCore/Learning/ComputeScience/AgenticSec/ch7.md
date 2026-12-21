# **Volume VI — Agentic Security Engineering, Advanced OffSec & Autonomous Cyber Defense**

## **Part II — Technical Foundations for Offensive and Defensive Operations**

# **Chapter 07 — Cryptography, Identity and Trust Infrastructure**

## **7.1. Introduction**

Cryptography and identity management form the foundation of modern information security. They protect sensitive information, authenticate users and systems, establish trust between services, and provide integrity guarantees for digital transactions.

Almost every modern security architecture depends on cryptographic and identity mechanisms:

- HTTPS and TLS communication.
- Secure APIs and microservices.
- Password storage and authentication.
- Digital certificates and Public Key Infrastructure (PKI).
- Secure software updates.
- SSH and VPN connections.
- Cloud identity and access management.
- Payment card and PIN security.
- Hardware Security Modules (HSMs).
- Remote Key Injection (RKI).
- Device identity and secure provisioning.
- Agentic AI authentication and authorization.

This chapter connects theoretical cryptography to practical security engineering, including payment infrastructure and autonomous security systems.

### **Learning objectives**

By the end of this chapter, you should be able to:

1. Explain cryptographic security principles and terminology.
2. Differentiate encryption, hashing, encoding, and digital signatures.
3. Understand symmetric and asymmetric cryptography.
4. Explain AES, RSA, ECC, Diffie–Hellman, and modern cryptographic algorithms.
5. Understand cryptographic hashes, MACs, and digital signatures.
6. Explain PKI, certificate authorities, and certificate validation.
7. Understand TLS and mutual TLS trust relationships.
8. Design secure key-generation, storage, rotation, and destruction processes.
9. Understand HSM architecture and payment cryptography.
10. Explain authentication, authorization, accounting, and identity federation.
11. Understand OAuth 2.0, OpenID Connect, SAML, Kerberos, and MFA.
12. Design secure identity and secrets-management architectures.
13. Identify common cryptographic implementation failures.
14. Apply cryptographic principles to secure software and agentic systems.

## **7.2. Foundations of cryptography**

Cryptography is the science and engineering of protecting information through mathematical techniques.

Its primary purpose is to enable secure communication and information processing even when communication channels, storage systems, or infrastructure may be exposed to unauthorized parties.

### **7.2.1. Core cryptographic objectives**

| Objective         | Meaning                                          | Example                          |
| ----------------- | ------------------------------------------------ | -------------------------------- |
| Confidentiality   | Prevent unauthorized information disclosure      | Encrypting a database            |
| Integrity         | Detect unauthorized modification                 | Cryptographic hash or MAC        |
| Authentication    | Verify an entity or message source               | Certificate-based authentication |
| Non-repudiation   | Provide evidence supporting origin and integrity | Digitally signed document        |
| Key establishment | Establish shared cryptographic secrets           | Diffie–Hellman                   |
| Freshness         | Detect replayed or outdated messages             | Nonces and timestamps            |

These objectives are related but not interchangeable.

For example, encryption alone does not necessarily guarantee message integrity or authenticate the sender.

### **7.2.2. Cryptographic terminology**

| Term           | Meaning                                                   |
| -------------- | --------------------------------------------------------- |
| Plaintext      | Original readable information                             |
| Ciphertext     | Encrypted information                                     |
| Cipher         | Algorithm used for encryption or decryption               |
| Key            | Secret or public cryptographic parameter                  |
| Encryption     | Transformation of plaintext into ciphertext               |
| Decryption     | Recovery of plaintext                                     |
| Hash           | Fixed-length digest of input data                         |
| Salt           | Random value added to password hashing                    |
| Nonce          | Value intended to be used once                            |
| IV             | Initialization vector used by certain cryptographic modes |
| MAC            | Message Authentication Code                               |
| Signature      | Cryptographic proof associated with a signing key         |
| Entropy        | Measure of unpredictability                               |
| Key derivation | Generating cryptographic keys from input material         |

### **7.2.3. Kerckhoffs's principle**

A secure cryptographic system should remain secure even if its design and algorithms are publicly known, provided secret keys remain protected.

This is a fundamental principle of modern cryptographic engineering.

Security should not depend on:

- Hidden algorithm implementations.
- Secret protocol descriptions.
- Undocumented encryption mechanisms.
- Obscure proprietary transformations.
- Hardcoded secret values.

Instead, security should depend on well-reviewed algorithms, correct implementations, and protected cryptographic keys.

## **7.3. Encryption and decryption**

Encryption transforms readable information into ciphertext using an algorithm and a cryptographic key.

Conceptually:

\\[ C = E_K(P) \\]

Where:

- \\(P\\) = plaintext.
- \\(K\\) = encryption key.
- \\(E\\) = encryption function.
- \\(C\\) = ciphertext.

Decryption reverses the transformation:

\\[ P = D_K(C) \\]

The exact security properties depend on the algorithm, mode of operation, nonce handling, key management, and authentication mechanism.

### **7.3.1. Basic encryption architecture**

```
          PLAINTEXT
              |
              v
       Encryption Algorithm
              |
        Secret Key
              |
              v
          CIPHERTEXT
              |
              v
       Decryption Algorithm
              |
        Correct Key
              |
              v
          PLAINTEXT
```

### **7.3.2. Encryption at rest**

Encryption at rest protects stored information.

Examples:

- Full-disk encryption.
- Database encryption.
- Encrypted backups.
- Encrypted object storage.
- Application-level field encryption.
- Hardware-backed storage encryption.

### **7.3.3. Encryption in transit**

Encryption in transit protects communication between endpoints.

Examples:

- HTTPS.
- TLS-protected APIs.
- SSH.
- VPN tunnels.
- Secure database connections.
- mTLS between services.

### **7.3.4. Encryption in use**

Encryption in use is a broader concept covering protection of data while it is being processed.

Technologies include:

- Trusted Execution Environments (TEEs).
- Confidential computing.
- Secure enclaves.
- Hardware-isolated execution.
- Certain forms of homomorphic encryption.
- Secure multiparty computation.

Encryption at rest and in transit do not automatically protect plaintext while an application is actively processing it.

## **7.4. Symmetric cryptography**

Symmetric cryptography uses the same secret key, or closely related secret key material, for encryption and decryption.

It is generally much faster than public-key cryptography and is widely used for bulk data encryption.

### **7.4.1. Architecture**

```
           SENDER
              |
           PLAINTEXT
              |
              v
       Symmetric Encryption
              |
          Secret Key
              |
              v
          CIPHERTEXT
              |
          NETWORK
              |
              v
       Symmetric Decryption
              |
          Same Secret Key
              |
              v
           RECEIVER
```

### **7.4.2. AES**

Advanced Encryption Standard (AES) is a widely used symmetric block cipher.

AES operates on 128-bit blocks and supports key lengths of:

- 128 bits.
- 192 bits.
- 256 bits.

AES is used in:

- TLS.
- Disk encryption.
- Database encryption.
- VPNs.
- Payment systems.
- Secure storage.
- Hardware security products.

AES is a block cipher. It requires a mode of operation to encrypt data of arbitrary length securely.

### **7.4.3. AES modes of operation**

| Mode | Characteristics                                  | Security considerations                                    |
| ---- | ------------------------------------------------ | ---------------------------------------------------------- |
| ECB  | Encrypts blocks independently                    | Reveals patterns; generally unsuitable                     |
| CBC  | Uses chaining and an IV                          | Requires correct padding and separate integrity protection |
| CTR  | Converts block cipher into stream-like operation | Nonce/counter reuse is dangerous                           |
| GCM  | Authenticated encryption                         | Requires unique nonce per key                              |
| XTS  | Designed for storage-sector encryption           | Not a general-purpose authenticated message format         |

For new application designs, authenticated encryption with associated data (AEAD), such as AES-GCM or ChaCha20-Poly1305, is generally preferred.

### **7.4.4. Authenticated encryption**

Authenticated encryption provides confidentiality and integrity together.

AEAD also supports associated data: information that is authenticated but not encrypted.

Example:

```
        PLAINTEXT
            |
            v
      AEAD ENCRYPTION
            |
       Secret Key
       Unique Nonce
       Associated Data
            |
            v
    Ciphertext + Authentication Tag
            |
            v
      AEAD DECRYPTION
            |
            v
      Verify Authentication
            |
       +----+----+
       |         |
     Valid     Invalid
       |         |
       v         v
    Plaintext   Reject
```

A critical rule: never reuse a nonce with the same key in modes such as AES-GCM or ChaCha20-Poly1305.

### **7.4.5. ChaCha20-Poly1305**

ChaCha20-Poly1305 combines a stream cipher with an authentication mechanism.

It is widely used in modern secure communication protocols and can perform well in environments where hardware AES acceleration is unavailable or less efficient.

### **7.4.6. Other symmetric algorithms**

| Algorithm | Category      | Notes                         |
| --------- | ------------- | ----------------------------- |
| AES       | Block cipher  | Widely adopted                |
| ChaCha20  | Stream cipher | Used with Poly1305 for AEAD   |
| 3DES      | Block cipher  | Legacy; should be phased out  |
| DES       | Block cipher  | Insecure                      |
| Blowfish  | Block cipher  | Legacy; avoid for new designs |
| Twofish   | Block cipher  | Alternative block cipher      |

For modern systems, prioritize standardized, well-reviewed algorithms and current protocol recommendations rather than selecting an algorithm solely because it is familiar.

## **7.5. Asymmetric cryptography**

Asymmetric cryptography uses a mathematically related public and private key pair.

- The public key can be distributed.
- The private key must remain protected.

It supports:

- Digital signatures.
- Public-key encryption in applicable schemes.
- Key establishment.
- Certificate-based authentication.
- Secure identity verification.

### **7.5.1. Public/private key architecture**

```
              KEY GENERATION
                    |
             +------+------+
             |             |
             v             v
         PUBLIC KEY     PRIVATE KEY
             |             |
             v             v
       Can Be Shared   Must Be Protected
```

### **7.5.2. Public-key encryption**

In a suitable public-key encryption scheme, a sender can encrypt information using the recipient's public key.

Only the corresponding private key should be able to decrypt it.

However, modern secure communication usually uses hybrid encryption rather than directly encrypting large amounts of data with an asymmetric algorithm.

### **7.5.3. Hybrid encryption**

Hybrid encryption combines asymmetric and symmetric cryptography.

```
          SENDER
             |
             v
      Generate Random
       Symmetric Key
             |
       +-----+------+
       |            |
       v            v
  Encrypt Data   Protect Key
  With AES-GCM   With Recipient
                 Public-Key Scheme
       |            |
       +-----+------+
             |
             v
        Send Package
             |
             v
          RECEIVER
             |
       +-----+------+
       |            |
       v            v
   Recover Key   Receive Ciphertext
       |            |
       +-----+------+
             |
             v
      Decrypt Data
```

This allows efficient bulk encryption while using public-key cryptography for key protection or establishment.

### **7.5.4. RSA**

RSA is a public-key cryptographic algorithm based on the mathematical difficulty of integer factorization.

It has historically been used for:

- Digital signatures.
- Public-key encryption.
- Key transport.
- Certificate-based infrastructure.

Important implementation considerations:

- Use appropriate key sizes.
- Use secure padding schemes.
- Prefer RSA-PSS for signatures in new designs.
- Use RSA-OAEP when RSA encryption is required.
- Never implement RSA mathematics manually in application code.

RSA is increasingly complemented or replaced in many applications by elliptic-curve-based cryptography.

### **7.5.5. Elliptic Curve Cryptography**

Elliptic Curve Cryptography (ECC) uses mathematical structures based on elliptic curves over finite fields.

It can provide comparable security to traditional public-key algorithms with smaller key sizes.

Common applications include:

- ECDSA digital signatures.
- ECDH key agreement.
- TLS.
- SSH.
- Device authentication.

Important curves and schemes include:

- NIST P-256.
- NIST P-384.
- Curve25519.
- Ed25519.
- X25519.

The roles differ:

| Algorithm | Main purpose                 |
| --------- | ---------------------------- |
| ECDSA     | Digital signatures           |
| Ed25519   | Digital signatures           |
| ECDH      | Key agreement                |
| X25519    | Diffie–Hellman key agreement |

### **7.5.6. RSA versus ECC**

| Property                | RSA                                     | ECC                                                            |
| ----------------------- | --------------------------------------- | -------------------------------------------------------------- |
| Mathematical foundation | Integer factorization                   | Elliptic-curve discrete logarithm                              |
| Key sizes               | Generally larger                        | Generally smaller                                              |
| Performance             | Depends on operation and implementation | Often efficient, particularly for key agreement and signatures |
| Common use              | Legacy and current PKI systems          | Modern TLS, SSH, and device identity                           |
| Implementation risk     | Padding and key handling                | Curve selection and implementation correctness                 |

Neither is automatically secure simply because it uses a particular key size. Algorithm choice must follow current standards, interoperability needs, and threat models.

## **7.6. Key exchange and key agreement**

Encryption requires communicating parties to obtain appropriate cryptographic keys.

Key establishment is therefore a central problem in cryptographic engineering.

### **7.6.1. Diffie–Hellman key exchange**

Diffie–Hellman (DH) allows two parties to establish a shared secret over a communication channel without directly transmitting that secret.

Conceptually:

```
             ALICE                         BOB
               |                            |
               |--- Public Parameters ----->|
               |<-- Public Parameters ------|
               |                            |
         Private Value A              Private Value B
               |                            |
               v                            v
         Public Value A               Public Value B
               |                            |
               |---- Public Value A ------->|
               |<--- Public Value B --------|
               |                            |
          Shared Secret                Shared Secret
```

Both parties independently derive the same shared secret.

The shared secret can then be processed through a key derivation function to generate session keys.

### **7.6.2. Ephemeral Diffie–Hellman**

Ephemeral key agreement uses temporary key pairs for a particular session.

Examples include:

- DHE.
- ECDHE.

When correctly implemented, ephemeral key agreement supports forward secrecy.

### **7.6.3. Forward secrecy**

Forward secrecy means that compromise of a long-term private key does not automatically reveal previously established session keys.

This is important for:

- TLS.
- Secure messaging.
- VPNs.
- Remote administration.
- Financial application communication.

### **7.6.4. Key derivation functions**

A Key Derivation Function (KDF) derives cryptographic keys from existing key material.

Examples:

- HKDF.
- PBKDF2.
- Argon2id.
- scrypt.

Their roles differ:

| KDF      | Typical application                            |
| -------- | ---------------------------------------------- |
| HKDF     | Deriving keys from high-entropy input material |
| PBKDF2   | Password-based key derivation                  |
| Argon2id | Password hashing and key derivation            |
| scrypt   | Memory-hard password-based derivation          |

Do not use a general-purpose fast hash such as SHA-256 alone to store user passwords.

## **7.7. Cryptographic hashing**

A cryptographic hash function maps arbitrary-length input to a fixed-length digest.

\\[ h = H(m) \\]

Where:

- \\(m\\) is the input message.
- \\(H\\) is the hash function.
- \\(h\\) is the resulting digest.

### **7.7.1. Hashing properties**

A secure cryptographic hash should provide:

1. Preimage resistance.
2. Second-preimage resistance.
3. Collision resistance.
4. Deterministic output.
5. Efficient computation.

### **7.7.2. Hashing architecture**

```
        INPUT MESSAGE
              |
              v
       HASH FUNCTION
              |
              v
        FIXED-LENGTH
           DIGEST
```

A hash function is one-way in its intended security model. It is not encryption and does not provide a mechanism for recovering the original input.

### **7.7.3. Common hash algorithms**

| Algorithm | Digest size            | Status and usage                                           |
| --------- | ---------------------- | ---------------------------------------------------------- |
| MD5       | 128 bits               | Broken for collision resistance                            |
| SHA-1     | 160 bits               | Deprecated for security-sensitive collision-resistant uses |
| SHA-256   | 256 bits               | Widely used                                                |
| SHA-384   | 384 bits               | Widely used                                                |
| SHA-512   | 512 bits               | Widely used                                                |
| SHA-3-256 | 256 bits               | Modern standardized alternative                            |
| BLAKE2    | Configurable           | High-performance hash family                               |
| BLAKE3    | 256-bit default output | High-performance modern hash                               |

For new security-sensitive designs, use approved modern hash algorithms and follow the applicable protocol or standard.

### **7.7.4. Hashing versus encryption**

| Property            | Hashing                   | Encryption                |
| ------------------- | ------------------------- | ------------------------- |
| Reversible          | No, by design             | Yes, with appropriate key |
| Primary purpose     | Integrity, fingerprinting | Confidentiality           |
| Secret key required | Not for ordinary hashes   | Yes                       |
| Output              | Fixed-length digest       | Ciphertext                |
| Typical application | File integrity            | Database encryption       |

### **7.7.5. Password hashing**

Passwords should be stored using password-hashing algorithms designed to resist offline guessing.

Recommended choices include:

- Argon2id.
- scrypt.
- bcrypt.
- PBKDF2 where required by compatibility or policy.

Password hashing should use a unique salt for every password.

Additional considerations:

- Tune computational and memory cost.
- Use appropriate parameters for the deployment environment.
- Store algorithm and parameter metadata.
- Upgrade parameters over time.
- Apply rate limiting to authentication.
- Use MFA where appropriate.
- Never log passwords.

### **7.7.6. Salt and pepper**

**Salt:** A random, unique value stored with the password hash.

**Pepper:** An additional secret value stored separately from the password database, for example in a secrets manager or HSM-backed environment.

A salt prevents identical passwords from producing identical stored hashes under the same algorithm and parameters. A pepper adds another protective factor if the password database alone is compromised.

### **7.7.7. Practical password-hashing example**

Python example using Argon2:

```
from argon2 import PasswordHasherfrom argon2.exceptions import VerifyMismatchErrorph = PasswordHasher()password = "example-user-password"# Generate a salted password hashstored_hash = ph.hash(password)# Verify a supplied passwordtry:    ph.verify(stored_hash, "example-user-password")    print("Password verified")except VerifyMismatchError:    print("Invalid password")
```

Install the library:

```
pip install argon2-cffi
```

This is an illustrative example. A production authentication system must also address rate limiting, account recovery, secure session management, credential lifecycle, and secret handling.

## **7.8. Message Authentication Codes**

A Message Authentication Code (MAC) verifies message integrity and authenticity using a shared secret key.

Unlike an ordinary hash, a MAC requires a secret key.

### **7.8.1. HMAC**

Hash-based Message Authentication Code (HMAC) combines a cryptographic hash function with a secret key.

Conceptually:

\\[ \operatorname{HMAC}(K,m) \\]

Where:

- \\(K\\) is the shared secret key.
- \\(m\\) is the message.

Common combinations include:

- HMAC-SHA-256.
- HMAC-SHA-384.
- HMAC-SHA-512.

### **7.8.2. HMAC architecture**

```
          SENDER
             |
        Message + Key
             |
             v
          HMAC
             |
             v
       Message + MAC
             |
             v
          RECEIVER
             |
       Message + Key
             |
             v
       Recalculate MAC
             |
       +-----+-----+
       |           |
      Match      No Match
       |           |
       v           v
     Accept       Reject
```

### **7.8.3. HMAC use cases**

- API request signing.
- Webhook authentication.
- Internal message authentication.
- Token integrity.
- Secure transaction messaging.
- Integrity protection in protocols.

### **7.8.4. HMAC versus digital signatures**

| Property         | HMAC                     | Digital signature                                                       |
| ---------------- | ------------------------ | ----------------------------------------------------------------------- |
| Key model        | Shared secret            | Private/public key pair                                                 |
| Verification     | Requires shared secret   | Public key verifies signature                                           |
| Non-repudiation  | No                       | Can support non-repudiation in an appropriate trust and legal framework |
| Performance      | Usually efficient        | Depends on signature algorithm                                          |
| Key distribution | Shared-secret management | Public-key distribution and trust validation                            |

A system using HMAC must protect the shared secret across all parties that can generate valid MACs.

## **7.9. Digital signatures**

A digital signature is a cryptographic mechanism used to provide evidence of message origin and integrity.

A signer uses a private key to produce a signature. A verifier uses the corresponding public key to verify it.

### **7.9.1. Signature process**

```
             SIGNER
                |
                v
          Original Message
                |
                v
          Hash Function
                |
                v
           Message Digest
                |
                v
        Private-Key Signing
                |
                v
          Digital Signature
                |
                v
       Message + Signature
                |
                v
             VERIFIER
                |
          Public-Key Verify
                |
         +------+------+
         |             |
       Valid         Invalid
         |             |
         v             v
      Accept         Reject
```

The exact signing procedure depends on the signature algorithm and scheme. Modern digital signature algorithms define the necessary hashing and signing behavior.

### **7.9.2. Common signature algorithms**

| Algorithm | Description                                        |
| --------- | -------------------------------------------------- |
| RSA-PSS   | RSA-based signature scheme                         |
| ECDSA     | Elliptic Curve Digital Signature Algorithm         |
| Ed25519   | Modern EdDSA signature scheme                      |
| Ed448     | EdDSA using a different curve and security profile |

### **7.9.3. Digital signature use cases**

- Software signing.
- Certificate signing.
- Secure firmware updates.
- Document signing.
- API request authentication.
- Secure release pipelines.
- Device identity.
- Audit evidence.

### **7.9.4. Digital signatures are not encryption**

A digital signature does not make the signed message confidential.

It provides signature verification, not secrecy.

A signed message may be publicly readable.

### **7.9.5. Non-repudiation limitations**

A digital signature can provide strong technical evidence that a signature was generated using a particular private key.

However, legal non-repudiation also depends on:

- Private-key custody.
- Identity verification.
- Signature authorization.
- Timestamping.
- Certificate status.
- Audit evidence.
- Applicable legal and regulatory requirements.

A compromised private key or poorly governed signing process can undermine the trustworthiness of the result.

## **7.10. Randomness and entropy**

Cryptographic systems require unpredictable values for:

- Key generation.
- Nonces.
- Salts.
- Initialization vectors.
- Session tokens.
- Challenge-response protocols.

### **7.10.1. Randomness sources**

A cryptographically secure random number generator (CSPRNG) should be used for security-sensitive random values.

Examples:

- Operating-system cryptographic random interfaces.
- Hardware random-number sources integrated into trusted entropy systems.
- Cryptographic random generator constructions.

### **7.10.2. Dangerous randomness practices**

Avoid:

- Time-based secrets.
- Sequential token generation.
- Predictable random seeds.
- Ordinary pseudo-random generators for cryptographic keys.
- Hardcoded keys.
- Reused nonces where prohibited.
- Homegrown entropy collection.

### **7.10.3. Practical example in Python**

```
import secrets# Generate a cryptographically secure random tokentoken = secrets.token_urlsafe(32)# Generate random bytes for cryptographic usekey_material = secrets.token_bytes(32)
```

Do not use Python's `random` module to generate cryptographic keys or security tokens.

## **7.11. Public Key Infrastructure (PKI)**

Public Key Infrastructure establishes and manages trust relationships around public keys and digital certificates.

PKI enables systems to determine whether a public key can be trusted for a particular identity and purpose.

### **7.11.1. PKI components**

| Component              | Responsibility                                           |
| ---------------------- | -------------------------------------------------------- |
| Root CA                | Establishes a trust anchor                               |
| Intermediate CA        | Issues certificates under a parent CA                    |
| Registration Authority | Performs identity validation or registration functions   |
| Certificate Authority  | Issues and signs certificates                            |
| Certificate repository | Publishes certificates and related information           |
| CRL                    | Certificate Revocation List                              |
| OCSP responder         | Provides certificate status information                  |
| End entity             | Server, user, device, or application using a certificate |

### **7.11.2. PKI hierarchy**

```
                 ROOT CA
                    |
             +------+------+
             |             |
             v             v
       INTERMEDIATE A  INTERMEDIATE B
             |             |
        +----+----+    +---+-----+
        |         |    |         |
        v         v    v         v
      SERVER    USER  DEVICE   SERVICE
    CERTIFICATE CERT  CERT     CERT
```

Root CAs are highly trusted and require especially strong protection.

Intermediate CAs help separate certificate issuance responsibilities and reduce the need to use the root signing key frequently.

### **7.11.3. Digital certificates**

A digital certificate binds a public key to an identity or set of identities under a CA's trust model.

Common certificate fields include:

- Subject.
- Issuer.
- Serial number.
- Validity period.
- Subject Public Key Info.
- Subject Alternative Name.
- Key Usage.
- Extended Key Usage.
- Basic Constraints.
- Signature algorithm.
- CA signature.

### **7.11.4. X.509 certificates**

X.509 is the widely used standard for public-key certificates.

It is used in:

- HTTPS.
- TLS.
- mTLS.
- Enterprise PKI.
- VPN authentication.
- Device identity.
- Secure email.
- Code signing.

### **7.11.5. Certificate validation**

A relying party should validate more than whether a certificate is signed by a trusted CA.

Typical checks include:

1. Certificate chain construction.
2. Trusted root validation.
3. Certificate validity period.
4. Hostname or identity matching.
5. Key usage and extended key usage.
6. Basic constraints.
7. Signature algorithm acceptability.
8. Revocation status, according to the applicable validation policy.

A certificate issued by a trusted CA for one domain must not be accepted as proof of another domain's identity.

### **7.11.6. Certificate revocation**

Certificates may need to be revoked before their expiry date.

Reasons include:

- Private-key compromise.
- Incorrect issuance.
- Device decommissioning.
- Employee departure.
- CA compromise.
- Identity changes.

Common mechanisms:

- Certificate Revocation Lists (CRLs).
- Online Certificate Status Protocol (OCSP).

Revocation checking behavior varies by client, protocol, and deployment. A security architecture must explicitly consider how it handles unavailable revocation services.

### **7.11.7. Certificate lifecycle management**

```
     CERTIFICATE REQUEST
              |
              v
       IDENTITY VALIDATION
              |
              v
        CERTIFICATE ISSUE
              |
              v
        CERTIFICATE DEPLOY
              |
              v
        MONITOR EXPIRATION
              |
              v
       RENEW / REPLACE
              |
              v
          REVOKE
              |
              v
          RETIRE
```

A mature PKI program should automate issuance and renewal wherever possible, monitor certificate inventories, and maintain secure private-key custody.

## **7.12. TLS certificate trust and secure communication architecture**

TLS uses certificates and cryptographic protocols to establish protected communication between endpoints.

### **7.12.1. Certificate chain validation**

A server certificate is commonly issued by an intermediate CA, which is in turn chained to a trusted root CA.

```
           CLIENT TRUST STORE
                   |
                   v
                ROOT CA
                   |
                   v
             INTERMEDIATE CA
                   |
                   v
             SERVER CERTIFICATE
                   |
                   v
             SERVER PUBLIC KEY
```

The client validates the chain and the server identity before trusting the connection.

### **7.12.2. TLS termination**

TLS can terminate at different infrastructure components:

- Application server.
- Reverse proxy.
- Load balancer.
- API gateway.
- Dedicated TLS termination appliance.

The termination point becomes a sensitive trust boundary because plaintext may exist there.

### **7.12.3. TLS re-encryption**

Some architectures terminate external TLS and establish a separate encrypted connection to backend systems.

```
CLIENT
  |
  | TLS Session 1
  v
REVERSE PROXY
  |
  | TLS Session 2
  v
APPLICATION SERVER
```

This can protect backend traffic, but the proxy must be treated as a trusted security component.

### **7.12.4. Certificate pinning**

Certificate or public-key pinning restricts a client to a specific expected certificate or public key, rather than relying only on the general CA trust store.

Potential applications:

- Mobile applications.
- High-assurance device communication.
- Specific API integrations.

Risks:

- Certificate rotation failures.
- Difficult emergency recovery.
- Operational complexity.
- Incorrect pin updates.

Pinning should only be implemented with a well-defined rotation and recovery strategy.

### **7.12.5. Certificate Transparency**

Certificate Transparency (CT) provides publicly auditable records of issued TLS certificates through append-only logs.

It helps domain owners detect unexpected certificate issuance.

CT is an important monitoring capability, but it does not replace normal certificate validation.

## **7.13. Key management engineering**

Cryptographic algorithms are only as secure as their key-management processes.

A strong algorithm cannot compensate for exposed keys, poor generation, unauthorized access, or incorrect lifecycle handling.

### **7.13.1. Key lifecycle**

```
          KEY GENERATION
                 |
                 v
          KEY REGISTRATION
                 |
                 v
          KEY DISTRIBUTION
                 |
                 v
          KEY ACTIVATION
                 |
                 v
          KEY USAGE
                 |
                 v
          KEY ROTATION
                 |
                 v
          KEY DEACTIVATION
                 |
                 v
          KEY ARCHIVAL
                 |
                 v
          KEY DESTRUCTION
```

The exact lifecycle depends on the key type and applicable policy.

### **7.13.2. Key-management requirements**

A key-management program should define:

- Key ownership.
- Key purpose.
- Algorithm and key strength.
- Generation method.
- Storage location.
- Access permissions.
- Distribution mechanism.
- Activation date.
- Rotation period.
- Backup policy.
- Revocation or deactivation.
- Destruction procedure.
- Audit requirements.

### **7.13.3. Key classification**

| Key category              | Purpose                      | Typical protection                         |
| ------------------------- | ---------------------------- | ------------------------------------------ |
| Data Encryption Key (DEK) | Encrypts data                | Protected by a KEK or equivalent           |
| Key Encryption Key (KEK)  | Protects other keys          | HSM or protected KMS                       |
| Root key                  | Establishes key hierarchy    | Highest level of protection                |
| Signing key               | Produces digital signatures  | HSM or protected signing service           |
| TLS private key           | TLS authentication           | Restricted filesystem, HSM, or KMS         |
| API secret                | Authenticates an application | Secrets manager                            |
| Session key               | Protects a session           | Short-lived memory-resident secret         |
| Device key                | Establishes device identity  | Secure element, TPM, or protected hardware |

### **7.13.4. Envelope encryption**

Envelope encryption separates data encryption from key protection.

A data encryption key encrypts the data. A key encryption key protects the data encryption key.

```
             DATA
               |
               v
        DATA ENCRYPTION
               |
          DEK (Secret)
               |
               v
           CIPHERTEXT

             DEK
              |
              v
        KEY ENCRYPTION
              |
          KEK / KMS
              |
              v
       ENCRYPTED DEK
```

This approach is widely used in cloud storage, database encryption, and enterprise key-management systems.

### **7.13.5. Key rotation**

Key rotation replaces cryptographic keys according to a lifecycle policy.

Reasons include:

- Exposure or suspected compromise.
- Policy requirements.
- Cryptoperiod expiration.
- Personnel changes.
- Algorithm deprecation.
- Operational risk reduction.

Rotation must account for data encrypted with previous keys. Simply replacing a key without a recovery or re-encryption strategy may make stored information inaccessible.

### **7.13.6. Key destruction**

Secure key destruction should ensure that retired key material cannot be recovered from the relevant storage environment.

Consider:

- Replicated copies.
- Backups.
- Hardware storage.
- Memory.
- Exported key files.
- Recovery archives.
- Cloud KMS configuration.

Key destruction should be documented and auditable.

## **7.14. Hardware Security Modules**

A Hardware Security Module (HSM) is a specialized device or protected cryptographic service designed to generate, store, and use cryptographic keys within a controlled security boundary.

HSMs are particularly important in payment systems, certificate authorities, and high-assurance signing infrastructure.

### **7.14.1. HSM responsibilities**

An HSM may provide:

- Secure key generation.
- Protected key storage.
- Cryptographic operations.
- Digital signing.
- MAC generation and verification.
- PIN-related cryptographic operations.
- Key translation.
- Key wrapping and unwrapping.
- Secure key import and export under controlled mechanisms.
- Audit logging.
- Role-based administrative controls.

### **7.14.2. HSM architecture**

```
              APPLICATION
                   |
                   v
             HSM MIDDLEWARE
                   |
                   v
             HSM INTERFACE
                   |
                   v
          HARDWARE SECURITY MODULE
                   |
          +--------+--------+
          |        |        |
          v        v        v
        KEY     CRYPTO    AUDIT
       STORAGE  ENGINE    LOGGING
```

The application typically requests approved cryptographic operations rather than retrieving protected master keys into ordinary application memory.

### **7.14.3. HSM deployment models**

| Model       | Description                                                                          |
| ----------- | ------------------------------------------------------------------------------------ |
| Network HSM | Dedicated appliance accessed over a secure network                                   |
| PCIe HSM    | Hardware module installed in a server                                                |
| Cloud HSM   | HSM capability delivered through a cloud service                                     |
| Managed HSM | Provider-operated service with customer-controlled key operations and administration |

### **7.14.4. HSM security controls**

- Strong administrative authentication.
- Dual control for sensitive operations.
- Split knowledge for applicable key-management procedures.
- Secure key ceremonies.
- Hardware tamper protection.
- Role separation.
- Audit logging.
- Backup and recovery procedures.
- High availability.
- Firmware and security patch governance.

### **7.14.5. HSM and KMS distinction**

A Key Management Service (KMS) manages key lifecycle and cryptographic operations.

An HSM provides a hardware-based security boundary for cryptographic key handling and operations.

Some KMS products use HSM-backed infrastructure internally. Others may use different storage and protection architectures.

Do not assume every KMS is equivalent to a dedicated HSM.

## **7.15. Payment cryptography and card-security architecture**

Payment systems use specialized cryptographic mechanisms to protect cardholder data, PIN information, payment messages, and terminal-management operations.

This area is especially important in POS, ATM, acquiring, switching, and payment-gateway environments.

### **7.15.1. Payment cryptography components**

- Payment terminal.
- Secure PIN-entry device.
- Payment application.
- Key-management system.
- HSM.
- Acquirer.
- Issuer.
- Payment network.
- Remote Key Injection infrastructure.
- Terminal Management System.
- Secure key-loading infrastructure.

### **7.15.2. Simplified payment architecture**

```
                 PAYMENT TERMINAL
                        |
                        v
               SECURE PIN ENTRY
                        |
                        v
                PAYMENT APPLICATION
                        |
                        v
                  POS GATEWAY
                        |
                        v
                 PAYMENT SWITCH
                        |
                        v
                       HSM
                        |
              +---------+---------+
              |                   |
              v                   v
         KEY OPERATIONS      CRYPTOGRAPHIC
                             VALIDATION
              |                   |
              +---------+---------+
                        |
                        v
                 ACQUIRER / NETWORK
                        |
                        v
                     ISSUER
```

The actual message flow and cryptographic boundaries depend on the payment architecture and applicable scheme requirements.

### **7.15.3. Payment key hierarchy**

Payment systems use structured key hierarchies.

Common categories include:

| Key category              | General purpose                                           |
| ------------------------- | --------------------------------------------------------- |
| Master Key                | Protects or derives other keys within a defined hierarchy |
| Terminal Master Key (TMK) | Protects terminal-level working keys                      |
| Working Key               | Performs specific operational cryptographic functions     |
| PIN Encryption Key (PEK)  | Protects PIN-related data                                 |
| MAC Key                   | Generates or verifies message authentication codes        |
| Data Encryption Key       | Protects applicable sensitive data                        |
| Key Encryption Key        | Protects other cryptographic keys                         |

Terminology and exact key relationships vary by payment specification and implementation.

### **7.15.4. DUKPT**

Derived Unique Key Per Transaction (DUKPT) is a key-management approach used in payment environments.

Its general purpose is to derive transaction-specific working keys from an initial key-management structure.

Conceptually:

```
          INITIAL KEY
               |
               v
        DERIVATION PROCESS
               |
               v
       TRANSACTION COUNTER
               |
               v
       UNIQUE WORKING KEY
               |
               v
        TRANSACTION DATA
```

The security objective is to avoid relying on one unchanged transaction key for all transactions.

### **7.15.5. PIN security**

PIN security requires specialized controls.

Important topics include:

- Secure PIN entry.
- PIN block handling.
- PIN encryption.
- PIN translation within approved boundaries.
- PIN verification.
- Key lifecycle.
- HSM protection.
- Secure terminal configuration.
- Key-loading controls.

A PIN should never be exposed in application logs, ordinary diagnostic output, or unprotected memory beyond the requirements of the approved implementation.

### **7.15.6. PIN blocks**

A PIN block is a defined representation of PIN-related information combined with other data according to an applicable standard.

Common formats include formats specified under ISO 9564.

The format determines how the PIN and related information are represented before encryption.

The encrypted PIN block must be handled according to the approved payment architecture and key-management controls.

### **7.15.7. Remote Key Injection**

Remote Key Injection allows cryptographic keys to be securely provisioned to eligible payment terminals through an approved remote key-management process.

A simplified architecture:

```
             KEY MANAGEMENT SYSTEM
                       |
                       v
                    HSM
                       |
                       v
              SECURE KEY PROCESS
                       |
                       v
                RKI INFRASTRUCTURE
                       |
                 Authenticated
                  Secure Channel
                       |
                       v
                PAYMENT TERMINAL
                       |
                       v
                PROTECTED STORAGE
```

Important security considerations:

- Terminal identity verification.
- Secure provisioning.
- Key confidentiality and integrity.
- Key ownership and lifecycle.
- HSM-controlled operations.
- Audit evidence.
- Certificate lifecycle.
- Secure boot and terminal integrity.
- Protection against unauthorized terminal substitution.

### **7.15.8. TR-31 and TR-34**

These standards address payment-key management.

**ANSI X9.143 (formerly ANSI X9.24-1 TR-31)** defines key-block mechanisms for protecting and transporting symmetric keys with associated attributes.

**ANSI X9.24-2 TR-34** addresses remote distribution of symmetric keys using asymmetric cryptography and associated key-management mechanisms.

They are important to secure payment key distribution and key-management architecture.

### **7.15.9. Payment cryptographic standards and ecosystems**

| Standard / ecosystem | Main relevance                                        |
| -------------------- | ----------------------------------------------------- |
| PCI PIN Security     | PIN processing and key management security            |
| PCI PTS              | Security requirements for payment transaction devices |
| PCI P2PE             | Point-to-point encryption solutions                   |
| PCI DSS              | Protection of payment account data environments       |
| EMVCo                | Payment specifications and interoperability           |
| ISO 9564             | PIN management and security                           |
| ISO 8583             | Financial transaction messaging                       |
| ANSI X9.24           | Financial services key-management standards           |
| DUKPT                | Transaction key derivation                            |
| TR-31 / X9.143       | Symmetric key block protection                        |
| TR-34 / X9.24-2      | Remote key distribution                               |

These standards have distinct scopes. Implementations should use the current applicable versions and their detailed normative requirements rather than relying on simplified summaries.

### **7.15.10. Application to payment software engineering**

For payment middleware, gateway, and switch development:

- Do not embed HSM master keys in source code.
- Do not log PINs or clear cryptographic keys.
- Restrict HSM commands by application identity.
- Validate HSM request parameters.
- Enforce key-usage separation.
- Use authenticated and encrypted HSM communication.
- Record auditable key-operation metadata.
- Avoid returning sensitive key material to application processes.
- Separate development, test, and production keys.
- Maintain strict key rotation and compromise procedures.

## **7.16. Identity and Access Management**

Identity and Access Management (IAM) is the set of technologies, policies, and processes used to manage digital identities and control access to systems and resources.

IAM is central to Zero Trust and modern enterprise security.

### **7.16.1. IAM components**

| Component                    | Responsibility                         |
| ---------------------------- | -------------------------------------- |
| Identity Management          | Creates and maintains identities       |
| Authentication               | Verifies identity                      |
| Authorization                | Determines permitted actions           |
| Accounting                   | Records relevant activity              |
| Directory Services           | Stores identity information            |
| Federation                   | Enables trust between identity domains |
| Provisioning                 | Creates and configures accounts        |
| Deprovisioning               | Removes or disables access             |
| Privileged Access Management | Controls privileged identities         |
| Access Governance            | Reviews and certifies access           |

### **7.16.2. AAA model**

AAA stands for:

- Authentication.
- Authorization.
- Accounting.

```
           ACCESS REQUEST
                 |
                 v
           AUTHENTICATION
                 |
                 v
            AUTHORIZATION
                 |
                 v
              RESOURCE
                 |
                 v
              ACCOUNTING
                 |
                 v
           AUDIT / MONITORING
```

Authentication answers:

> Who are you?

Authorization answers:

> What are you allowed to do?

Accounting answers:

> What did you do?

### **7.16.3. Identity lifecycle**

```
       IDENTITY REQUEST
              |
              v
         VERIFICATION
              |
              v
        ACCOUNT CREATION
              |
              v
       ACCESS ASSIGNMENT
              |
              v
        ACCESS REVIEW
              |
              v
      ROLE / ACCESS UPDATE
              |
              v
       ACCOUNT DISABLEMENT
              |
              v
        ACCESS REVOCATION
```

A mature identity program should integrate identity lifecycle events with HR, directory services, applications, and privileged-access systems.

## **7.17. Authentication mechanisms**

Authentication verifies the identity of a user, device, service, or other entity.

### **7.17.1. Authentication factors**

Authentication factors are commonly grouped into three categories.

| Factor             | Description             | Example                                     |
| ------------------ | ----------------------- | ------------------------------------------- |
| Something you know | Knowledge-based factor  | Password, PIN                               |
| Something you have | Possession-based factor | Hardware security key, authenticator device |
| Something you are  | Inherence-based factor  | Fingerprint, facial recognition             |

Multi-factor authentication (MFA) combines two or more independent factor categories.

Two passwords do not constitute MFA because both are knowledge factors.

### **7.17.2. Authentication methods**

- Password authentication.
- Certificate-based authentication.
- Hardware security keys.
- Time-based one-time passwords (TOTP).
- Push authentication.
- Smart cards.
- Biometrics.
- Challenge-response authentication.
- Passkeys and FIDO2.
- Mutual TLS.
- Kerberos-based authentication.

### **7.17.3. Password security**

A secure password-authentication architecture should include:

- Strong password-hashing algorithms.
- Unique salts.
- Login rate limiting.
- Account lockout or progressive throttling designed to avoid denial-of-service abuse.
- MFA.
- Secure password reset.
- Breach-password screening where appropriate.
- Session expiration.
- Authentication event logging.
- Protection against credential stuffing.

Passwords should never be stored in plaintext or encrypted with a reversible encryption scheme merely to enable login verification.

### **7.17.4. TOTP**

Time-Based One-Time Password (TOTP) generates a temporary code using a shared secret and time-based counter.

The general construction is standardized in RFC 6238.

```
           SHARED SECRET
                 |
                 v
          TIME-BASED VALUE
                 |
                 v
             HMAC
                 |
                 v
       ONE-TIME PASSWORD
                 |
                 v
       USER AUTHENTICATION
```

TOTP is useful, but it can still be phished. Phishing-resistant methods such as FIDO2/WebAuthn security keys or passkeys are preferable for high-risk authentication scenarios where supported.

### **7.17.5. FIDO2 and WebAuthn**

FIDO2 is an authentication ecosystem that includes:

- Web Authentication (WebAuthn).
- Client to Authenticator Protocol (CTAP).

WebAuthn enables public-key-based authentication.

A relying party registers a public key associated with an authenticator. During authentication, the authenticator signs a challenge using its protected private key.

Benefits include:

- Phishing resistance through origin binding.
- Reduced dependence on reusable passwords.
- Strong cryptographic authentication.
- Support for hardware security keys and platform authenticators.

Passkeys are credentials based on public-key cryptography and commonly implemented through FIDO-based mechanisms.

### **7.17.6. Authentication security failures**

Common weaknesses include:

- Weak passwords.
- Password reuse.
- Credential stuffing.
- Brute-force attacks.
- MFA fatigue.
- Phishing.
- Session theft.
- Insecure password recovery.
- Weak device identity.
- Missing account lifecycle controls.

## **7.18. Authorization models**

Authorization determines what an authenticated identity can access and what actions it can perform.

### **7.18.1. Discretionary Access Control**

Discretionary Access Control (DAC) allows resource owners or authorized administrators to control access permissions.

Common example: traditional file ownership and permission models.

### **7.18.2. Mandatory Access Control**

Mandatory Access Control (MAC) enforces centrally defined access policies based on security labels and classifications.

Examples include security systems based on SELinux policy concepts and classified-information models.

### **7.18.3. Role-Based Access Control**

Role-Based Access Control (RBAC) assigns permissions to roles rather than directly assigning every permission to every user.

```
              USERS
                |
                v
               ROLES
                |
                v
            PERMISSIONS
                |
                v
             RESOURCES
```

Example:

| Role             | Permissions                                 |
| ---------------- | ------------------------------------------- |
| Developer        | Access development systems                  |
| QA Engineer      | Access QA environment                       |
| Operations       | Approved deployment and monitoring actions  |
| Security Analyst | Read security alerts and investigate events |
| Administrator    | Explicitly approved administrative actions  |

### **7.18.4. Attribute-Based Access Control**

Attribute-Based Access Control (ABAC) evaluates attributes associated with:

- User.
- Resource.
- Action.
- Environment.
- Context.

Example policy:

```
ALLOW access IF:

User.department == "Finance"
AND
Resource.environment == "Production"
AND
Action == "Read"
AND
Device.compliant == true
AND
AccessRisk == "Low"
```

### **7.18.5. Relationship-Based Access Control**

Relationship-Based Access Control (ReBAC) makes authorization decisions based on relationships between identities and resources.

Examples:

- A user can access a project because they are a member.
- A manager can approve a transaction because they supervise its owner.
- A service can access a resource because it is associated with a particular application.

### **7.18.6. Authorization model comparison**

| Model | Main basis                         | Typical use                            |
| ----- | ---------------------------------- | -------------------------------------- |
| DAC   | Resource ownership                 | Operating-system file permissions      |
| MAC   | Security labels and central policy | High-assurance systems                 |
| RBAC  | Assigned roles                     | Enterprise applications                |
| ABAC  | Attributes and context             | Fine-grained access                    |
| ReBAC | Relationships                      | Collaborative and multi-tenant systems |

Modern systems may combine multiple models.

### **7.18.7. Least privilege**

Every identity should receive only the permissions required to perform its approved responsibilities.

Important implementation principles:

- No unnecessary administrator rights.
- No shared human accounts.
- Short-lived privileged access.
- Separate service identities.
- Restrict production access.
- Review permission assignments.
- Remove obsolete privileges.
- Enforce authorization server-side.

### **7.18.8. Separation of duties**

Separation of Duties (SoD) divides sensitive responsibilities among different people or systems.

For example:

- One employee creates a payment configuration.
- Another approves it.
- A controlled service deploys the approved configuration.
- Security monitoring records the changes.

This reduces the risk of unauthorized actions by a single identity.

## **7.19. OAuth 2.0**

OAuth 2.0 is an authorization framework that allows a client to obtain limited access to protected resources.

It is commonly used for:

- API authorization.
- Mobile applications.
- Web applications.
- Service integrations.
- Delegated access.

OAuth 2.0 is not, by itself, an authentication protocol.

### **7.19.1. OAuth participants**

| Role                 | Responsibility                           |
| -------------------- | ---------------------------------------- |
| Resource Owner       | Entity that controls protected resources |
| Client               | Application requesting access            |
| Authorization Server | Issues access tokens                     |
| Resource Server      | Hosts protected resources                |

### **7.19.2. Authorization Code Flow with PKCE**

For modern user-facing applications, Authorization Code with Proof Key for Code Exchange (PKCE) is an important recommended flow.

Simplified architecture:

```
        USER
         |
         v
       CLIENT
         |
         | Authorization Request
         v
  AUTHORIZATION SERVER
         |
         | User Authentication
         v
  AUTHORIZATION CODE
         |
         v
       CLIENT
         |
         | Code + PKCE Verifier
         v
  AUTHORIZATION SERVER
         |
         | Access Token
         v
       CLIENT
         |
         | Bearer Token
         v
    RESOURCE SERVER
```

PKCE helps protect the authorization-code exchange against interception and misuse.

### **7.19.3. OAuth tokens**

| Token              | Purpose                                    |
| ------------------ | ------------------------------------------ |
| Access Token       | Authorizes access to protected resources   |
| Refresh Token      | Obtains a replacement access token         |
| Authorization Code | Temporary credential exchanged for tokens  |
| ID Token           | Authentication assertion in OpenID Connect |

OAuth access tokens may be opaque or structured, such as JWTs.

### **7.19.4. OAuth security considerations**

- Use Authorization Code with PKCE for applicable clients.
- Validate redirect URIs strictly.
- Avoid implicit flow for new designs.
- Protect refresh tokens.
- Restrict token scopes.
- Enforce token expiration.
- Validate issuer and audience where applicable.
- Use secure client authentication.
- Protect against token leakage.
- Use appropriate sender-constrained tokens for higher-risk environments where supported.

## **7.20. OpenID Connect**

OpenID Connect (OIDC) is an identity layer built on top of OAuth 2.0.

It enables a client to verify an end-user's identity and obtain standardized identity claims.

### **7.20.1. OIDC architecture**

```
               USER
                 |
                 v
              CLIENT
                 |
                 v
          OIDC PROVIDER
                 |
          +------+------+
          |             |
          v             v
     IDENTITY       ACCESS TOKEN
      CLAIMS             |
          |              |
          v              v
       CLIENT       RESOURCE API
```

### **7.20.2. ID Token**

An ID Token is commonly represented as a JSON Web Token (JWT).

It contains identity-related claims such as:

- Issuer (`iss`).
- Subject (`sub`).
- Audience (`aud`).
- Expiration (`exp`).
- Issued-at time (`iat`).
- Nonce, when applicable.

### **7.20.3. OAuth versus OIDC**

| Feature         | OAuth 2.0                       | OpenID Connect                   |
| --------------- | ------------------------------- | -------------------------------- |
| Primary purpose | Authorization                   | Authentication and identity      |
| Access token    | Yes                             | Uses OAuth access tokens         |
| ID token        | No standard ID token            | Yes                              |
| User identity   | Not standardized by OAuth alone | Standardized through OIDC claims |
| Typical use     | API access delegation           | Login and identity federation    |

A common implementation mistake is treating an OAuth access token as proof of user identity without validating an appropriate authentication protocol and token semantics.

## **7.21. JSON Web Tokens**

JSON Web Token (JWT) is a compact token format commonly used to represent claims.

JWT can be signed, MAC-protected, or encrypted using defined JWT constructions.

### **7.21.1. JWT structure**

A compact JWS JWT commonly has three Base64url-encoded components:

```
HEADER.PAYLOAD.SIGNATURE
```

Example structure:

```
{
  "alg": "RS256",
  "typ": "JWT"
}
```

Payload:

```
{
  "sub": "user-123",
  "role": "analyst",
  "iss": "https://identity.example.com",
  "aud": "security-api",
  "exp": 1893456000
}
```

The signature allows the receiver to verify that the signed content has not been modified and was produced by a holder of the signing key.

### **7.21.2. JWT security considerations**

JWTs are not automatically encrypted.

A normal signed JWT payload is readable by anyone who obtains the token.

A secure JWT validation process should verify:

- Signature.
- Allowed algorithm.
- Issuer.
- Audience.
- Expiration.
- Not-before time, where used.
- Subject and other required claims.
- Token type and intended use.

Never accept an attacker-controlled algorithm selection without enforcing an explicit allowed-algorithm policy.

Avoid storing sensitive information in ordinary signed JWT payloads.

### **7.21.3. JWT versus opaque tokens**

| Property      | JWT                                        | Opaque token                                                 |
| ------------- | ------------------------------------------ | ------------------------------------------------------------ |
| Structure     | Structured claims                          | Random or non-self-describing value                          |
| Validation    | Cryptographic and claim validation         | Typically introspection or server-side lookup                |
| Revocation    | More difficult without supporting controls | Can be centralized                                           |
| Data exposure | Claims may be readable                     | No inherent claim disclosure                                 |
| Scaling       | Can support distributed verification       | Requires suitable token lookup or introspection architecture |

Token choice should follow the architecture, revocation requirements, trust boundaries, and performance needs.

## **7.22. SAML and enterprise federation**

Security Assertion Markup Language (SAML) is an XML-based standard for exchanging authentication and authorization information between identity providers and service providers.

It is widely used in enterprise Single Sign-On (SSO).

### **7.22.1. SAML participants**

- Identity Provider (IdP).
- Service Provider (SP).
- User or principal.
- SAML assertion.
- Metadata and trust configuration.

### **7.22.2. Simplified SAML flow**

```
             USER
               |
               v
        SERVICE PROVIDER
               |
               v
         IDENTITY PROVIDER
               |
        User Authentication
               |
               v
        SAML ASSERTION
               |
               v
        SERVICE PROVIDER
               |
               v
        AUTHENTICATED SESSION
```

### **7.22.3. SAML security considerations**

- Validate assertion signatures.
- Validate issuer.
- Validate audience.
- Enforce time conditions.
- Validate destination and recipient.
- Prevent replay.
- Protect signing keys.
- Avoid unsafe XML processing.
- Validate metadata and certificate changes.

SAML should be used with strict assertion-validation logic and carefully managed federation trust.

## **7.23. Kerberos and enterprise authentication**

Kerberos is a network authentication protocol that uses tickets and a trusted Key Distribution Center (KDC).

It is widely used in Windows Active Directory environments and supported by many Unix and Linux systems.

### **7.23.1. Kerberos architecture**

Core components:

- Client.
- Authentication Server (AS).
- Ticket Granting Server (TGS).
- Service server.
- Key Distribution Center (KDC).

The AS and TGS are commonly implemented as parts of the KDC.

### **7.23.2. Simplified Kerberos authentication**

```
             CLIENT
                |
                | Authentication Request
                v
         AUTHENTICATION SERVER
                |
                | Ticket Granting Ticket
                v
             CLIENT
                |
                | Service Ticket Request
                v
         TICKET GRANTING SERVER
                |
                | Service Ticket
                v
             CLIENT
                |
                | Service Ticket
                v
           TARGET SERVICE
                |
                v
          AUTHENTICATED ACCESS
```

### **7.23.3. Kerberos security considerations**

- Protect service accounts.
- Restrict privileged domain accounts.
- Monitor ticket-related anomalies.
- Use strong encryption types.
- Protect KDC infrastructure.
- Maintain time synchronization.
- Review delegation settings.
- Detect unusual service-ticket activity.

### **7.23.4. Kerberos and Active Directory**

Active Directory uses Kerberos extensively for domain authentication.

Related security topics include:

- Service Principal Names (SPNs).
- Delegation.
- Group Policy.
- Domain controllers.
- Ticket lifetimes.
- Service account management.
- Privileged identity protection.

These subjects will be developed further in the enterprise identity security chapter.

## **7.24. Identity federation and Single Sign-On**

Identity federation allows identities and authentication assertions from one security domain to be trusted by another.

Single Sign-On (SSO) allows users to authenticate once and access multiple approved services without separately authenticating to each application.

### **7.24.1. SSO architecture**

```
                 USER
                   |
                   v
             IDENTITY PROVIDER
                   |
          +--------+--------+
          |        |        |
          v        v        v
       APP A     APP B    APP C
          |        |        |
          +--------+--------+
                   |
                   v
           CENTRAL IDENTITY
              GOVERNANCE
```

### **7.24.2. Benefits**

- Centralized identity lifecycle.
- Reduced password reuse.
- Consistent authentication policy.
- Easier access revocation.
- Centralized audit logging.
- Better MFA enforcement.

### **7.24.3. Risks**

A compromised identity provider can have broad consequences.

Important controls:

- Strong MFA.
- Protected administrator accounts.
- Restricted federation trust.
- Secure signing keys.
- Identity provider monitoring.
- Conditional access.
- Emergency access procedures.
- Strong recovery processes.

## **7.25. Secrets management**

Secrets are sensitive values used to authenticate systems, protect information, or establish trusted communication.

Examples include:

- API keys.
- Database passwords.
- OAuth client secrets.
- TLS private keys.
- HMAC keys.
- SSH private keys.
- Encryption keys.
- Service-account credentials.
- Cloud access credentials.
- Signing keys.

### **7.25.1. Common secrets-management failures**

- Hardcoded credentials.
- Secrets committed to Git.
- Secrets stored in plaintext configuration files.
- Shared credentials across environments.
- Long-lived API keys.
- Excessive access to secrets.
- Secrets printed in logs.
- Secrets exposed in CI/CD output.
- Missing rotation procedures.
- Uncontrolled copies in backups.

### **7.25.2. Secrets-management architecture**

```
             APPLICATION
                  |
                  v
          AUTHENTICATED REQUEST
                  |
                  v
          SECRETS MANAGEMENT
                  |
          +-------+-------+
          |       |       |
          v       v       v
        KEYS   PASSWORDS  TOKENS
          |       |       |
          +-------+-------+
                  |
                  v
          CONTROLLED DELIVERY
                  |
                  v
             APPLICATION
```

Applications should retrieve only the secrets they need, and only when authorized.

### **7.25.3. Secrets-management technologies**

| Technology                | Main purpose                                      |
| ------------------------- | ------------------------------------------------- |
| HashiCorp Vault           | Secrets management and dynamic credentials        |
| OpenBao                   | Open-source secrets management                    |
| Infisical                 | Secrets and configuration management              |
| SOPS                      | Encrypted configuration and secrets files         |
| age                       | File encryption                                   |
| Mozilla sops              | Encrypted structured configuration management     |
| Cloud KMS                 | Managed key-management capabilities               |
| Kubernetes Secrets        | Kubernetes secret-object mechanism                |
| External Secrets Operator | Integrates external secret stores with Kubernetes |

Kubernetes Secrets are not automatically secure merely because they are called secrets. Encryption at rest, RBAC, audit logging, and restricted access must be configured appropriately.

### **7.25.4. Dynamic secrets**

Dynamic secrets are generated for a particular client or workload and can have limited lifetimes.

Example:

```
Application Requests Credential
              |
              v
      Secrets Management
              |
              v
      Dynamic Credential Issued
              |
              v
      Application Uses Credential
              |
              v
       Credential Expires
              |
              v
       Access Automatically Ends
```

Dynamic credentials reduce reliance on long-lived shared passwords.

### **7.25.5. Secrets scanning**

Useful tools include:

- Gitleaks.
- TruffleHog.
- detect-secrets.
- Semgrep.

Secret scanning should be integrated into:

- Developer workstations.
- Git pre-commit hooks.
- Pull-request checks.
- CI/CD pipelines.
- Repository history review.
- Periodic enterprise-wide scanning.

If a secret is committed to a repository, removing the visible line is not sufficient. Treat the credential as exposed, revoke or rotate it, and investigate potential use.

## **7.26. Privileged Access Management**

Privileged Access Management (PAM) controls accounts and sessions with elevated permissions.

Privileged identities include:

- Root accounts.
- Domain administrators.
- Database administrators.
- Cloud administrators.
- Network administrators.
- HSM operators.
- CI/CD deployment identities.
- Security platform administrators.
- High-privilege service accounts.

### **7.26.1. PAM capabilities**

- Privileged credential vaulting.
- Just-in-time access.
- Just-enough administration.
- Session recording.
- Approval workflows.
- Credential rotation.
- Privileged account discovery.
- Emergency access control.
- Privileged activity monitoring.

### **7.26.2. Just-in-time access**

Instead of permanently granting administrative permissions, a system grants access for a limited period following an approved request.

```
       ACCESS REQUEST
             |
             v
       POLICY EVALUATION
             |
             v
       APPROVAL / MFA
             |
             v
       TEMPORARY PRIVILEGE
             |
             v
       MONITORED SESSION
             |
             v
       ACCESS AUTOMATICALLY
            EXPIRES
```

### **7.26.3. Privileged identity security checklist**

- Separate administrator and ordinary user accounts.
- Enforce MFA.
- Use privileged credential vaulting.
- Remove shared administrator credentials.
- Apply just-in-time access where possible.
- Record privileged sessions where appropriate.
- Monitor sensitive administrative actions.
- Rotate privileged credentials.
- Restrict service-account privileges.
- Review emergency-access procedures.
- Periodically certify privileged access.

## **7.27. Zero Trust identity architecture**

Zero Trust is a security architecture that avoids treating network location or previous access as sufficient proof of trust.

It emphasizes explicit verification, least privilege, and continuous evaluation.

### **7.27.1. Zero Trust principles**

1. Verify explicitly.
2. Use least-privilege access.
3. Assume breach.
4. Continuously evaluate access.
5. Protect resources rather than relying on network location.
6. Monitor identity and device activity.
7. Reduce implicit trust between services.

### **7.27.2. Zero Trust access architecture**

```
            USER / DEVICE
                  |
                  v
            IDENTITY CHECK
                  |
                  v
          DEVICE POSTURE CHECK
                  |
                  v
           CONTEXT EVALUATION
                  |
                  v
          POLICY DECISION POINT
                  |
           +------+------+
           |             |
           v             v
        PERMIT          DENY
           |
           v
       RESOURCE ACCESS
           |
           v
      CONTINUOUS MONITORING
```

### **7.27.3. Policy Enforcement Point and Policy Decision Point**

A Zero Trust architecture commonly separates:

- **Policy Decision Point (PDP):** Evaluates policy and determines whether access should be permitted.
- **Policy Enforcement Point (PEP):** Enforces the access decision.

A Policy Engine and Policy Administrator may form parts of the decision and administration functions.

### **7.27.4. Identity-aware application access**

Instead of granting broad VPN access to an internal network, organizations can provide access to individual applications based on:

- User identity.
- Device identity.
- Device security posture.
- Application sensitivity.
- User role.
- Location and contextual risk.
- Authentication strength.

This reduces unnecessary network-level trust.

## **7.28. Cryptographic and identity security vulnerabilities**

Cryptographic systems frequently fail because of implementation mistakes, configuration weaknesses, or key-management failures rather than because the underlying mathematics has been broken.

### **7.28.1. Common cryptographic failures**

| Vulnerability                  | Explanation                                  | Defensive control                                |
| ------------------------------ | -------------------------------------------- | ------------------------------------------------ |
| Weak algorithm                 | Obsolete or insufficient cryptography        | Approved algorithms                              |
| Weak key                       | Inadequate key strength                      | Appropriate key sizes                            |
| Key exposure                   | Secret material becomes accessible           | HSM/KMS and access restrictions                  |
| Nonce reuse                    | Reusing a nonce where uniqueness is required | Correct nonce management                         |
| IV misuse                      | Incorrect initialization-vector handling     | Protocol-specific requirements                   |
| Padding oracle                 | Information leakage from decryption behavior | Authenticated encryption and safe error handling |
| Weak randomness                | Predictable cryptographic values             | CSPRNG                                           |
| Insecure password storage      | Fast or unsalted hashing                     | Argon2id or approved password hashing            |
| Missing authentication         | Encryption without origin validation         | AEAD or authenticated protocols                  |
| Certificate validation failure | Invalid identity accepted                    | Strict certificate validation                    |
| Key reuse                      | One key used for unrelated purposes          | Key separation                                   |
| Downgrade                      | Negotiation forced to weaker security        | Secure protocol configuration                    |

### **7.28.2. Common identity failures**

- Broken authentication.
- Broken object-level authorization.
- Excessive privileges.
- Insecure session management.
- Weak password recovery.
- Improper token validation.
- Insecure federation.
- Account enumeration.
- Service-account abuse.
- Missing MFA.
- Incomplete deprovisioning.
- Uncontrolled API credentials.

### **7.28.3. Identity and cryptographic threat mapping**

| Threat                    | Security impact                     | Relevant controls                     |
| ------------------------- | ----------------------------------- | ------------------------------------- |
| Credential theft          | Unauthorized access                 | MFA, phishing resistance              |
| Token theft               | Session or API impersonation        | Token protection, short lifetimes     |
| Signing-key compromise    | Forged signatures or tokens         | HSM, rotation, revocation             |
| Certificate misissuance   | Identity impersonation              | CA governance, CT monitoring          |
| Secret leakage            | Service compromise                  | Secret scanning, rotation             |
| Privilege escalation      | Unauthorized administrative actions | PAM, least privilege                  |
| Replay                    | Reuse of valid captured messages    | Nonces, timestamps, sequence controls |
| Weak key derivation       | Guessable or recoverable secrets    | Approved KDFs                         |
| Insecure trust federation | Cross-domain compromise             | Federation validation and governance  |

## **7.29. Identity and cryptography in software engineering**

Security must be incorporated into application architecture rather than added only at deployment time.

### **7.29.1. Secure application identity architecture**

```
               USER
                 |
                 v
           FRONTEND CLIENT
                 |
                 v
         IDENTITY PROVIDER
                 |
                 v
           ACCESS TOKEN
                 |
                 v
             API GATEWAY
                 |
          +------+------+
          |             |
          v             v
       SERVICE A      SERVICE B
          |             |
          v             v
       DATABASE      MESSAGE BUS
```

### **7.29.2. Secure API design**

An API security implementation should:

- Authenticate clients.
- Validate token signatures or introspect opaque tokens.
- Validate issuer and audience.
- Enforce scopes and roles.
- Perform resource-level authorization.
- Validate request schemas.
- Apply rate limits.
- Protect secrets.
- Use TLS.
- Record security-relevant events.
- Avoid exposing sensitive values in error messages.

### **7.29.3. Service-to-service identity**

Microservices should have explicit workload identities.

Possible approaches:

- mTLS certificates.
- OAuth 2.0 client credentials.
- SPIFFE/SPIRE workload identities.
- Cloud workload identity mechanisms.
- Short-lived service credentials.

Do not treat a service's network location as sufficient authentication.

### **7.29.4. SPIFFE and SPIRE**

SPIFFE (Secure Production Identity Framework for Everyone) defines a framework for workload identity.

SPIRE is an implementation of the SPIFFE specification.

These technologies help establish cryptographic identities for workloads without relying exclusively on long-lived static credentials.

Potential applications:

- Kubernetes workloads.
- Microservices.
- Distributed systems.
- Hybrid cloud infrastructure.
- Secure service-to-service authentication.

Official documentation: [SPIFFE and SPIRE](https://spiffe.io/?utm_source=chatgpt.com)

## **7.30. Cryptography and identity for agentic AI systems**

Agentic AI introduces new identity and authorization challenges.

An AI agent may interact with:

- APIs.
- Filesystems.
- Databases.
- Source repositories.
- Cloud resources.
- Security tools.
- Monitoring systems.
- Human approval workflows.
- Other agents.

Each agent therefore requires a controlled identity and permission model.

### **7.30.1. Agent identity architecture**

```
                 HUMAN USER
                     |
                     v
              AGENT ORCHESTRATOR
                     |
                     v
                AGENT IDENTITY
                     |
          +----------+----------+
          |          |          |
          v          v          v
       TOOL A     TOOL B     TOOL C
          |          |          |
          v          v          v
        API       DATABASE    SECURITY
                              PLATFORM
```

### **7.30.2. Agent identity requirements**

Each agent should have:

- A unique workload identity.
- Explicitly defined permissions.
- Short-lived credentials where practical.
- Secure authentication to tools.
- Auditable tool invocation.
- Controlled secret access.
- Revocation mechanisms.
- Environment-specific authorization.
- Human approval for sensitive actions.

### **7.30.3. Agent authorization**

Consider an autonomous security agent that can:

- Read network inventory.
- Query SIEM alerts.
- Analyze source code.
- Run authorized vulnerability scans.
- Generate security reports.

It should not automatically receive permission to:

- Disable production services.
- Export all customer data.
- Modify payment keys.
- Change production firewall policy.
- Execute unapproved destructive actions.

A useful permission architecture separates capabilities.

| Agent capability       | Example permission                                               |
| ---------------------- | ---------------------------------------------------------------- |
| Reconnaissance         | Read approved asset inventory                                    |
| Vulnerability analysis | Read scanner results                                             |
| Code analysis          | Read approved repositories                                       |
| Testing                | Execute against explicitly scoped lab assets                     |
| Incident investigation | Read security telemetry                                          |
| Containment            | Request approval for predefined actions                          |
| Infrastructure changes | Require separate authorization                                   |
| Key management         | No direct key extraction; approved cryptographic operations only |

### **7.30.4. Agent credential lifecycle**

```
       AGENT INITIALIZATION
               |
               v
        WORKLOAD IDENTITY
               |
               v
        SHORT-LIVED TOKEN
               |
               v
       AUTHORIZED TOOL ACCESS
               |
               v
        AUDIT / MONITORING
               |
               v
       TOKEN EXPIRATION
               |
               v
       REAUTHENTICATION
```

### **7.30.5. Agentic security risks**

- Prompt injection causing unauthorized tool use.
- Credentials exposed in model context.
- Agents exceeding their authorized scope.
- Shared agent credentials.
- Inadequate tool authentication.
- Unverified output treated as trusted instructions.
- Cross-agent privilege escalation.
- Insecure memory or conversation storage.
- Excessive API permissions.
- Unauthorized action through compromised tools.

### **7.30.6. Defensive architecture principles**

1. Give every agent a distinct identity.
2. Separate read-only and write-capable agents.
3. Enforce authorization outside the model.
4. Use short-lived and narrowly scoped credentials.
5. Require explicit approval for high-impact actions.
6. Log tool calls and identity context.
7. Keep private keys outside model-accessible context.
8. Validate all tool arguments.
9. Treat tool outputs as untrusted data.
10. Provide immediate credential revocation.

The model should never be the sole security authority deciding whether its own actions are permitted.

## **7.31. Practical laboratory — Cryptography and identity engineering**



Practical laboratory

Intermediate–Advanced



**Objective:** Build and evaluate a small cryptographic and identity environment using open-source software and safe local test systems.

### **Laboratory architecture**

```
                LOCAL LAB
                    |
          +---------+---------+
          |                   |
          v                   v
      APPLICATION         IDENTITY
         SERVER            SERVER
          |                   |
          v                   v
       TLS CERTS           OIDC / SSO
          |                   |
          +---------+---------+
                    |
                    v
             SECRETS STORE
                    |
                    v
             AUDIT LOGGING
```

Suggested components:

- Linux VM.
- Python application.
- OpenSSL.
- Local CA or development certificate authority.
- PostgreSQL.
- An OIDC identity provider such as Keycloak.
- Vault or OpenBao for secrets management.
- Git repository.
- Gitleaks for secret scanning.

Use development-only credentials and certificates. Never reuse production keys or credentials in this laboratory.

### **Phase 1 — Hashing and integrity**

Create a test file:

```
echo "Security Engineering Lab" > test.txt
```

Calculate its SHA-256 digest:

```
sha256sum test.txt
```

Modify the file and calculate the hash again.

Observe that even a small modification changes the digest.

### **Phase 2 — Symmetric encryption**

Use OpenSSL to create a local test encryption operation:

```
openssl rand -hex 32
```

Generate a test key and use a modern authenticated encryption implementation through a suitable cryptographic library.

Record:

- Algorithm.
- Key length.
- Nonce requirements.
- Authentication behavior.
- Failure behavior when the ciphertext is modified.

Do not use raw encryption commands or manually constructed cryptographic formats as a substitute for a well-designed application protocol.

### **Phase 3 — Public-key cryptography**

Generate a test RSA key pair:

```
openssl genpkey \
  -algorithm RSA \
  -pkeyopt rsa_keygen_bits:3072 \
  -out private.pem
```

Extract the public key:

```
openssl pkey \
  -in private.pem \
  -pubout \
  -out public.pem
```

Inspect the key:

```
openssl pkey -in private.pem -text -noout
```

Keep the private key restricted to the local lab.

### **Phase 4 — Digital signatures**

Create a test message:

```
echo "Authorized Security Test" > message.txt
```

Sign it using a suitable RSA-PSS configuration:

```
openssl dgst -sha256 \
  -sign private.pem \
  -sigopt rsa_padding_mode:pss \
  -out message.sig \
  message.txt
```

Verify it:

```
openssl dgst -sha256 \
  -verify public.pem \
  -signature message.sig \
  -sigopt rsa_padding_mode:pss \
  message.txt
```

Modify the original message and repeat verification.

Observe why signature verification is important for software releases, secure configuration distribution, and trusted update systems.

### **Phase 5 — Local certificate authority**

Build a development-only certificate authority.

Tasks:

1. Create a private CA key.
2. Create a self-signed root certificate.
3. Generate a server key and certificate request.
4. Sign the request with the development CA.
5. Verify the certificate chain.
6. Inspect Subject Alternative Name and validity.
7. Test the certificate with a local HTTPS server.

Important: A development CA should not be installed as a trusted authority on production systems.

### **Phase 6 — Authentication and authorization**

Deploy an OIDC identity provider in the isolated environment.

Implement:

- A test user.
- A developer role.
- A security-analyst role.
- An application client.
- An API resource.
- Role-based access.
- Token expiration.
- Logout and session termination.

Test that an authenticated user cannot access resources outside their assigned permissions.

### **Phase 7 — Secrets management**

Deploy Vault or OpenBao in a suitable development configuration.

Create:

- A development secret.
- A narrowly scoped application policy.
- An application identity.
- A short-lived credential where supported.
- An audit trail.

Verify that an unauthorized test identity cannot access the secret.

Do not use a development server configuration as a production deployment pattern without the required hardening and storage configuration.

### **Phase 8 — Secret scanning**

Initialize a Git repository:

```
git init
```

Run Gitleaks:

```
gitleaks detect --source . --verbose
```

Use a deliberately fabricated test credential to validate detection. Never put a real production credential into the repository for testing.

### **Phase 9 — Security assessment report**

Document:

- Cryptographic algorithms.
- Key storage and access.
- Certificate trust.
- Password storage.
- Authentication flow.
- Authorization policies.
- Token validation.
- Secret lifecycle.
- Audit events.
- Identified weaknesses.
- Remediation and retesting.

### **Laboratory completion checklist**

- Hash and file-integrity verification completed.
- Symmetric encryption examined.
- Public/private key pair generated.
- Digital signature created and verified.
- Certificate authority established.
- Certificate chain validated.
- TLS service configured.
- OIDC authentication deployed.
- RBAC policy tested.
- Secrets store configured.
- Secret scanning performed.
- Security findings documented.

## **7.32. Advanced practical assignments**

Complete these exercises to develop practical cryptographic and identity engineering capabilities.

1. Compare AES-GCM and ChaCha20-Poly1305 in terms of security properties and application requirements.
2. Explain why AES-ECB is unsuitable for ordinary application data encryption.
3. Design an encryption-at-rest architecture for PostgreSQL.
4. Design an envelope-encryption architecture for cloud object storage.
5. Implement password hashing using Argon2id.
6. Develop an API request-signing mechanism using HMAC-SHA-256.
7. Generate and verify digital signatures using Ed25519.
8. Establish a local PKI hierarchy with root and intermediate CAs.
9. Design automated certificate renewal and expiration monitoring.
10. Design an mTLS architecture for internal microservices.
11. Compare OAuth 2.0, OIDC, SAML, and Kerberos.
12. Design RBAC and ABAC policies for a fintech application.
13. Build an authentication and authorization architecture for a payment API.
14. Design a secrets-management lifecycle for development, QA, UAT, and production.
15. Develop a privileged-access management policy.
16. Design a secure HSM integration architecture for a payment switch.
17. Explain the roles of TMK, PEK, MAC keys, DUKPT, TR-31, and TR-34.
18. Design a secure remote key injection architecture.
19. Develop an identity and authorization architecture for autonomous security agents.
20. Create a cryptographic and identity security assessment report.

## **7.33. Knowledge assessment**

### **Cryptography**

1. Explain the CIA Triad and its relationship to cryptography.
2. Differentiate encryption, encoding, and hashing.
3. Explain symmetric and asymmetric cryptography.
4. Describe AES and its supported key lengths.
5. Compare AES-GCM, AES-CBC, and AES-CTR.
6. Explain authenticated encryption.
7. Why must a GCM nonce not be reused with the same key?
8. Explain RSA and its cryptographic applications.
9. Explain elliptic-curve cryptography.
10. Differentiate ECDSA, Ed25519, ECDH, and X25519.
11. Explain hybrid encryption.
12. Describe Diffie–Hellman key agreement.
13. Explain forward secrecy.
14. Compare SHA-256 and Argon2id.
15. Explain password salts and peppers.
16. Differentiate a hash, MAC, and digital signature.
17. Explain HMAC and its applications.
18. Describe cryptographic randomness and entropy.
19. Explain key derivation functions.
20. Describe common cryptographic implementation failures.

### **PKI and key management**

21. Explain the components of PKI.
22. Describe the certificate issuance lifecycle.
23. Explain certificate chain validation.
24. Differentiate CRL and OCSP.
25. Explain certificate pinning and its operational risks.
26. Describe TLS termination and re-encryption.
27. Explain envelope encryption.
28. Differentiate DEK and KEK.
29. Explain key rotation and destruction.
30. Describe the security responsibilities of an HSM.

### **Identity and access management**

31. Explain AAA.
32. Differentiate authentication and authorization.
33. Compare RBAC, ABAC, DAC, and MAC.
34. Explain MFA and phishing-resistant authentication.
35. Describe FIDO2 and WebAuthn.
36. Explain OAuth 2.0 Authorization Code with PKCE.
37. Differentiate OAuth 2.0 and OpenID Connect.
38. Explain JWT structure and validation.
39. Describe SAML federation.
40. Explain Kerberos authentication.
41. Describe privileged access management.
42. Explain Zero Trust identity architecture.

### **Payment and agentic security**

43. Explain the purpose of HSMs in payment processing.
44. Describe payment key hierarchies.
45. Explain DUKPT at a conceptual level.
46. Differentiate TR-31 and TR-34.
47. Explain secure remote key injection.
48. Design secure service identity for a payment gateway.
49. Explain how an AI agent should authenticate to external tools.
50. Design a least-privilege authorization model for an autonomous security agent.

## **7.34. Recommended tools and learning resources**

### **Cryptography and PKI**

[Generar CSR con Open SSL en CMD Windows](https://images.openai.com/static-rsc-4/QbtaM63rD2LXAme7Vr5X8PEMUbdYxIREqLfGOTq9c_0rT4QEe_LrgTj882Owuj35LY-PXfN5-JJbDNw3_kq7RBhBr5GAwfnVv8e_vl9bJJ63xif-yjo2vZmz-KLI5VDiVH_9C5et9q9_n6z1SyMqc3o6CPfO2NR-AXbciFnF5I0?purpose=inline)

**OpenSSL**

Certificate generation, TLS inspection, key generation, signatures, and cryptographic testing.

[Official website](https://www.openssl.org/?utm_source=chatgpt.com)

[Vault 1.18 introduces support for IPv6 and CMPv2 while improving security team user experience](https://images.openai.com/static-rsc-4/KoMzyG9lyipxGH_HBSB__I6uGHiW9vkC3JBzCL8ywBX59qxCazOlQdB-MJRH19XNimx-KytXdhtCcZKlAMD2jH-9ORr7dhv8KMbBno36mJr2MthrWL2S5ORzs16H_BAMTqbK8HVhXyM3Zxd0527YmHImOt4bYbEBmf_LZISGQgw?purpose=inline)

**HashiCorp Vault**

Secrets storage, dynamic credentials, access policies, and key lifecycle workflows.

[Documentation](https://developer.hashicorp.com/vault/docs?utm_source=chatgpt.com)

[OpenBao Services by Adfinis | Secrets Management for Everyone](https://images.openai.com/static-rsc-4/Lstf4T-xd-2wHt_7iB7bMzerHpdCMZoQjBNmvRYf0w5RUDV0yjmJOn2qbim5Dnyf3tk3a9UCjWSk4U6AQ3RzB1xQ4ktmB2QbkT_6DREgibcZ184lrEBmtjyrvGyvfjBqb1pNNY1rr2sffEtKDmeD_Yh4MTOxh9LS93FvZP4mOkU?purpose=inline)

**OpenBao**

Community-driven open-source secrets-management platform.

[Official website](https://openbao.org/?utm_source=chatgpt.com)

[Keycloak Authentication and Authorization in 2025: Pros and Cons](https://images.openai.com/static-rsc-4/heKNjNPR9kKB5liN-rkAgjvlGr9CI8GDXzqU7ADGvkMI_HvkVWfcjCmCg-hNjL-RHY_FdJV48ZOXVEf6YD4fHQQsyeFZiQo_NatP6H3NWP31B16YxumLsr2R75LFzMG_hXzR89PgcENmeVQ-FLEE3XYGmLKOxWtahlAwwQJffw0?purpose=inline)

**Keycloak**

OIDC, OAuth 2.0, SAML, SSO, and centralized identity management.

[Documentation](https://www.keycloak.org/documentation?utm_source=chatgpt.com)

[SPIRE: A case for attestable workload identity | Solo.io](https://images.openai.com/static-rsc-4/buLAihT8kMUO7oa6rUP0zRD4VpmdfhDGr4rwmGgjJnj2mnXRMWW0Zgsqeo4lyvydySeXDf_xn9BUoPL9m-EpW03KRe49b1v82G1w_s-K8Ght5u802QuJWRUf0GG82KQ8BuNMormHIBTLoCFoi_Br3Uz2pyfd5SuJs3e74uz1f3E?purpose=inline)

**SPIFFE / SPIRE**

Cryptographic workload identity and service-to-service trust.

[Official documentation](https://spiffe.io/?utm_source=chatgpt.com)

### **Software security and identity testing**

| Tool       | Application                                      |
| ---------- | ------------------------------------------------ |
| Gitleaks   | Secret scanning                                  |
| TruffleHog | Credential discovery                             |
| Semgrep    | Static analysis                                  |
| testssl.sh | TLS configuration testing                        |
| step-ca    | Certificate authority and certificate automation |
| CFSSL      | PKI and certificate utilities                    |
| Smallstep  | Certificate lifecycle infrastructure             |
| age        | File encryption                                  |
| SOPS       | Encrypted configuration                          |
| OpenSCAP   | Security configuration assessment                |

### **Standards and technical references**

- [NIST Cryptographic Standards and Guidelines](https://csrc.nist.gov/projects/cryptographic-standards-and-guidelines?utm_source=chatgpt.com)
- [NIST SP 800-57 — Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final?utm_source=chatgpt.com)
- [NIST SP 800-63-4 — Digital Identity Guidelines](https://csrc.nist.gov/pubs/sp/800/63/4/final?utm_source=chatgpt.com)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446?utm_source=chatgpt.com)
- [RFC 7519 — JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519?utm_source=chatgpt.com)
- [RFC 6749 — OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749?utm_source=chatgpt.com)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html?utm_source=chatgpt.com)
- [RFC 6238 — TOTP](https://www.rfc-editor.org/rfc/rfc6238?utm_source=chatgpt.com)
- [W3C Web Authentication](https://www.w3.org/TR/webauthn-3/?utm_source=chatgpt.com)
- [SPIFFE architecture](https://spiffe.io/docs/latest/spiffe-about/overview/?utm_source=chatgpt.com)
- [PCI Security Standards Council](https://www.pcisecuritystandards.org/?utm_source=chatgpt.com)
- [EMVCo specifications and resources](https://www.emvco.com/?utm_source=chatgpt.com)

## **7.35. Chapter summary**

Cryptography establishes the technical mechanisms for confidentiality, integrity, authentication, and trust. Identity management establishes who can access systems and what they can do.

The chapter covered:

- Symmetric and asymmetric cryptography.
- AES, RSA, ECC, and modern cryptographic schemes.
- Diffie–Hellman and key agreement.
- Hashing, password hashing, MACs, and signatures.
- PKI, X.509, certificates, and certificate revocation.
- TLS, mTLS, and certificate trust.
- Key lifecycle and envelope encryption.
- HSMs and payment cryptography.
- DUKPT, PIN security, TR-31, and TR-34.
- IAM, AAA, RBAC, ABAC, and PAM.
- OAuth 2.0, OIDC, JWT, SAML, and Kerberos.
- Secrets management and Zero Trust.
- Workload identities and agentic AI security.

**Essential engineering principle:** Cryptographic security is not achieved merely by selecting strong algorithms. It requires correct implementation, secure key custody, trustworthy identity verification, strict authorization, reliable lifecycle management, and continuous auditing.

## **Volume VI — Learning progress**

**Part II — Technical Foundations for Offensive and Defensive Operations**

3 of 4 chapters

75% complete

Chapter 05 — Linux, Windows and Operating System Internals

Chapter 06 — Networking and Infrastructure Security

Chapter 07 — Cryptography, Identity and Trust Infrastructure

Chapter 08 — Programming and Security Automation

**Next: Chapter 08 — Programming and Security Automation**

This chapter will cover security-focused programming in Python, C, Rust, and Bash; secure coding principles; memory safety; input validation; serialization; concurrency; secure API clients; cryptographic library integration; network programming; automation architecture; scripting for reconnaissance and defensive operations; secure tool development; CI/CD security automation; and building reliable security utilities for future agentic systems.