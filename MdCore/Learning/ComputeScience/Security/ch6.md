# **Volume V — Cybersecurity and Offensive/Defensive Security Engineering**

# **Chapter 06 — Applied Cryptography, Public Key Infrastructure, and Key Management**



Chapter 06 of 24

Advanced Cryptographic Engineering



## **6.1 Foundations of Applied Cryptography**

Cryptography is the mathematical and computational discipline of protecting information and communications through transformations governed by keys.

Applied cryptography translates cryptographic theory into practical security mechanisms used by applications, operating systems, networks, financial systems, embedded devices, and distributed infrastructure.

Its primary security objectives are:

1. **Confidentiality:** Prevent unauthorized disclosure of information.
2. **Integrity:** Detect unauthorized modification.
3. **Authentication:** Verify identities or message origins.
4. **Non-repudiation:** Provide evidence supporting attribution of an action, subject to key control, legal context, and operational assurance.
5. **Key establishment:** Establish shared cryptographic secrets.
6. **Forward secrecy:** Protect past session communications when long-term keys are subsequently compromised.
7. **Data authenticity:** Establish confidence in the origin and integrity of data.

Cryptography is not equivalent to cybersecurity. It is one component of a larger security architecture that also requires identity management, secure implementation, access control, monitoring, operational controls, and recovery.

### **Cryptographic system architecture**

```
                Plaintext
                    |
                    v
             Cryptographic
                Algorithm
                    |
             +------+------+
             |             |
             v             v
          Key Input     Parameters
             |             |
             +------+------+
                    |
                    v
             Cryptographic
              Transformation
                    |
                    v
             Ciphertext /
          Authentication Data
                    |
                    v
           Protected Communication
```

A cryptographic algorithm should remain secure even when its design is publicly known. Security should depend on the protection of cryptographic keys rather than secrecy of the algorithm.

This principle is associated with Kerckhoffs's principle.

## **6.2 Mathematical Foundations of Cryptography**

Modern cryptography relies on mathematics, probability, computational complexity, and number theory.

### **6.2.1 Modular arithmetic**

Modular arithmetic operates on integers within a fixed modulus.

\\[ a \equiv b \pmod n \\]

This means that \\(a\\) and \\(b\\) have the same remainder when divided by \\(n\\).

Example:

\\[ 17 \equiv 5 \pmod {12} \\]

Modular arithmetic is fundamental to:

- RSA.
- Diffie–Hellman.
- Elliptic-curve cryptography.
- Finite-field operations.
- Cryptographic group constructions.

### **6.2.2 Prime numbers**

A prime number is an integer greater than one whose only positive divisors are one and itself.

Prime numbers are important in public-key cryptography, particularly RSA and finite-field constructions.

### **6.2.3 Greatest common divisor**

The greatest common divisor of two integers is the largest integer that divides both.

\\[ \gcd(a,b) \\]

The Euclidean algorithm efficiently computes the GCD.

It is used in modular arithmetic and RSA-related calculations.

### **6.2.4 Modular inverse**

The modular inverse of \\(a\\) modulo \\(n\\) is an integer \\(x\\) satisfying:

\\[ ax \equiv 1 \pmod n \\]

A modular inverse exists when:

\\[ \gcd(a,n)=1 \\]

The extended Euclidean algorithm can compute this inverse.

### **6.2.5 Groups and fields**

A group is a mathematical structure containing elements and an operation satisfying properties such as closure, associativity, identity, and inverses.

Cryptographic systems use groups to construct operations that are easy to perform but computationally difficult to reverse under appropriate assumptions.

Finite fields are important in:

- AES.
- Elliptic-curve cryptography.
- Polynomial arithmetic.
- Error detection and correction.

### **6.2.6 Computational complexity**

Cryptographic security frequently relies on problems that are computationally difficult for appropriately constrained adversaries.

Examples include:

- Integer factorization.
- Discrete logarithms.
- Elliptic-curve discrete logarithms.
- Learning With Errors.
- Shortest vector-related problems.

A problem being difficult for known classical algorithms does not automatically establish security against every possible computational model.

### **6.2.7 Entropy and uncertainty**

Entropy measures uncertainty in a random variable.

For a discrete random variable \\(X\\):

\\[ H(X)=-\sum_x P(x)\log_2 P(x) \\]

Cryptographic keys require sufficient unpredictability.

A 256-bit key does not necessarily contain 256 bits of effective entropy if it was generated from a weak or predictable source.

### **6.2.8 Birthday-bound intuition**

For a hash function with an \\(n\\)-bit output, collision probability becomes significant after approximately:

\\[ 2^{n/2} \\]

randomly selected inputs.

This is why an ideal 256-bit hash has approximately 128-bit generic collision resistance.

## **6.3 Cryptographic Primitive Classification**

Cryptographic systems combine different primitives to achieve different security properties.

| Primitive             | Primary purpose                     | Examples                   |
| --------------------- | ----------------------------------- | -------------------------- |
| Symmetric encryption  | Confidentiality                     | AES, ChaCha20              |
| Asymmetric encryption | Confidentiality / key transport     | RSA-OAEP                   |
| Key agreement         | Shared secret establishment         | ECDH, X25519               |
| Hash function         | Data fingerprinting                 | SHA-256, SHA-3             |
| MAC                   | Message authentication              | HMAC, CMAC                 |
| Digital signature     | Integrity and origin authentication | Ed25519, ECDSA, RSA-PSS    |
| KDF                   | Derive cryptographic keys           | HKDF, Argon2id             |
| AEAD                  | Confidentiality and authenticity    | AES-GCM, ChaCha20-Poly1305 |
| Password hashing      | Password verification               | Argon2id, scrypt           |

Choosing an appropriate primitive is only the beginning. Its parameters, implementation, key lifecycle, and protocol context also determine security.

## **6.4 Symmetric Cryptography**

Symmetric cryptography uses a shared secret key for encryption and decryption.

### **Basic architecture**

```
             Sender
                |
             Plaintext
                |
                v
          Symmetric Cipher
                |
             Secret Key
                |
                v
            Ciphertext
                |
       Insecure Communication
                |
                v
          Symmetric Cipher
                |
             Same Key
                |
                v
             Plaintext
             Receiver
```

### **Characteristics**

- High performance.
- Suitable for large data volumes.
- Efficient in hardware and software.
- Requires secure key distribution.
- Requires careful nonce or initialization-vector management.

### **Common symmetric algorithms**

| Algorithm | Key characteristics                             |
| --------- | ----------------------------------------------- |
| AES       | Widely standardized block cipher                |
| ChaCha20  | Stream cipher                                   |
| 3DES      | Legacy block cipher; unsuitable for new designs |
| Camellia  | Standardized block cipher                       |
| SM4       | Block cipher standardized in China              |

AES and ChaCha20 are common choices for modern application encryption.

## **6.5 Advanced Encryption Standard — AES**

AES is a symmetric block cipher standardized by NIST.

It uses:

- Block size: 128 bits.
- Key sizes: 128, 192, or 256 bits.
- Rounds: 10, 12, or 14 respectively.

### **AES internal structure**

AES operates on a 128-bit state arranged conceptually as a 4 × 4 byte matrix.

Its principal transformations are:

1. SubBytes.
2. ShiftRows.
3. MixColumns.
4. AddRoundKey.

The final round omits MixColumns.

### **AES encryption structure**

```
             128-bit Plaintext
                    |
                    v
             Initial AddRoundKey
                    |
                    v
              AES Rounds
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
     SubBytes   ShiftRows   MixColumns
        |           |           |
        +-----------+-----------+
                    |
                AddRoundKey
                    |
                    v
              Final Round
                    |
                    v
             128-bit Ciphertext
```

AES is widely used in:

- TLS.
- Disk encryption.
- Database encryption.
- Cloud storage.
- Secure messaging.
- Payment systems.
- Embedded security.

## **6.6 Block Cipher Modes of Operation**

AES alone encrypts one fixed-size block. Modes of operation define how block ciphers process longer messages.

### **ECB — Electronic Codebook**

ECB independently encrypts each block.

\\[ C_i=E_K(P_i) \\]

Identical plaintext blocks under the same key produce identical ciphertext blocks.

This reveals patterns and makes ECB unsuitable for general-purpose data encryption.

### **CBC — Cipher Block Chaining**

CBC combines each plaintext block with the previous ciphertext block.

\\[ C_i=E_K(P_i\oplus C\_{i-1}) \\]

The first block uses an initialization vector.

CBC requires correct padding and authentication. It is not inherently authenticated encryption.

### **CTR — Counter Mode**

CTR generates a keystream from a block cipher and counter values.

\\[ C_i=P_i\oplus E_K(Nonce\parallel Counter_i) \\]

CTR supports parallel processing and random access, but nonce reuse under the same key is catastrophic.

### **GCM — Galois/Counter Mode**

GCM combines counter-mode encryption with authentication.

It is an AEAD construction and provides:

- Confidentiality.
- Integrity.
- Authentication.
- Associated-data authentication.

### **Mode comparison**

| Mode | Confidentiality                | Authentication                    | New-system suitability                               |
| ---- | ------------------------------ | --------------------------------- | ---------------------------------------------------- |
| ECB  | Yes                            | No                                | Avoid                                                |
| CBC  | Yes                            | No                                | Legacy interoperability only with secure composition |
| CTR  | Yes                            | No                                | Requires separate authentication                     |
| GCM  | Yes                            | Yes                               | Widely recommended                                   |
| XTS  | Storage-sector confidentiality | No general message authentication | Disk encryption use                                  |
| CCM  | Yes                            | Yes                               | Constrained systems                                  |

For new application protocols, authenticated encryption should normally be preferred over unauthenticated encryption.

## **6.7 Authenticated Encryption with Associated Data**

AEAD protects encrypted data and associated unencrypted metadata.

Common AEAD algorithms:

- AES-GCM.
- AES-CCM.
- ChaCha20-Poly1305.
- XChaCha20-Poly1305.

### **AEAD inputs**

- Key.
- Nonce.
- Plaintext.
- Associated data.

### **AEAD output**

- Ciphertext.
- Authentication tag.

Associated data remains visible but is authenticated.

Example:

```
       Plaintext
           |
           v
       AEAD Encrypt
           |
      +----+----+
      |         |
      v         v
  Ciphertext  Auth Tag
      |
      v
  Protected Message
      |
      v
   AEAD Decrypt
      |
  Verify Authentication
      |
   +--+--+
   |     |
 Valid  Invalid
   |     |
   v     v
Plaintext Reject
```

Potential associated data:

- Protocol version.
- Record identifier.
- Tenant identifier.
- Message type.
- Transaction context.

Associated data must be constructed consistently by both communicating parties.

## **6.8 Nonces and Initialization Vectors**

A nonce is a value used once within the relevant cryptographic context.

A nonce is not necessarily secret, but its uniqueness requirements must be respected.

### **Nonce requirements**

Depending on the algorithm, a nonce may need to be:

- Unique per key.
- Unpredictable.
- Generated using a specified construction.
- Correctly synchronized between participants.

For AES-GCM, nonce reuse with the same key can compromise confidentiality and authentication.

### **Engineering strategies**

- Use a carefully designed counter.
- Use a protocol-defined nonce construction.
- Track uniqueness across distributed instances.
- Rotate keys before counter exhaustion.
- Prevent counter rollback.
- Avoid relying on process-local counters when multiple instances share a key.

Nonce design is a system architecture problem, not merely a random-number-generation problem.

## **6.9 Stream Ciphers**

Stream ciphers generate a pseudorandom keystream combined with plaintext.

\\[ C=P\oplus K_s \\]

Where \\(K_s\\) is the generated keystream.

### **ChaCha20**

ChaCha20 is a modern stream cipher designed for efficient software implementations.

Its design uses:

- 32-bit arithmetic.
- Modular addition.
- XOR.
- Bit rotations.
- A structured state.

ChaCha20 is commonly combined with Poly1305 to produce ChaCha20-Poly1305 AEAD.

It is widely used in TLS and other secure communication protocols.

## **6.10 Asymmetric Cryptography**

Asymmetric cryptography uses a public/private key pair.

- Public key: Distributed to parties that need to verify signatures or perform public-key operations.
- Private key: Protected by its authorized owner.

### **Basic architecture**

```
             Key Generation
                    |
              +-----+-----+
              |           |
              v           v
          Public Key   Private Key
              |           |
              |           |
       Distributed       Protected
              |           |
              v           v
        Public Operations Private Operations
```

Applications include:

- Digital signatures.
- Key agreement.
- Public-key encryption.
- Identity certificates.
- Secure boot.
- Code signing.

## **6.11 RSA Cryptography**

RSA is an asymmetric cryptographic algorithm based on the difficulty of factoring appropriately generated large composite integers.

### **Key generation concept**

1. Select two large primes \\(p\\) and \\(q\\).
2. Compute:

\\[ n=pq \\]

3\. Compute:

\\[ \phi(n)=(p-1)(q-1) \\]

4. Select a public exponent \\(e\\).
5. Calculate private exponent \\(d\\):

\\[ ed\equiv1\pmod{\phi(n)} \\]

The public key contains \\(n\\) and \\(e\\). The private key contains \\(d\\) and associated private parameters.

### **RSA operations**

Conceptually:

\\[ C=M^e\bmod n \\]

\\[ M=C^d\bmod n \\]

Real-world RSA must use secure padding schemes.

### **RSA padding**

- OAEP: Encryption padding.
- PSS: Digital signature padding.

Raw textbook RSA must not be used in production systems.

RSA is computationally expensive compared with modern symmetric encryption and is generally better suited to signatures or limited key-establishment use than bulk data encryption.

## **6.12 Diffie–Hellman Key Exchange**

Diffie–Hellman allows two parties to establish a shared secret over an observable communication channel.

### **Conceptual exchange**

```
       Alice                         Bob
         |                            |
   Private Value a              Private Value b
         |                            |
   Public Value A               Public Value B
         |                            |
         +------ Exchange ----------->|
         |<--------- Exchange --------+
         |                            |
    Compute Shared               Compute Shared
       Secret                        Secret
         |                            |
         +------------+---------------+
                      |
                Same Shared Secret
```

An unauthenticated Diffie–Hellman exchange is vulnerable to man-in-the-middle attacks.

Authentication must be provided by certificates, signatures, pre-established credentials, or another trusted mechanism.

## **6.13 Elliptic-Curve Cryptography**

Elliptic-Curve Cryptography (ECC) uses mathematical operations over elliptic curves.

It provides strong security with relatively small key sizes compared with traditional RSA constructions.

### **Important ECC algorithms**

| Algorithm | Purpose                       |
| --------- | ----------------------------- |
| ECDH      | Key agreement                 |
| ECDSA     | Digital signatures            |
| Ed25519   | Edwards-curve signatures      |
| X25519    | Elliptic-curve Diffie–Hellman |
| Ed448     | Edwards-curve signatures      |
| X448      | Elliptic-curve Diffie–Hellman |

### **Advantages**

- Smaller keys.
- Efficient communication.
- Lower bandwidth requirements.
- Useful for constrained devices.
- Efficient signature and key-agreement operations.

### **Engineering considerations**

- Correct curve selection.
- Valid point handling.
- Secure private-key generation.
- Constant-time implementations where required.
- Public-key validation.
- Protocol-level authentication.

## **6.14 Key Agreement Versus Key Transport**

These are different mechanisms.

**Key agreement:** Both parties contribute to establishing a shared secret.

Examples:

- Diffie–Hellman.
- ECDH.
- X25519.

**Key transport:** One party establishes a key and securely transfers it using a public-key mechanism.

Examples include appropriately configured RSA-OAEP-based key transport in supported systems.

Modern protocols often prefer authenticated ephemeral key agreement because it can provide forward secrecy.

## **6.15 Cryptographic Hash Functions**

A cryptographic hash function maps arbitrary-length input to a fixed-length output.

\\[ H:\\{0,1\\}^{\*}\rightarrow\\{0,1\\}^{n} \\]

### **Required properties**

**Preimage resistance:** Given a hash output, finding an input that produces it should be computationally infeasible.

**Second-preimage resistance:** Given an input, finding a different input with the same hash should be computationally infeasible.

**Collision resistance:** Finding any two different inputs with the same hash should be computationally infeasible.

### **Common hash algorithms**

| Algorithm | Output       |
| --------- | ------------ |
| SHA-256   | 256 bits     |
| SHA-384   | 384 bits     |
| SHA-512   | 512 bits     |
| SHA3-256  | 256 bits     |
| SHA3-512  | 512 bits     |
| BLAKE2b   | Configurable |
| BLAKE3    | Configurable |

MD5 and SHA-1 are unsuitable for new collision-resistant security designs.

### **Hashing versus encryption**

| Property            | Hashing                    | Encryption            |
| ------------------- | -------------------------- | --------------------- |
| Reversible          | No                         | Yes, with correct key |
| Secret key required | Not necessarily            | Yes                   |
| Primary use         | Integrity fingerprinting   | Confidentiality       |
| Output              | Fixed or configured digest | Ciphertext            |
| Typical example     | SHA-256                    | AES-GCM               |

A hash alone does not authenticate a message when an attacker can modify both the message and its hash.

## **6.16 Message Authentication Codes**

A Message Authentication Code (MAC) provides message integrity and authentication using a shared secret key.

### **HMAC**

HMAC combines a cryptographic hash function with a secret key.

\\[ HMAC(K,m) \\]

Common variants include:

- HMAC-SHA-256.
- HMAC-SHA-384.
- HMAC-SHA-512.

### **CMAC**

CMAC is a block-cipher-based message authentication construction, commonly used with AES.

### **MAC versus digital signature**

| Property                 | MAC                    | Digital signature                    |
| ------------------------ | ---------------------- | ------------------------------------ |
| Key model                | Shared secret          | Public/private pair                  |
| Verification             | Secret key required    | Public key                           |
| Third-party verification | Generally unsuitable   | Supported cryptographically          |
| Typical use              | Service authentication | Code signing and document signatures |

MACs are useful for service-to-service authentication where both parties are authorized to possess the same secret.

## **6.17 Key Derivation Functions**

A Key Derivation Function (KDF) derives cryptographic keys from existing secret material.

### **HKDF**

HKDF is based on HMAC and is commonly used to derive multiple keys from a shared secret.

Its conceptual stages are:

1. Extract.
2. Expand.

\\[ PRK=HKDF\text{-}Extract(salt,IKM) \\]

\\[ OKM=HKDF\text{-}Expand(PRK,info,L) \\]

Where:

- IKM: Input Keying Material.
- PRK: Pseudorandom Key.
- OKM: Output Keying Material.
- \\(L\\): Requested output length.

HKDF is suitable for key derivation from high-entropy secret material. It is not a password-hashing replacement.

### **Password-based KDFs**

Password-based KDFs are deliberately expensive to slow password guessing.

Examples:

- Argon2id.
- scrypt.
- PBKDF2.

### **Key separation**

A single master secret should not be reused indiscriminately for unrelated cryptographic purposes.

Instead:

```
             Root Secret
                  |
                  v
               HKDF
                  |
        +---------+---------+
        |         |         |
        v         v         v
     Data Key  MAC Key   Session Key
```

Key derivation should use distinct context information for different purposes.

## **6.18 Random Number Generation**

Cryptographic systems require unpredictable values.

Examples:

- Encryption keys.
- Nonces.
- Salts.
- Challenges.
- Session secrets.
- Private-key material.

### **Random-number categories**

| Category | Characteristics                                 |
| -------- | ----------------------------------------------- |
| PRNG     | Deterministic algorithmic generator             |
| CSPRNG   | Cryptographically secure pseudorandom generator |
| TRNG     | Physical entropy source                         |
| DRBG     | Deterministic random bit generator              |

A cryptographically secure pseudorandom number generator is normally seeded using sufficient entropy from an approved operating-system or hardware source.

### **Security failures**

- Predictable seeds.
- Time-based seeding.
- Repeated generator state.
- Incorrect entropy estimation.
- Process cloning and state duplication.
- Insufficient initialization.
- Faulty hardware entropy sources.

Never use ordinary language-level random functions for cryptographic key generation unless they are explicitly documented as cryptographically secure.

## **6.19 Digital Signatures**

Digital signatures use private keys to create signatures that can be verified with corresponding public keys.

### **Digital signature lifecycle**

```
             Original Message
                    |
                    v
              Hash Function
                    |
                    v
                Digest
                    |
                    v
          Sign Using Private Key
                    |
                    v
                Signature
                    |
             Transmit Message
                    |
                    v
           Receiver Verification
                    |
          +---------+---------+
          |                   |
          v                   v
        Valid               Invalid
          |                   |
          v                   v
      Accept Result         Reject
```

### **Signature algorithms**

- RSA-PSS.
- ECDSA.
- Ed25519.
- Ed448.

### **Applications**

- Software signing.
- Firmware signing.
- Certificate signing.
- Document signing.
- Secure boot.
- Package authenticity.
- API request signing.

### **Signature limitations**

A mathematically valid signature does not automatically prove:

- The signer is a specific person.
- The signer understood the content.
- The private key was not compromised.
- The signing operation was legally authorized.

These conclusions require identity assurance, key custody, operational controls, and appropriate legal context.

## **6.20 Cryptographic Protocol Design**

A cryptographic primitive can be secure while the protocol using it is vulnerable.

Protocol design must address:

- Identity authentication.
- Key establishment.
- Message integrity.
- Replay protection.
- Nonce management.
- Version negotiation.
- Downgrade prevention.
- Error handling.
- Key rotation.
- Session termination.
- Forward secrecy.

### **Protocol security principles**

1. Use established, reviewed protocols.
2. Avoid inventing cryptographic constructions.
3. Authenticate the parties.
4. Bind identities to key exchanges.
5. Use authenticated encryption.
6. Separate cryptographic keys by purpose.
7. Validate all security parameters.
8. Fail securely.
9. Support cryptographic agility.
10. Test implementations against known protocol attacks.

## **6.21 Transport Layer Security**

TLS protects communication between endpoints.

TLS 1.3 is specified in RFC 8446.

### **TLS 1.3 handshake**

```
              Client                     Server
                 |                          |
                 |------ ClientHello ------>|
                 |                          |
                 |<----- ServerHello -------|
                 |                          |
                 |<-- Encrypted Extensions -|
                 |<----- Certificate -------|
                 |<---- CertificateVerify --|
                 |<------ Finished ---------|
                 |                          |
                 |------- Finished -------->|
                 |                          |
                 +------ Secure Channel ----+
```

The handshake establishes cryptographic parameters and authenticates the server. Client authentication can also be performed when required.

### **TLS 1.3 security characteristics**

- Modern key agreement.
- Authenticated handshake.
- Forward secrecy with ephemeral key exchange.
- AEAD record protection.
- Reduced legacy cryptographic complexity.
- Encrypted handshake messages after key establishment.

### **Mutual TLS**

Mutual TLS authenticates both communicating endpoints using certificates.

Common applications:

- Microservices.
- Payment gateways.
- Internal APIs.
- Device-to-server communication.
- Workload authentication.

TLS encryption does not replace application authorization.

## **6.22 Public Key Infrastructure**

Public Key Infrastructure (PKI) is a framework for managing public keys, certificates, identities, trust relationships, and certificate lifecycle operations.

### **PKI components**

| Component              | Responsibility                        |
| ---------------------- | ------------------------------------- |
| Certificate Authority  | Issues and signs certificates         |
| Root CA                | Establishes trust anchor              |
| Intermediate CA        | Delegated certificate issuance        |
| Registration Authority | Validates certificate requests        |
| Certificate Repository | Publishes certificates                |
| CRL                    | Certificate Revocation List           |
| OCSP                   | Online Certificate Status Protocol    |
| Relying Party          | Validates and trusts certificates     |
| HSM                    | Protects sensitive cryptographic keys |

### **PKI architecture**

```
                 Root CA
                    |
             +------+------+
             |             |
             v             v
         Intermediate   Intermediate
             CA             CA
             |              |
       +-----+-----+        |
       |           |        |
       v           v        v
    Server      Device    Code Signing
  Certificate Certificate Certificate
       |           |        |
       +-----------+--------+
                   |
                   v
             Relying Parties
```

A root CA should have particularly strong protection because compromise can undermine the trust of certificates issued under its authority.

## **6.23 X.509 Digital Certificates**

X.509 certificates bind public keys to identities through a signed certificate structure.

### **Common certificate fields**

- Version.
- Serial number.
- Signature algorithm.
- Issuer.
- Validity period.
- Subject.
- Subject Public Key Info.
- Extensions.
- Certificate signature.

### **Important extensions**

| Extension                | Purpose                                   |
| ------------------------ | ----------------------------------------- |
| Basic Constraints        | CA and path-length constraints            |
| Key Usage                | Permitted cryptographic operations        |
| Extended Key Usage       | Application-specific purposes             |
| Subject Alternative Name | DNS names, IP addresses, other identities |
| Authority Key Identifier | Identifies issuer key                     |
| Subject Key Identifier   | Identifies subject key                    |
| Certificate Policies     | Policy identifiers                        |
| Name Constraints         | Restricts permitted names                 |

### **Certificate validation**

A relying party should validate:

1. Certificate signature.
2. Certification path.
3. Trust anchor.
4. Validity period.
5. Identity matching.
6. Key usage.
7. Extended key usage.
8. Basic constraints.
9. Revocation status according to policy.
10. Algorithm and key-strength requirements.

Certificate validation must be explicit. Disabling verification to resolve deployment problems destroys an essential security control.

## **6.24 Certificate Lifecycle Management**

Certificates have a lifecycle:

```
       Certificate Request
               |
               v
       Identity Verification
               |
               v
         Certificate Issuance
               |
               v
          Deployment
               |
               v
         Renewal / Rotation
               |
        +------+------+
        |             |
        v             v
      Expiry       Revocation
        |             |
        +------+------+
               |
               v
         Retirement
```

Operational responsibilities include:

- Inventory.
- Ownership.
- Expiration monitoring.
- Automated renewal.
- Private-key protection.
- Revocation.
- Trust-store management.
- Incident response.

Certificate expiration is a major operational risk, especially in large distributed systems.

## **6.25 Certificate Revocation**

A certificate may need to be revoked before its expiration date.

Reasons include:

- Private-key compromise.
- Incorrect issuance.
- Identity change.
- Device retirement.
- CA compromise.
- Policy violation.

### **CRL**

A Certificate Revocation List is a signed list of revoked certificates published by a CA.

### **OCSP**

Online Certificate Status Protocol provides certificate status information.

### **Revocation design considerations**

- Availability of revocation infrastructure.
- Caching.
- Response freshness.
- Fail-open versus fail-closed policy.
- Privacy.
- Network dependencies.
- Emergency revocation procedures.

The appropriate revocation behavior depends on the application and its risk model.

## **6.26 Certificate Transparency**

Certificate Transparency (CT) improves visibility into publicly trusted TLS certificate issuance.

It uses append-only, publicly auditable logs.

CT helps domain owners and monitors discover unexpected or unauthorized certificate issuance.

It does not replace certificate validation, revocation, or private-key protection.

## **6.27 Cryptographic Key Management**

Key management is the process of controlling cryptographic keys throughout their lifecycle.

Poor key management can invalidate otherwise strong cryptographic algorithms.

### **Key lifecycle**

1. Generation.
2. Registration.
3. Distribution.
4. Storage.
5. Activation.
6. Usage.
7. Rotation.
8. Revocation or suspension.
9. Archival.
10. Destruction.

### **Key management architecture**

```
             Key Generation
                    |
                    v
              Key Registration
                    |
                    v
             Secure Distribution
                    |
                    v
               Key Storage
                    |
                    v
              Authorized Usage
                    |
                    v
              Rotation / Renewal
                    |
                    v
              Deactivation
                    |
                    v
             Secure Destruction
```

### **Key metadata**

A key-management system should maintain appropriate metadata:

- Key identifier.
- Algorithm.
- Key size or parameters.
- Purpose.
- Owner.
- Creation time.
- Activation time.
- Expiration time.
- Rotation policy.
- Status.
- Version.
- Cryptographic usage restrictions.

Metadata should not expose secret key material.

## **6.28 Key Hierarchies**

Large systems use hierarchical key-management structures.

Example:

```
             Root Key
                 |
                 v
         Key Encryption Key
                 |
                 v
          Data Encryption Key
                 |
                 v
             Data Records
```

### **Key types**

| Key type         | Purpose                                   |
| ---------------- | ----------------------------------------- |
| Root Key         | Protects higher-level key hierarchy       |
| KEK              | Encrypts or wraps other keys              |
| DEK              | Encrypts application data                 |
| Signing Key      | Creates digital signatures                |
| Verification Key | Verifies digital signatures               |
| MAC Key          | Generates and verifies MACs               |
| Session Key      | Protects session communications           |
| Device Key       | Establishes device cryptographic identity |

A key's purpose must be explicit and enforced by the cryptographic system.

## **6.29 Key Wrapping and Envelope Encryption**

Envelope encryption uses one key to encrypt data and another key to protect the data-encryption key.

### **Architecture**

```
             Plaintext Data
                    |
                    v
             Data Encryption Key
                    |
                    v
               AEAD Encrypt
                    |
             +------+------+
             |             |
             v             v
          Ciphertext     DEK
                            |
                            v
                     Key Encryption Key
                            |
                            v
                       Wrapped DEK
                            |
                            v
                Store Ciphertext + Wrapped DEK
```

Benefits:

- Limits exposure of master keys.
- Supports key rotation.
- Separates data encryption from key protection.
- Enables centralized key management.
- Supports scalable cloud storage encryption.

Key rotation of a KEK can often be performed by rewrapping DEKs rather than decrypting and re-encrypting all underlying data, depending on the design.

## **6.30 Hardware Security Modules**

A Hardware Security Module (HSM) is a specialized device designed to protect cryptographic operations and sensitive key material.

### **HSM capabilities**

- Secure key generation.
- Key storage.
- Encryption and decryption.
- Digital signatures.
- MAC generation and verification.
- Key wrapping.
- Secure key import and export under policy.
- Cryptographic random generation.
- Access control.
- Audit logging.

### **HSM architecture**

```
           Applications
                 |
                 v
        Cryptographic Middleware
                 |
                 v
             HSM Client
                 |
          Authenticated Channel
                 |
                 v
          Hardware Security Module
                 |
       +---------+---------+
       |         |         |
       v         v         v
    Key Store  Crypto    Audit
               Engine    Records
```

### **HSM deployment models**

- Network-attached HSM.
- PCIe HSM.
- Cloud HSM.
- Managed HSM service.
- Embedded secure cryptographic hardware.

### **HSM security considerations**

- Physical security.
- Tamper resistance.
- Authentication.
- Administrative separation.
- Key backup.
- High availability.
- Firmware integrity.
- Secure configuration.
- Auditability.
- Disaster recovery.

An HSM does not make an insecure application secure. Applications must still enforce correct authorization, protocol validation, and key-use restrictions.

## **6.31 Trusted Platform Module and Secure Elements**

TPM and secure elements provide hardware-backed cryptographic capabilities.

### **Trusted Platform Module**

A TPM can support:

- Key generation.
- Protected key storage.
- Platform measurements.
- Attestation.
- Sealing.
- Secure boot-related workflows.

### **Secure element**

A secure element is a tamper-resistant component designed to protect sensitive credentials and cryptographic operations.

Applications include:

- Smart cards.
- Payment devices.
- SIMs.
- Embedded IoT devices.
- Hardware-backed authentication.

### **TPM versus HSM versus secure element**

| Technology        | Typical scope                              |
| ----------------- | ------------------------------------------ |
| TPM               | Platform identity and integrity            |
| HSM               | Enterprise cryptographic services          |
| Secure element    | Embedded credential protection             |
| Software keystore | Software-managed cryptographic key storage |
| TEE               | Isolated execution environment             |

These technologies overlap in some capabilities but serve different deployment and assurance requirements.

## **6.32 Cryptographic Key Ceremony and Governance**

A key ceremony is a controlled procedure for creating or handling sensitive cryptographic keys.

It may involve:

- Approved participants.
- Defined responsibilities.
- Dual control.
- Split knowledge.
- Controlled equipment.
- Documented approvals.
- Evidence collection.
- Independent verification.

### **Governance requirements**

- Key ownership.
- Separation of duties.
- Approved key purposes.
- Authorized access.
- Secure backups.
- Incident procedures.
- Rotation requirements.
- Destruction verification.
- Compliance evidence.

Key ceremonies are especially important for high-assurance financial and payment cryptographic environments.

## **6.33 Payment Cryptography and PIN Security**

Payment systems use specialized cryptographic architectures to protect cardholder data, PIN information, transaction authentication, and cryptographic keys.

### **Payment cryptography concepts**

| Concept   | Purpose                                                    |
| --------- | ---------------------------------------------------------- |
| PIN block | Encodes PIN data for protected processing                  |
| DUKPT     | Derives transaction-specific keys                          |
| TMK       | Terminal Master Key                                        |
| TPK       | Terminal PIN Key                                           |
| TDK       | Terminal Data Key                                          |
| KEK       | Protects other keys                                        |
| ZMK       | Zone Master Key in applicable key-management architectures |
| HSM       | Protects and performs cryptographic operations             |
| RKI       | Remote Key Injection                                       |
| TR-31     | Key-block specification                                    |
| TR-34     | Remote key distribution mechanisms                         |
| P2PE      | Point-to-Point Encryption                                  |

The exact key names, key hierarchy, and permitted usages depend on the payment architecture and applicable standards.

### **Payment terminal architecture**

```
             POS Terminal
                   |
             Protected PIN Data
                   |
                   v
              Secure Channel
                   |
                   v
             Payment Gateway
                   |
                   v
             HSM Middleware
                   |
                   v
                  HSM
                   |
       +-----------+-----------+
       |                       |
       v                       v
   PIN Operations          Key Operations
       |                       |
       +-----------+-----------+
                   |
                   v
            Payment Switch
                   |
                   v
               Acquirer
```

### **DUKPT**

Derived Unique Key Per Transaction is a key-management approach that derives transaction-specific keys from a protected initial key and transaction counter/state.

Important concepts:

- Initial Key.
- Key Serial Number.
- Transaction counter.
- Derived transaction key.
- Key usage restrictions.

DUKPT reduces dependence on a single long-lived transaction key and supports controlled transaction-key derivation.

### **TR-31**

ANSI X9.143, historically associated with the TR-31 key-block specification, defines a method for protecting and transporting symmetric keys with associated key attributes.

Key blocks help bind key material to metadata such as:

- Key usage.
- Algorithm.
- Mode of use.
- Exportability.
- Version information.

### **TR-34**

ANSI X9.24-2 and associated key-management specifications address remote distribution of symmetric keys using asymmetric cryptographic techniques.

TR-34 is relevant to remote key distribution and controlled provisioning architectures.

### **RKI**

Remote Key Injection enables secure provisioning of cryptographic keys into payment terminals.

Its architecture must include:

- Device identity.
- Device authentication.
- Authorized key distribution.
- Secure key protection.
- HSM-backed cryptographic operations.
- Key lifecycle governance.
- Auditability.
- Revocation and recovery procedures.

The detailed implementation must follow applicable PCI PIN, PCI PTS, and payment-network requirements.

## **6.34 Cryptographic Controls for Embedded and IoT Systems**

Embedded systems face constraints involving memory, processing capacity, power, storage, and physical exposure.

### **Key engineering requirements**

- Hardware-backed key storage where feasible.
- Secure random-number generation.
- Secure boot.
- Firmware signature verification.
- Authenticated device enrollment.
- Protected communication.
- Credential rotation.
- Secure firmware updates.
- Device revocation.
- Physical tamper considerations.

### **Embedded cryptographic architecture**

```
              Device Boot
                  |
                  v
           Bootloader Verification
                  |
                  v
            Firmware Verification
                  |
                  v
             Secure Execution
                  |
                  v
          Hardware Key Protection
                  |
                  v
             Device Identity
                  |
                  v
             mTLS Communication
```

For constrained devices, cryptographic design must be evaluated against actual hardware capabilities and implementation quality rather than simply selecting the smallest algorithm.

## **6.35 Cryptographic Implementation in Rust**

Rust provides a strong foundation for implementing security-sensitive applications, but memory safety alone does not guarantee cryptographic correctness.

### **Recommended cryptographic libraries**

| Library            | Purpose                                   |
| ------------------ | ----------------------------------------- |
| RustCrypto         | Collection of cryptographic crates        |
| `ring`             | Cryptographic primitives                  |
| `aws-lc-rs`        | Cryptographic operations backed by AWS-LC |
| `rustls`           | TLS implementation                        |
| `argon2`           | Password hashing                          |
| `ed25519-dalek`    | Ed25519 signatures                        |
| `x25519-dalek`     | X25519 key agreement                      |
| `aes-gcm`          | AES-GCM                                   |
| `chacha20poly1305` | ChaCha20-Poly1305                         |
| `hkdf`             | Key derivation                            |
| `sha2`             | SHA-2 hashing                             |

Selection should consider maintenance, security review, supported algorithms, platform requirements, and dependency provenance.

### **Example: AES-GCM encryption**

Illustrative Rust example:

```
use aes_gcm::{
    aead::{Aead, KeyInit, OsRng, rand_core::RngCore},
    Aes256Gcm,
    Nonce,
};

fn encrypt(
    key: &[u8; 32],
    plaintext: &[u8],
) -> Result<(Vec<u8>, [u8; 12]), Box<dyn std::error::Error>> {
    let cipher = Aes256Gcm::new_from_slice(key)?;

    let mut nonce_bytes = [0u8; 12];
    OsRng.fill_bytes(&mut nonce_bytes);

    let nonce = Nonce::from_slice(&nonce_bytes);

    let ciphertext = cipher.encrypt(nonce, plaintext)?;

    Ok((ciphertext, nonce_bytes))
}

fn decrypt(
    key: &[u8; 32],
    ciphertext: &[u8],
    nonce_bytes: &[u8; 12],
) -> Result<Vec<u8>, Box<dyn std::error::Error>> {
    let cipher = Aes256Gcm::new_from_slice(key)?;

    let nonce = Nonce::from_slice(nonce_bytes);

    let plaintext = cipher.decrypt(nonce, ciphertext)?;

    Ok(plaintext)
}
```

**Important production requirements:**

- Never reuse a nonce with the same AES-GCM key.
- The example generates a random nonce but does not implement a distributed uniqueness guarantee.
- Persist the nonce alongside the ciphertext.
- Protect the key using a suitable key-management system.
- Authenticate relevant metadata as associated data.
- Define key rotation and versioning.
- Avoid logging plaintext or key material.
- Treat authentication failure as a hard failure.

## **6.36 Cryptographic Implementation in Python**

Python is useful for prototyping, automation, integration testing, and cryptographic operations through established libraries.

### **Common libraries**

- `cryptography`.
- PyCA.
- PyCryptodome.
- OpenSSL bindings.

Example using the `cryptography` package:

```
import osfrom cryptography.hazmat.primitives.ciphers.aead import AESGCMkey = AESGCM.generate_key(bit_length=256)aesgcm = AESGCM(key)nonce = os.urandom(12)plaintext = b"confidential payment metadata"associated_data = b"payment-record-v1"ciphertext = aesgcm.encrypt(    nonce,    plaintext,    associated_data)recovered = aesgcm.decrypt(    nonce,    ciphertext,    associated_data)assert recovered == plaintext
```

The example is suitable for demonstrating an AEAD API. Production systems still need secure key storage, nonce management, versioning, and access controls.

## **6.37 Cryptographic Testing and Validation**

Cryptographic systems must be tested for correctness, interoperability, resilience, and implementation weaknesses.

### **Testing categories**

**1. Known-answer testing**

Verify outputs against trusted test vectors.

**2. Algorithm validation**

Confirm that the implementation conforms to the intended specification.

**3. Interoperability testing**

Verify compatibility across independent implementations.

**4. Negative testing**

Test invalid keys, malformed inputs, invalid signatures, corrupted ciphertext, and incorrect authentication tags.

**5. Side-channel testing**

Evaluate information leakage through timing, power consumption, electromagnetic emissions, or other observable behavior.

**6. Fuzz testing**

Test parsers, certificate handling, protocol messages, and cryptographic API boundaries using malformed inputs.

**7. Fault-injection testing**

Evaluate behavior under hardware or execution faults in controlled environments.

### **Important validation resources**

- NIST Cryptographic Algorithm Validation Program.
- Project Wycheproof.
- RFC test vectors.
- OpenSSL test suites.
- Library-specific security advisories.

Passing algorithm test vectors does not automatically establish that an entire application is secure.

## **6.38 Side-Channel Attacks and Defensive Engineering**

Side-channel attacks exploit information unintentionally exposed during cryptographic execution.

### **Common side channels**

| Side channel             | Potential leakage                                      |
| ------------------------ | ------------------------------------------------------ |
| Timing                   | Execution duration                                     |
| Power analysis           | Power consumption                                      |
| Electromagnetic analysis | Electromagnetic emissions                              |
| Cache analysis           | Memory access patterns                                 |
| Branch behavior          | Conditional execution                                  |
| Fault analysis           | Errors induced by physical or environmental conditions |

### **Defensive measures**

- Constant-time implementations.
- Avoid secret-dependent memory access.
- Use reviewed cryptographic libraries.
- Hardware protections.
- Fault detection.
- Secure execution environments.
- Appropriate physical protection.
- Avoid custom cryptographic implementations.

Constant-time behavior is particularly important for operations involving secret keys and private-key material.

## **6.39 Cryptographic Failures and Common Engineering Mistakes**

| Failure                          | Consequence                          | Prevention                        |
| -------------------------------- | ------------------------------------ | --------------------------------- |
| Weak random generation           | Predictable keys                     | CSPRNG                            |
| Nonce reuse                      | Confidentiality/integrity compromise | Unique nonce management           |
| ECB usage                        | Pattern leakage                      | AEAD                              |
| Hardcoded keys                   | Credential exposure                  | Centralized key management        |
| Weak password hashing            | Faster offline guessing              | Argon2id                          |
| Incorrect certificate validation | Impersonation                        | Strict PKI validation             |
| Custom cryptography              | Undetected design flaws              | Established libraries             |
| Key reuse across purposes        | Cross-protocol compromise            | Key separation                    |
| No key rotation                  | Extended compromise exposure         | Lifecycle automation              |
| Missing authentication           | Ciphertext manipulation              | AEAD                              |
| Insecure error handling          | Information leakage                  | Uniform failure behavior          |
| Weak private-key storage         | Identity compromise                  | HSM or hardware-backed protection |

## **6.40 Cryptographic Agility**

Cryptographic agility is the ability to transition cryptographic algorithms, parameters, certificates, and key-management mechanisms without redesigning the entire system.

It is increasingly important because:

- Algorithms age.
- Security recommendations change.
- New attacks emerge.
- Regulatory requirements evolve.
- Quantum computing changes long-term assumptions.

### **Agility architecture**

```
          Application
               |
               v
      Cryptographic Interface
               |
        Algorithm Policy
               |
       +-------+-------+
       |       |       |
       v       v       v
      AES   ChaCha20  Future
      GCM   Poly1305  Algorithms
       |       |       |
       +-------+-------+
               |
               v
        Key Management
               |
               v
        Protected Storage
```

Applications should avoid hardcoding cryptographic algorithms throughout business logic.

Instead, they should use controlled cryptographic interfaces and explicit algorithm policies.

## **6.41 Post-Quantum Cryptography**

Post-Quantum Cryptography (PQC) studies cryptographic algorithms designed to resist attacks from sufficiently capable quantum computers.

Shor's algorithm threatens the security assumptions underlying conventional RSA and elliptic-curve public-key cryptography.

Grover's algorithm affects generic search complexity and can reduce the effective security margin of symmetric-key constructions.

### **NIST-standardized post-quantum algorithms**

| Algorithm | Purpose                         | Standard |
| --------- | ------------------------------- | -------- |
| ML-KEM    | Key encapsulation               | FIPS 203 |
| ML-DSA    | Digital signatures              | FIPS 204 |
| SLH-DSA   | Stateless hash-based signatures | FIPS 205 |

### **ML-KEM**

Module-Lattice-Based Key-Encapsulation Mechanism is designed to establish shared secrets using lattice-based cryptography.

### **ML-DSA**

Module-Lattice-Based Digital Signature Algorithm provides post-quantum digital signatures.

### **SLH-DSA**

Stateless Hash-Based Digital Signature Algorithm provides signatures based on hash-function constructions.

### **PQC migration considerations**

- Inventory current cryptographic dependencies.
- Identify long-lived sensitive information.
- Determine vulnerable public-key operations.
- Evaluate certificate and protocol compatibility.
- Assess performance and message-size implications.
- Plan key and certificate migration.
- Test interoperability.
- Maintain algorithm agility.
- Evaluate hybrid key establishment where appropriate.

### **Harvest-now, decrypt-later risk**

An attacker may collect encrypted data today and attempt to decrypt it in the future if cryptographic assumptions become vulnerable.

This is especially relevant to information with long confidentiality lifetimes, including financial, medical, government, and strategic records.

## **6.42 Hybrid Cryptography**

Hybrid cryptographic systems combine classical and post-quantum mechanisms.

For example, a protocol may combine classical elliptic-curve key agreement with a post-quantum KEM.

The resulting secret can be derived using a carefully specified combiner.

Hybrid designs aim to preserve security if one component remains secure, subject to the protocol's precise construction and assumptions.

They should use standardized, reviewed protocol profiles rather than ad hoc combinations.

## **6.43 Cryptography in Cloud-Native and Distributed Systems**

Distributed systems create additional cryptographic challenges.

### **Major concerns**

- Service identity.
- Key distribution.
- Certificate rotation.
- Secret synchronization.
- Multi-tenant key separation.
- Data encryption.
- Database encryption.
- Backup protection.
- Workload isolation.
- Cross-region recovery.

### **Cloud-native cryptographic architecture**

```
                Cloud Platform
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Workload     Database    Object Storage
          |           |           |
          v           v           v
         mTLS       Data Key    Envelope Encryption
          |           |           |
          +-----------+-----------+
                      |
                      v
                Key Management
                      |
                      v
                Cloud KMS / HSM
                      |
                      v
              Audit and Monitoring
```

### **Database encryption approaches**

- Full-disk encryption.
- Database storage encryption.
- Column-level encryption.
- Application-level encryption.
- Client-side encryption.

Application-level encryption may reduce the amount of sensitive information visible to database administrators, but it can complicate searching, indexing, reporting, and recovery.

Encryption design should consider the complete data lifecycle.

## **6.44 Data-at-Rest and Data-in-Transit Protection**

### **Data at rest**

Data stored on:

- Disks.
- Databases.
- Object storage.
- Backups.
- Mobile devices.
- Embedded devices.

### **Data in transit**

Data moving through:

- Networks.
- APIs.
- Message brokers.
- Service-to-service channels.
- Device communication.
- External integrations.

### **Data protection architecture**

```
              Application Data
                      |
           +----------+----------+
           |                     |
           v                     v
        At Rest               In Transit
           |                     |
       AES-GCM                TLS 1.3
           |                     |
       Envelope              Certificate
       Encryption            Validation
           |                     |
           +----------+----------+
                      |
                      v
                Key Management
                      |
                      v
                 HSM / KMS
```

Encryption does not replace access control, secure deletion, data minimization, or appropriate logging policies.

## **6.45 Cryptographic Governance and Compliance**

Cryptographic systems often operate within formal security and regulatory frameworks.

### **Relevant standards and frameworks**

| Standard         | Relevance                                  |
| ---------------- | ------------------------------------------ |
| NIST SP 800-57   | Key management                             |
| NIST SP 800-56A  | Discrete-logarithm key establishment       |
| NIST SP 800-56B  | Integer-factorization key establishment    |
| NIST SP 800-56C  | Key derivation                             |
| NIST SP 800-131A | Cryptographic algorithm transitions        |
| FIPS 140-3       | Cryptographic module security requirements |
| FIPS 197         | AES                                        |
| FIPS 180-4       | Secure Hash Standard                       |
| FIPS 202         | SHA-3                                      |
| FIPS 203         | ML-KEM                                     |
| FIPS 204         | ML-DSA                                     |
| FIPS 205         | SLH-DSA                                    |
| ISO/IEC 11770    | Key management                             |
| ISO/IEC 19790    | Cryptographic module security              |
| PCI PIN          | Payment PIN security                       |
| PCI PTS          | Payment device security                    |
| PCI P2PE         | Point-to-point encryption                  |

### **Important compliance distinction**

Using AES or an HSM does not automatically make an implementation FIPS compliant.

FIPS validation applies to specific cryptographic modules, configurations, versions, and operational environments.

Similarly, deploying an HSM does not automatically establish PCI compliance. The complete architecture, procedures, access controls, key management, and applicable assessment requirements must be satisfied.

## **6.46 Practical Laboratory Series**

All exercises should be performed using controlled test keys, synthetic data, and authorized systems.

| Lab | Exercise                                | Technologies   |
| --- | --------------------------------------- | -------------- |
| 01  | Implement SHA-256 and SHA-3 hashing     | Rust, Python   |
| 02  | Compare hash properties                 | Python         |
| 03  | Implement HMAC verification             | Rust           |
| 04  | Encrypt and decrypt using AES-GCM       | Rust           |
| 05  | Implement ChaCha20-Poly1305             | Rust           |
| 06  | Explore AES block modes                 | Python         |
| 07  | Implement HKDF key derivation           | Rust           |
| 08  | Generate and verify Ed25519 signatures  | Rust           |
| 09  | Establish X25519 shared secrets         | Rust           |
| 10  | Generate an X.509 certificate hierarchy | OpenSSL        |
| 11  | Configure a TLS 1.3 server              | Rust, rustls   |
| 12  | Implement mutual TLS                    | Rust           |
| 13  | Build a certificate-expiration monitor  | Python         |
| 14  | Integrate a secrets manager             | Vault          |
| 15  | Implement envelope encryption           | Python         |
| 16  | Simulate key rotation                   | PostgreSQL     |
| 17  | Integrate a test HSM environment        | PKCS#11        |
| 18  | Design device certificate enrollment    | Embedded C     |
| 19  | Test cryptographic interoperability     | OpenSSL, Rust  |
| 20  | Evaluate a PQC integration              | ML-KEM, ML-DSA |

## **6.47 Capstone — Enterprise Cryptographic and Key Management Platform**

**Objective:** Design a centralized cryptographic architecture supporting secure applications, microservices, POS devices, IoT systems, and payment infrastructure.

### **Functional requirements**

1. Centralized key inventory.
2. Controlled key generation.
3. Key hierarchy management.
4. Envelope encryption.
5. Certificate issuance.
6. Certificate renewal.
7. Certificate revocation.
8. Mutual TLS.
9. Workload identity.
10. HSM integration.
11. Key rotation.
12. Cryptographic audit logging.
13. Secure backup and recovery.
14. Algorithm migration support.

### **Non-functional requirements**

- High availability.
- Strong key isolation.
- Cryptographic agility.
- Secure failure behavior.
- Low operational exposure.
- Auditability.
- Disaster recovery.
- Scalability.
- Interoperability.
- Regulatory alignment.

### **Reference architecture**

```
                Enterprise Applications
                          |
              +-----------+-----------+
              |                       |
              v                       v
         Rust Services          Python Services
              |                       |
              +-----------+-----------+
                          |
                          v
                Cryptographic Gateway
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
      Encryption       Signatures      Key Agreement
          |               |               |
          +---------------+---------------+
                          |
                          v
                  Key Management Layer
                          |
              +-----------+-----------+
              |                       |
              v                       v
             HSM                  Certificate CA
              |                       |
              v                       v
          Protected Keys         PKI Services
              |
              v
        Audit / Monitoring
              |
              v
        Security Operations
```

### **Capstone deliverables**

- Cryptographic architecture specification.
- Cryptographic algorithm inventory.
- Key hierarchy design.
- PKI architecture.
- Certificate lifecycle policy.
- Key-management policy.
- HSM integration design.
- Secure implementation.
- Test vectors and interoperability results.
- Threat model.
- Disaster recovery procedures.
- Cryptographic migration strategy.
- Compliance control mapping.

## **6.48 Advanced Research Frontiers**

1. Post-quantum cryptographic migration.
2. Hybrid key establishment.
3. Threshold cryptography.
4. Multi-party computation.
5. Homomorphic encryption.
6. Functional encryption.
7. Zero-knowledge proofs.
8. Verifiable computation.
9. Secure enclaves and confidential computing.
10. Hardware-assisted cryptographic acceleration.
11. Side-channel-resistant implementation.
12. Formal verification of cryptographic protocols.
13. Privacy-preserving payment systems.
14. Distributed key management.
15. Cryptographic agility in large organizations.
16. Lightweight cryptography for embedded devices.
17. Quantum-resistant certificate infrastructures.
18. Secure key management for autonomous AI agents.

## **6.49 Knowledge Assessment**

### **Foundations**

1. Explain the objectives of applied cryptography.
2. Differentiate symmetric and asymmetric cryptography.
3. Explain modular arithmetic and its role in public-key cryptography.
4. Describe computational security assumptions.
5. Explain entropy and cryptographically secure random generation.

### **Cryptographic primitives**

6. Explain AES internal transformations.
7. Compare ECB, CBC, CTR, and GCM.
8. Explain nonce requirements.
9. Describe AEAD and associated data.
10. Compare RSA, Diffie–Hellman, and ECC.
11. Explain hash functions and collision resistance.
12. Compare HMAC, CMAC, and digital signatures.
13. Explain HKDF and password-based KDFs.
14. Describe digital signature verification.

### **PKI and key management**

15. Explain the components of a PKI.
16. Describe X.509 certificate validation.
17. Compare CRL and OCSP.
18. Explain certificate transparency.
19. Design a key lifecycle.
20. Explain envelope encryption.
21. Compare HSM, TPM, secure element, and TEE.
22. Explain dual control and split knowledge.

### **Advanced engineering**

23. Explain TLS 1.3 handshake security.
24. Describe mutual TLS in microservices.
25. Explain payment key-management concepts.
26. Analyze nonce reuse risks.
27. Explain cryptographic side channels.
28. Describe cryptographic agility.
29. Compare ML-KEM, ML-DSA, and SLH-DSA.
30. Design a post-quantum migration strategy.
31. Develop a cryptographic architecture for a payment platform.
32. Define a secure cryptographic testing and validation strategy.

## **6.50 Standards, Specifications, and Reference Documentation**

### **Cryptographic standards**

- [FIPS 197 — Advanced Encryption Standard](https://csrc.nist.gov/pubs/fips/197/final?utm_source=chatgpt.com)
- [FIPS 180-4 — Secure Hash Standard](https://csrc.nist.gov/pubs/fips/180-4/upd1/final?utm_source=chatgpt.com)
- [FIPS 202 — SHA-3 Standard](https://csrc.nist.gov/pubs/fips/202/final?utm_source=chatgpt.com)
- [FIPS 140-3 — Security Requirements for Cryptographic Modules](https://csrc.nist.gov/pubs/fips/140-3/final?utm_source=chatgpt.com)
- [NIST SP 800-57 Part 1 — Key Management](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final?utm_source=chatgpt.com)
- [NIST SP 800-131A — Cryptographic Algorithm Transition](https://csrc.nist.gov/pubs/sp/800/131/a/r2/final?utm_source=chatgpt.com)
- [NIST Post-Quantum Cryptography Project](https://csrc.nist.gov/projects/post-quantum-cryptography?utm_source=chatgpt.com)

### **Public-key infrastructure and protocols**

- [RFC 5280 — X.509 PKI Certificate and CRL Profile](https://www.rfc-editor.org/rfc/rfc5280?utm_source=chatgpt.com)
- [RFC 6960 — OCSP](https://www.rfc-editor.org/rfc/rfc6960?utm_source=chatgpt.com)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446?utm_source=chatgpt.com)
- [RFC 5869 — HKDF](https://www.rfc-editor.org/rfc/rfc5869?utm_source=chatgpt.com)
- [RFC 7748 — Elliptic Curves for Security](https://www.rfc-editor.org/rfc/rfc7748?utm_source=chatgpt.com)
- [RFC 8032 — EdDSA](https://www.rfc-editor.org/rfc/rfc8032?utm_source=chatgpt.com)
- [RFC 9180 — HPKE](https://www.rfc-editor.org/rfc/rfc9180?utm_source=chatgpt.com)

### **Post-quantum cryptography**

- [FIPS 203 — ML-KEM](https://csrc.nist.gov/pubs/fips/203/final?utm_source=chatgpt.com)
- [FIPS 204 — ML-DSA](https://csrc.nist.gov/pubs/fips/204/final?utm_source=chatgpt.com)
- [FIPS 205 — SLH-DSA](https://csrc.nist.gov/pubs/fips/205/final?utm_source=chatgpt.com)

### **Implementation and testing**

- [Python Cryptography Documentation](https://cryptography.io/en/latest/?utm_source=chatgpt.com)
- [Rustls Documentation](https://docs.rs/rustls/latest/rustls/?utm_source=chatgpt.com)
- [RustCrypto Projects](https://github.com/RustCrypto?utm_source=chatgpt.com)
- [Project Wycheproof](https://github.com/C2SP/wycheproof?utm_source=chatgpt.com)
- [OpenSSL Documentation](https://www.openssl.org/docs/?utm_source=chatgpt.com)
- [PKCS#11 Standardization](https://www.oasis-open.org/committees/pkcs11/?utm_source=chatgpt.com)

### **Payment security**

- [PCI Security Standards Council](https://www.pcisecuritystandards.org/?utm_source=chatgpt.com)
- [Accredited Standards Committee X9](https://www.x9.org/?utm_source=chatgpt.com)
- [EMVCo](https://www.emvco.com/?utm_source=chatgpt.com)

# **Chapter 06 — Completion and Progress**

**Volume V — Cybersecurity and Offensive/Defensive Security Engineering**

# **6 / 24**

Chapter completed

# **25%**

**Completed chapters**

1. Foundations, Philosophy, and Intellectual Principles of Cybersecurity Engineering
2. History, Evolution, and Landscape of Cybersecurity
3. Security Principles, Models, and Architectural Frameworks
4. Threat Modeling, Attack Surfaces, Risk, and Security Assessment
5. Identity, Authentication, Authorization, and Access Management
6. Applied Cryptography, PKI, and Key Management

**Next — Chapter 07: Network Security and Secure Communication Engineering**