# **Volume V — Cybersecurity and Offensive/Defensive Security Engineering**

# **Chapter 05 — Identity, Authentication, Authorization, and Access Management**



Chapter 05 of 24

Advanced Engineering Reference



## **5.1 Foundations of Identity and Access Management**

Identity and Access Management (IAM) is the discipline of establishing, maintaining, verifying, and governing digital identities and their access to organizational resources.

IAM answers four fundamental questions:

1. **Identification:** Who or what is requesting access?
2. **Authentication:** Can the requester prove its identity?
3. **Authorization:** What is the authenticated identity permitted to do?
4. **Accountability:** Can the resulting activity be reliably attributed and audited?

IAM is not limited to human users. Modern systems must manage identities for:

- Employees and administrators.
- Customers and merchants.
- Applications and microservices.
- Devices and embedded systems.
- Containers and workloads.
- APIs and automated agents.
- Cryptographic services.
- External organizations and federated partners.

### **IAM architecture**

```
             Identity Sources
                    |
                    v
          Identity Lifecycle Management
                    |
                    v
             Authentication
                    |
                    v
             Identity Context
                    |
                    v
              Authorization
                    |
                    v
             Policy Enforcement
                    |
                    v
              Protected Resource
                    |
                    v
          Audit and Access Governance
```

IAM combines identity repositories, authentication systems, policy engines, enforcement points, credential management, and governance processes.

## **5.2 Identity Fundamentals**

An identity is a representation of an entity within a digital system.

### **Identity categories**

| Identity       | Examples                                                      |
| -------------- | ------------------------------------------------------------- |
| Human          | Employee, customer, administrator                             |
| Organizational | Merchant, bank, financial institution                         |
| Application    | Payment service, API client                                   |
| Workload       | Container, Kubernetes service account                         |
| Device         | POS terminal, IoT sensor                                      |
| Machine        | Automated process, scheduled job                              |
| Federated      | External organization's authenticated user                    |
| AI agent       | Autonomous software agent operating under delegated authority |

### **Identity attributes**

An identity may contain:

- Unique identifier.
- Display name.
- Email or username.
- Organizational affiliation.
- Department.
- Role.
- Permissions.
- Authentication methods.
- Credential status.
- Device association.
- Security classification.
- Account lifecycle state.

Identity attributes must have defined ownership, validation rules, and update procedures.

### **Identity versus account**

An identity represents an entity, while an account is a system-specific representation through which that entity interacts with a particular service.

One identity may have multiple accounts across different applications.

### **Identity lifecycle**

```
       Identity Creation
              |
         Verification
              |
          Provisioning
              |
         Authentication
              |
          Authorization
              |
       Periodic Review
              |
       Modification
              |
       Deprovisioning
              |
       Secure Archival
```

Identity lifecycle management must prevent orphaned accounts, excessive privileges, duplicate identities, and access that survives termination or role changes.

## **5.3 Identification and Identity Proofing**

Identification establishes the claimed identity associated with an access request.

Identity proofing establishes confidence that a claimed identity corresponds to a real person or organization.

### **Identity proofing stages**

1. Identity resolution.
2. Evidence collection.
3. Evidence validation.
4. Identity verification.
5. Enrollment.
6. Credential issuance.
7. Ongoing identity maintenance.

### **Identity evidence**

Examples include:

- Government-issued identity documents.
- Organizational records.
- Verified communication channels.
- Existing trusted credentials.
- Cryptographic certificates.
- Device enrollment records.

Identity proofing requirements depend on the application's risk and regulatory context.

For financial services, identity verification may also be governed by KYC, AML, customer due diligence, and applicable jurisdictional requirements.

## **5.4 Authentication Fundamentals**

Authentication verifies that a user, device, application, or service controls the credentials associated with a claimed identity.

### **Authentication factor categories**

| Factor           | Description                | Examples                            |
| ---------------- | -------------------------- | ----------------------------------- |
| Knowledge        | Something known            | Password, PIN                       |
| Possession       | Something controlled       | Hardware security key, smart card   |
| Inherence        | Something inherent         | Fingerprint, facial characteristics |
| Location/context | Contextual evidence        | Network or location signal          |
| Behavior         | Behavioral characteristics | Typing or interaction patterns      |

Location and behavioral signals are generally contextual risk signals, not substitutes for independent authentication factors.

### **Single-factor authentication**

A single authentication factor is used to establish identity.

Examples:

- Password-only login.
- PIN-only access.
- Certificate-only client authentication.

### **Multi-factor authentication**

MFA requires multiple independent authentication factors.

For example:

```
              User Login
                  |
              Password
                  |
            Security Check
                  |
          Hardware Security Key
                  |
            Authentication
                  |
             Access Granted
```

Two passwords do not constitute two independent authentication factors.

## **5.5 Password-Based Authentication Engineering**

Passwords remain widely used but introduce significant security and operational challenges.

### **Password security properties**

A secure password system should provide:

- Secure password enrollment.
- Password hashing.
- Resistance to offline guessing.
- Rate limiting.
- Credential-stuffing protection.
- Secure recovery.
- Breach detection.
- Session invalidation after credential compromise.

### **Password storage**

Passwords should not be stored as plaintext or encrypted using a reversible application-level scheme.

Use dedicated password-hashing algorithms such as:

- Argon2id.
- bcrypt.
- scrypt.
- PBKDF2 where required by compatibility or policy.

Argon2id is designed to impose computational and memory costs on password guessing.

A password record should include algorithm parameters and a unique salt.

Conceptually:

\\[ H = \operatorname{PasswordHash}(P,S,C) \\]

Where:

- \\(P\\) = password.
- \\(S\\) = unique salt.
- \\(C\\) = algorithm configuration.
- \\(H\\) = stored password hash.

The salt is not secret. It prevents identical passwords from producing identical stored hashes and frustrates precomputed attacks.

### **Password storage example in Rust**

Illustrative example using the `argon2` crate:

```
use argon2::{
    password_hash::{
        rand_core::OsRng,
        PasswordHash,
        PasswordHasher,
        PasswordVerifier,
        SaltString,
    },
    Argon2,
};

fn hash_password(password: &str) -> Result<String, Box<dyn std::error::Error>> {
    let salt = SaltString::generate(&mut OsRng);

    let argon2 = Argon2::default();

    let hash = argon2
        .hash_password(password.as_bytes(), &salt)?
        .to_string();

    Ok(hash)
}

fn verify_password(
    password: &str,
    stored_hash: &str,
) -> Result<bool, Box<dyn std::error::Error>> {
    let parsed = PasswordHash::new(stored_hash)?;

    Ok(Argon2::default()
        .verify_password(password.as_bytes(), &parsed)
        .is_ok())
}
```

Production implementation must also consider:

- Dependency maintenance.
- Algorithm parameter benchmarking.
- Uniform authentication failure responses.
- Rate limiting.
- Secure password reset.
- Session revocation.
- Monitoring of suspicious authentication patterns.

Password hashes must never be logged.

## **5.6 Password Attacks and Defensive Engineering**

Common password-related threats include:

| Threat              | Description                                | Defense                               |
| ------------------- | ------------------------------------------ | ------------------------------------- |
| Brute force         | Repeated password guessing                 | Rate limiting                         |
| Dictionary attacks  | Guessing common passwords                  | Blocklists and strong password policy |
| Credential stuffing | Reusing leaked credentials                 | MFA and breached-password detection   |
| Password spraying   | Trying common passwords across accounts    | Detection and throttling              |
| Phishing            | Deceiving users into revealing credentials | Phishing-resistant MFA                |
| Offline cracking    | Guessing passwords from stolen hashes      | Strong password hashing               |
| Session theft       | Reusing stolen authentication sessions     | Secure session handling               |

### **Authentication throttling**

Rate limiting can be applied by:

- Account.
- Source network.
- Device.
- Session.
- Risk score.
- Authentication endpoint.

Avoid permanent account lockouts that allow attackers to deny legitimate users access.

## **5.7 Passwordless Authentication**

Passwordless authentication eliminates traditional passwords from the authentication process.

Methods include:

- Passkeys.
- FIDO2 security keys.
- WebAuthn.
- Platform authenticators.
- Smart cards.
- Certificate-based authentication.

### **FIDO2 and WebAuthn**

FIDO2 combines:

- WebAuthn: Browser-to-authenticator interaction.
- CTAP: Communication between a client and an authenticator.

Authentication uses public-key cryptography.

### **Registration**

```
          User / Browser
                |
                v
        Relying Party Server
                |
       Registration Challenge
                |
                v
           Authenticator
                |
       Generate Key Pair
                |
          Private Key
          Public Key
                |
                v
        Public Key Registration
                |
                v
          Identity Binding
```

The authenticator retains control of the private key, while the relying party stores the corresponding public key and credential metadata.

### **Authentication**

```
          User Login
               |
               v
      Server Creates Challenge
               |
               v
          Authenticator
               |
       Verify User Presence/
       User Verification
               |
       Sign Challenge
               |
               v
        Server Verifies Signature
               |
               v
         Authentication Success
```

### **Passkeys**

Passkeys use public-key credentials and can be:

- Device-bound.
- Synchronized across supported devices.

They can provide strong phishing resistance when correctly implemented and bound to the relying party's legitimate origin.

Important concepts:

- Credential ID.
- Public key.
- Relying party ID.
- Challenge.
- Authenticator data.
- Client data.
- User presence.
- User verification.
- Signature counter or related authenticator signals.

## **5.8 Biometric Authentication**

Biometric authentication uses measurable human characteristics to support identity verification.

### **Physiological biometrics**

- Fingerprints.
- Facial characteristics.
- Iris patterns.
- Retina patterns.
- Hand geometry.

### **Behavioral biometrics**

- Typing patterns.
- Gait.
- Voice characteristics.
- Interaction patterns.

### **Biometric processing**

```
       Biometric Sensor
              |
              v
         Data Capture
              |
              v
       Feature Extraction
              |
              v
        Template Creation
              |
              v
       Secure Template Storage
              |
              v
        Comparison Process
              |
              v
         Match Decision
```

### **Important biometric metrics**

**False Acceptance Rate (FAR)**

The rate at which unauthorized samples are incorrectly accepted.

**False Rejection Rate (FRR)**

The rate at which legitimate samples are incorrectly rejected.

**Equal Error Rate (EER)**

The operating point where FAR and FRR are equal.

Biometric systems require additional protections because biometric characteristics cannot be changed as easily as passwords.

Important safeguards:

- Liveness detection.
- Secure template storage.
- Presentation attack detection.
- Sensor integrity.
- Template encryption.
- Privacy controls.
- Alternative authentication methods.

Biometrics should not be treated as a universally reliable standalone security mechanism.

## **5.9 Certificate-Based Authentication**

Certificate-based authentication uses digital certificates to bind public keys to identities.

It is particularly important for:

- Service-to-service communication.
- Device authentication.
- Enterprise authentication.
- Mutual TLS.
- Embedded systems.
- Payment terminals.

### **Certificate authentication flow**

```
          Client
             |
       Client Certificate
             |
             v
          Server
             |
      Validate Certificate
             |
       +-----+------+
       |            |
       v            v
   Valid Chain   Invalid Chain
       |            |
       v            v
  Check Identity   Reject
       |
       v
  Check Validity
       |
       v
  Authenticate Client
```

Certificate validation includes:

- Trust-chain verification.
- Signature verification.
- Validity period.
- Extended key usage.
- Key usage.
- Subject Alternative Name.
- Revocation status where required.
- Name and identity matching.

Possession of a valid certificate is not automatically equivalent to authorization.

## **5.10 Authentication Protocols**

Authentication protocols define how identities establish trust across systems.

| Protocol                  | Primary purpose                              |
| ------------------------- | -------------------------------------------- |
| Kerberos                  | Network authentication using tickets         |
| LDAP                      | Directory access protocol                    |
| RADIUS                    | Centralized network authentication           |
| TACACS+                   | Network device administration                |
| SAML 2.0                  | Federated identity assertions                |
| OAuth 2.0                 | Delegated authorization                      |
| OpenID Connect            | Authentication and identity layer            |
| FIDO2/WebAuthn            | Public-key-based user authentication         |
| EAP                       | Extensible network authentication framework  |
| EAP-TLS                   | Certificate-based network authentication     |
| TLS client authentication | Service or client certificate authentication |

A critical distinction: OAuth 2.0 is an authorization framework. OpenID Connect adds an authentication and identity layer.

## **5.11 Authorization Fundamentals**

Authorization determines which operations an authenticated identity may perform on a resource.

Authentication answers:

> Who are you?

Authorization answers:

> What are you allowed to do?

### **Authorization components**

- Subject: Identity requesting access.
- Object: Protected resource.
- Action: Requested operation.
- Environment: Context surrounding the request.
- Policy: Rules determining whether access is allowed.

A generalized authorization decision:

\\[ Decision = Policy(Subject,Object,Action,Context) \\]

### **Authorization lifecycle**

```
        Access Request
              |
              v
        Authenticate Subject
              |
              v
        Collect Context
              |
              v
        Evaluate Policy
              |
         +----+----+
         |         |
       Permit     Deny
         |         |
         v         v
     Enforcement  Audit
         |
         v
     Audit Event
```

## **5.12 Discretionary Access Control**

Discretionary Access Control (DAC) allows resource owners or authorized administrators to control access.

Example: Linux file ownership and permission management.

```
chmod 640 report.txt
chown appuser:finance report.txt
```

Permission interpretation:

- Owner: Read and write.
- Group: Read.
- Others: No access.

DAC is flexible but can become difficult to govern across large organizations.

## **5.13 Mandatory Access Control**

Mandatory Access Control (MAC) enforces centrally defined security policies that users cannot freely override.

Examples:

- SELinux.
- AppArmor.
- Security label-based environments.
- Classification-based access systems.

MAC is particularly valuable where information-flow restrictions and strong isolation are required.

## **5.14 Role-Based Access Control**

RBAC assigns permissions to roles, then assigns users or other subjects to those roles.

```
           Users
             |
             v
           Roles
             |
             v
         Permissions
             |
             v
          Resources
```

Example:

| Role                   | Permissions                            |
| ---------------------- | -------------------------------------- |
| Customer               | View own account                       |
| Merchant               | View own transactions                  |
| Support                | Access approved support functions      |
| Operator               | Process authorized operational actions |
| Security Administrator | Manage security policies               |
| Auditor                | Read approved audit records            |

### **RBAC concepts**

- User-role assignment.
- Permission-role assignment.
- Role hierarchy.
- Static separation of duties.
- Dynamic separation of duties.
- Role activation.
- Session constraints.

### **RBAC limitations**

- Role explosion.
- Excessive role complexity.
- Difficulty expressing contextual policies.
- Stale role assignments.
- Poor modeling of dynamic relationships.

## **5.15 Attribute-Based Access Control**

ABAC evaluates access decisions using subject, object, action, and environmental attributes.

Example policy:

```
Permit access when:

subject.department == "finance"

AND subject.status == "active"

AND resource.classification == "internal"

AND action == "read"

AND environment.mfa_verified == true
```

ABAC is useful for complex organizations where access depends on context rather than static roles alone.

### **ABAC architecture**

```
            Access Request
                  |
                  v
          Policy Enforcement Point
                  |
                  v
          Policy Decision Point
                  |
            +-----+-----+
            |           |
            v           v
       Policy Engine  Attribute Sources
            |
            v
        Permit / Deny
```

Important components:

- PEP: Policy Enforcement Point.
- PDP: Policy Decision Point.
- PAP: Policy Administration Point.
- PIP: Policy Information Point.

## **5.16 Relationship-Based Access Control**

Relationship-Based Access Control (ReBAC) makes authorization decisions based on relationships between entities.

Example:

```
Organization
    |
    +---- owns ---- Merchant
                      |
                      +---- owns ---- Terminal
                      |
                      +---- manages - Transaction
```

A merchant administrator should access only the terminals and transactions associated with the merchant organization they manage.

ReBAC is valuable for:

- Multi-tenant SaaS.
- Enterprise collaboration.
- Organizational hierarchies.
- Banking relationships.
- Resource ownership.
- Delegated administration.

Systems such as OpenFGA and Google's Zanzibar-inspired authorization approaches support relationship-based access models.

## **5.17 Policy-Based Access Control**

Policy-Based Access Control uses centrally managed policies to determine access.

Policies may combine:

- Roles.
- Attributes.
- Relationships.
- Context.
- Risk scores.
- Organizational constraints.

Policy-based systems provide a unified approach to complex authorization decisions.

Examples of policy languages and engines include:

- Open Policy Agent (OPA).
- Rego.
- Cedar.
- XACML.

### **OPA architecture**

```
         Application
              |
              v
       Authorization Request
              |
              v
       Open Policy Agent
              |
       +------+------+
       |             |
       v             v
    Policy       Input Context
       |             |
       +------+------+
              |
              v
       Policy Evaluation
              |
              v
         Decision
```

## **5.18 Authorization Vulnerabilities**

Authorization defects are among the most consequential application security problems.

### **Common weaknesses**

- Broken Object Level Authorization (BOLA).
- Broken Function Level Authorization (BFLA).
- Insecure Direct Object Reference (IDOR).
- Privilege escalation.
- Missing tenant isolation.
- Excessive permissions.
- Inconsistent authorization checks.
- Authorization bypass through alternate endpoints.
- Time-of-check/time-of-use vulnerabilities.

### **Example: Tenant isolation**

A request:

```
GET /api/v1/merchants/merchant-123/transactions
```

The application must verify that the authenticated identity has permission to access `merchant-123`.

It must not rely on the fact that the user supplied a syntactically valid merchant identifier.

### **Secure authorization example in Rust**

```
struct Principal {
    user_id: String,
    merchant_id: String,
    active: bool,
}

struct Transaction {
    id: String,
    merchant_id: String,
}

fn can_read_transaction(
    principal: &Principal,
    transaction: &Transaction,
) -> bool {
    principal.active
        && principal.merchant_id == transaction.merchant_id
}
```

This illustrates ownership enforcement. A production system must also enforce permissions at the service or data-access boundary and validate all relevant contextual conditions.

## **5.19 Identity Federation**

Identity federation allows identities authenticated by one trusted organization or identity provider to access resources in another organization.

### **Federation architecture**

```
       User
        |
        v
   Identity Provider
        |
   Signed Assertion
        |
        v
   Service Provider
        |
   Validate Assertion
        |
        v
   Map External Identity
        |
        v
   Apply Local Authorization
```

### **Federation concepts**

- Identity Provider (IdP).
- Service Provider (SP).
- Relying Party (RP).
- Federation trust.
- Claims.
- Assertions.
- Metadata.
- Signing keys.
- Audience restrictions.
- Issuer validation.

Federation reduces credential duplication but introduces trust dependencies that must be managed carefully.

## **5.20 Single Sign-On**

Single Sign-On (SSO) enables users to authenticate through a central identity provider and access multiple applications without independently authenticating to each application.

Benefits:

- Centralized authentication.
- Consistent MFA.
- Reduced password reuse.
- Centralized access lifecycle.
- Simplified identity governance.

Risks:

- Central identity provider compromise.
- Session theft.
- Federation misconfiguration.
- Excessive trust between applications.
- Inadequate session termination.

SSO must be supported by strong identity-provider protection and application-level authorization.

## **5.21 OAuth 2.0 — Advanced Authorization Architecture**

OAuth 2.0 allows a client to obtain delegated access to protected resources.

### **Main participants**

| Participant          | Responsibility            |
| -------------------- | ------------------------- |
| Resource Owner       | Owns protected resource   |
| Client               | Requests access           |
| Authorization Server | Issues access tokens      |
| Resource Server      | Hosts protected resources |

### **Authorization Code Flow with PKCE**

This is the recommended pattern for public clients such as browser-based applications and native mobile applications.

```
       User / Client
             |
             v
      Authorization Request
      + PKCE Challenge
             |
             v
      Authorization Server
             |
        User Authentication
             |
        User Consent
             |
             v
      Authorization Code
             |
             v
      Client Application
             |
       Code + PKCE Verifier
             |
             v
      Token Endpoint
             |
             v
       Access Token
             |
             v
       Resource Server
```

PKCE prevents an intercepted authorization code from being exchanged without the corresponding verifier.

### **Important OAuth concepts**

- Authorization Code.
- PKCE.
- Redirect URI validation.
- Client authentication.
- Access token.
- Refresh token.
- Scope.
- Audience.
- State parameter.
- Nonce in OpenID Connect.
- Token expiration.
- Token revocation.

### **OAuth security requirements**

- Exact redirect URI validation.
- HTTPS for security-sensitive endpoints.
- State validation against request forgery.
- PKCE for public clients.
- Restricted token audiences.
- Minimal scopes.
- Refresh-token rotation or sender-constrained refresh tokens where appropriate.
- Secure token storage.
- Avoiding access tokens in URLs.

## **5.22 OpenID Connect**

OpenID Connect (OIDC) adds an authentication layer to OAuth 2.0.

It introduces the ID token, which communicates authentication-related claims.

### **ID token contents**

Common claims include:

- `iss`: Issuer.
- `sub`: Subject.
- `aud`: Audience.
- `exp`: Expiration.
- `iat`: Issued-at time.
- `nonce`: Request binding value, when applicable.
- `auth_time`: Authentication time, when provided.

ID tokens must be validated for signature, issuer, audience, expiration, and relevant request-binding properties.

An ID token is not a general-purpose API access token.

## **5.23 JSON Web Tokens**

JSON Web Token (JWT) is a compact representation of claims.

JWT commonly uses JWS for integrity protection and may use JWE for encryption.

### **JWT structure**

```
HEADER.PAYLOAD.SIGNATURE
```

Example conceptual claims:

```
{
  "iss": "https://identity.example.com",
  "sub": "user-123",
  "aud": "payment-api",
  "exp": 1800000000,
  "iat": 1799996400,
  "scope": "transactions:read"
}
```

### **JWT security concerns**

- Algorithm confusion.
- Unsafely accepting unsigned tokens.
- Incorrect issuer validation.
- Incorrect audience validation.
- Weak signing keys.
- Excessive token lifetime.
- Sensitive information in readable claims.
- Inadequate key rotation.
- Trusting unverified headers.
- Incorrect revocation assumptions.

JWT payloads in ordinary JWS tokens are encoded, not encrypted.

### **Token validation requirements**

1. Verify the signature.
2. Restrict permitted algorithms.
3. Validate issuer.
4. Validate audience.
5. Validate expiration and not-before claims.
6. Validate token type and intended use.
7. Validate scopes and permissions.
8. Handle key rotation.
9. Apply revocation or session-control strategies where required.

## **5.24 Session Management Engineering**

A session represents an authenticated interaction between a client and a service.

Session security is essential because a stolen session credential can allow an attacker to impersonate a legitimate user.

### **Session lifecycle**

```
       Authentication
             |
             v
        Session Creation
             |
             v
        Secure Storage
             |
             v
        Session Validation
             |
             v
       Activity / Renewal
             |
        +----+----+
        |         |
        v         v
      Expire    Logout
        |         |
        +----+----+
             |
             v
       Session Invalidation
```

### **Secure session properties**

- High-entropy identifiers.
- Secure transport.
- Appropriate expiration.
- Idle timeout.
- Absolute lifetime.
- Session rotation after authentication.
- Secure logout.
- Revocation capability.
- Concurrent-session controls where appropriate.

### **Browser cookie protections**

```
Set-Cookie: session=opaque-value;
            Secure;
            HttpOnly;
            SameSite=Lax;
            Path=/
```

Important cookie attributes:

- `Secure`: Transmit over HTTPS.
- `HttpOnly`: Prevent JavaScript access.
- `SameSite`: Restrict cross-site cookie behavior.
- `Path` and `Domain`: Define cookie scope.

Session identifiers should not contain sensitive personal or authorization information.

## **5.25 Privileged Access Management**

Privileged Access Management (PAM) controls accounts and sessions with elevated permissions.

Examples:

- Root accounts.
- Domain administrators.
- Database administrators.
- HSM administrators.
- Cloud administrators.
- CI/CD deployment identities.

### **PAM capabilities**

- Privileged credential vaulting.
- Just-in-time access.
- Just-enough administration.
- Session recording.
- Approval workflows.
- Credential rotation.
- Privileged activity monitoring.
- Emergency access management.

### **Just-in-time access**

Instead of permanent administrative privileges, access is granted temporarily after policy evaluation.

```
       Access Request
             |
             v
       Identity Verification
             |
             v
       Business Justification
             |
             v
       Approval / Policy Check
             |
             v
       Temporary Privilege
             |
             v
       Monitored Activity
             |
             v
       Automatic Revocation
```

## **5.26 Secrets Management**

Secrets are sensitive values used to authenticate systems or protect data.

Examples:

- API keys.
- Database passwords.
- TLS private keys.
- Signing keys.
- Encryption keys.
- Access tokens.
- Device credentials.

### **Secrets-management requirements**

- Centralized storage.
- Access control.
- Encryption at rest and in transit.
- Rotation.
- Versioning.
- Auditability.
- Revocation.
- Secure delivery.
- No hardcoded secrets.
- No secrets in source repositories or logs.

### **Secret-management platforms**

- HashiCorp Vault.
- AWS Secrets Manager.
- AWS Systems Manager Parameter Store.
- Azure Key Vault.
- Google Cloud Secret Manager.
- Kubernetes Secrets with appropriate encryption and access controls.

Kubernetes Secrets are not automatically secure merely because they are represented as Secret resources. Encryption at rest, RBAC, workload isolation, and safe delivery are essential.

## **5.27 Machine Identity and Workload Identity**

Modern distributed architectures require identities for non-human entities.

Examples:

- Rust microservices.
- Python workers.
- Kubernetes workloads.
- CI/CD runners.
- Cloud functions.
- IoT devices.
- Payment terminals.

### **Machine identity requirements**

- Unique identity.
- Cryptographic proof of possession.
- Controlled enrollment.
- Credential rotation.
- Revocation.
- Authorization scope.
- Lifecycle management.
- Auditability.

### **SPIFFE and SPIRE**

SPIFFE defines a framework for secure workload identity.

SPIRE is an implementation that can issue and manage workload identities.

A SPIFFE ID has a URI-style identity representation.

Example:

```
spiffe://example.org/payment/transaction-service
```

Workload identities can be used to establish mutual TLS between services.

### **Workload identity architecture**

```
       Payment Service
              |
              v
         SPIRE Agent
              |
              v
        SPIRE Server
              |
       Identity Attestation
              |
              v
        Workload Identity
              |
              v
          mTLS Identity
              |
              v
       Authorized Service
```

## **5.28 Device Identity and IoT Authentication**

IoT systems require secure identification and authentication of devices throughout their operational lifecycle.

### **Device identity approaches**

- X.509 device certificates.
- Hardware-backed keys.
- Secure elements.
- TPM-based identities.
- Manufacturer-provisioned credentials.
- Device-specific symmetric keys.
- Secure enrollment protocols.

### **Device enrollment lifecycle**

```
        Device Manufacturing
                |
                v
        Initial Credential
           Provisioning
                |
                v
          Device Enrollment
                |
                v
          Identity Validation
                |
                v
          Operational Access
                |
                v
         Credential Rotation
                |
                v
          Revocation / Retirement
```

Device credentials must be unique where required and protected against extraction, duplication, and unauthorized reuse.

## **5.29 Identity and Access Management in Payment Systems**

Payment environments require strict identity separation and access governance.

### **Example payment-system identities**

| Identity               | Typical access                             |
| ---------------------- | ------------------------------------------ |
| POS terminal           | Submit authenticated transaction requests  |
| TMS                    | Manage approved terminal configuration     |
| Payment service        | Process authorized transaction operations  |
| Payment switch         | Route transactions                         |
| HSM service            | Invoke permitted cryptographic operations  |
| Merchant administrator | Manage authorized merchant resources       |
| Operations engineer    | Perform approved operational tasks         |
| Security administrator | Manage security controls                   |
| Auditor                | Access approved evidence and audit records |

### **Critical engineering requirements**

1. Every terminal should have a verifiable device identity.
2. Terminal enrollment must be controlled.
3. Device credentials must be protected and revocable.
4. Merchant identities must be tenant-isolated.
5. TMS administrative privileges must be restricted.
6. HSM operations must use controlled identities and permissions.
7. Key-management roles must be separated.
8. Service-to-service communication should use authenticated channels.
9. Administrative access should be monitored.
10. Access reviews must cover human and machine identities.

### **Payment-system identity architecture**

```
                   Identity Governance
                          |
             +------------+------------+
             |                         |
             v                         v
       Human Identities          Machine Identities
             |                         |
       Enterprise IdP             Device PKI
             |                         |
       MFA / SSO                  Device Certificates
             |                         |
             v                         v
      Administrative IAM         POS / TMS Identity
             |                         |
             +------------+------------+
                          |
                          v
                 Authorization Layer
                          |
             +------------+------------+
             |            |            |
             v            v            v
         Payment API   Payment      HSM Access
                       Switch
             |
             v
        Audit / SIEM
```

## **5.30 Separation of Duties and Dual Control**

Separation of Duties (SoD) divides sensitive responsibilities among different individuals or roles.

Dual control requires multiple authorized individuals to participate in specific sensitive operations.

Examples:

- Cryptographic key ceremonies.
- Key-component handling.
- Production security-policy changes.
- Privileged account recovery.
- High-risk administrative approvals.

### **Example responsibility separation**

| Responsibility             | Role A              | Role B                   |
| -------------------------- | ------------------- | ------------------------ |
| Initiate key operation     | Yes                 | No                       |
| Approve key operation      | No                  | Yes                      |
| Review audit evidence      | Independent auditor | Yes                      |
| Execute approved operation | Authorized operator | Controlled participation |

The exact controls depend on the applicable payment-security standards and key-management procedures.

## **5.31 Zero Trust Identity Architecture**

Zero Trust assumes that network location alone does not establish trust.

Access decisions should consider identity, device posture, resource sensitivity, policy, and context.

### **Core principles**

- Verify explicitly.
- Use least privilege.
- Assume breach.
- Continuously evaluate access.
- Authenticate workloads and devices.
- Protect resources independently of network location.

### **Zero Trust access flow**

```
          Access Request
                 |
                 v
        Identity Verification
                 |
                 v
        Device / Workload Check
                 |
                 v
          Context Evaluation
                 |
                 v
          Policy Decision
                 |
          +------+------+
          |             |
          v             v
        Permit         Deny
          |
          v
       Enforce Access
          |
          v
     Monitor Continuously
```

## **5.32 Identity Governance and Administration**

Identity Governance and Administration (IGA) ensures identities and access rights remain appropriate throughout their lifecycle.

### **Major capabilities**

- Joiner, mover, leaver workflows.
- Access requests.
- Approval management.
- Periodic access certification.
- Role engineering.
- Segregation-of-duties analysis.
- Orphan-account detection.
- Privileged-access reviews.
- Compliance evidence.

### **Joiner–Mover–Leaver model**

| Event  | Required action                            |
| ------ | ------------------------------------------ |
| Joiner | Create identity and assign approved access |
| Mover  | Reassess and modify permissions            |
| Leaver | Revoke access and associated credentials   |

Access removal must include tokens, sessions, API keys, certificates, cloud roles, and third-party access where applicable.

## **5.33 Authentication and Authorization Monitoring**

IAM systems should produce meaningful security events.

Examples:

- Authentication success and failure.
- MFA enrollment and removal.
- Password reset.
- Account lockout.
- Privilege escalation.
- Role assignment.
- Policy modification.
- Token issuance.
- Token revocation.
- Certificate enrollment.
- Device enrollment.
- Administrative session activity.

### **Security metrics**

| Metric                         | Purpose                          |
| ------------------------------ | -------------------------------- |
| MFA coverage                   | Measure MFA adoption             |
| Dormant account count          | Identify inactive identities     |
| Privileged account count       | Measure elevated-access exposure |
| Access review completion       | Assess governance effectiveness  |
| Orphan account count           | Detect lifecycle failures        |
| Authentication failure rate    | Identify suspicious patterns     |
| Credential rotation compliance | Assess credential hygiene        |
| Revocation latency             | Measure removal effectiveness    |

Logs must avoid recording passwords, private keys, complete access tokens, or unnecessary sensitive identity data.

## **5.34 Advanced Identity Security Threats**

### **Identity-related attack categories**

1. Credential theft.
2. Phishing and adversary-in-the-middle attacks.
3. Session hijacking.
4. Token theft and replay.
5. Federation misconfiguration.
6. OAuth consent abuse.
7. Privilege escalation.
8. Kerberos abuse.
9. Service-account compromise.
10. Certificate misuse.
11. Identity-provider compromise.
12. Workload identity impersonation.
13. Supply-chain identity compromise.
14. Insecure account recovery.

### **Defensive architecture priorities**

- Phishing-resistant authentication.
- Strong device and workload identity.
- Privileged-access isolation.
- Secure token validation.
- Continuous authorization.
- Credential rotation and revocation.
- Federation hardening.
- Identity anomaly detection.
- Immutable or tamper-evident audit records.

## **5.35 Advanced Implementation Architecture**

A modern identity platform can be divided into independently governed services.

```
                Identity Platform
                       |
       +---------------+---------------+
       |               |               |
       v               v               v
  Identity Store   Authentication   Federation
       |               |               |
       v               v               v
  Provisioning       MFA / FIDO      OIDC / SAML
       |               |               |
       +---------------+---------------+
                       |
                       v
               Authorization Service
                       |
       +---------------+---------------+
       |               |               |
       v               v               v
      RBAC            ABAC            ReBAC
       |               |               |
       +---------------+---------------+
                       |
                       v
              Policy Enforcement
                       |
                       v
               Protected Services
                       |
                       v
              Audit and Monitoring
```

### **Suggested implementation stack**

| Layer               | Technologies                 |
| ------------------- | ---------------------------- |
| Identity provider   | Keycloak, enterprise IdP     |
| Authentication      | WebAuthn, OIDC, SAML         |
| Authorization       | OPA, Cedar, OpenFGA          |
| Backend services    | Rust, Python, Django         |
| Identity database   | PostgreSQL                   |
| Cache/session state | Redis                        |
| Service identity    | SPIFFE/SPIRE                 |
| Secrets             | Vault, cloud secret managers |
| Infrastructure      | Linux, Docker, Kubernetes    |
| Monitoring          | Prometheus, Grafana, SIEM    |

## **5.36 IAM Testing and Security Validation**

IAM testing should evaluate both positive and negative access conditions.

### **Authentication testing**

- Valid credentials.
- Invalid credentials.
- Expired credentials.
- Revoked credentials.
- MFA enforcement.
- Password recovery.
- Session expiration.
- Concurrent sessions.

### **Authorization testing**

- Access to owned resources.
- Access to another tenant's resources.
- Role boundary enforcement.
- Privilege escalation prevention.
- Function-level authorization.
- Object-level authorization.
- Context-dependent access.
- Revocation after role changes.

### **Federation testing**

- Invalid signatures.
- Incorrect issuer.
- Incorrect audience.
- Expired assertions.
- Redirect URI validation.
- State and nonce validation.
- Signing-key rotation.

### **Device and workload testing**

- Invalid device certificate.
- Expired device identity.
- Revoked device.
- Unauthorized workload.
- Certificate renewal.
- Identity rotation.
- Service impersonation resistance.

Testing must be performed in approved environments using test accounts and controlled credentials.

## **5.37 Practical Laboratory Series**

Progressive implementation laboratories

| Lab | Exercise                                   | Technologies     |
| --- | ------------------------------------------ | ---------------- |
| 01  | Implement secure password hashing          | Rust, Argon2id   |
| 02  | Build an identity repository               | PostgreSQL       |
| 03  | Implement RBAC                             | Rust, Python     |
| 04  | Implement ABAC policies                    | OPA, Rego        |
| 05  | Build relationship-based authorization     | OpenFGA          |
| 06  | Integrate OIDC authentication              | Keycloak         |
| 07  | Implement OAuth Authorization Code + PKCE  | TypeScript       |
| 08  | Validate JWTs correctly                    | Rust             |
| 09  | Implement secure session management        | Django, Redis    |
| 10  | Configure WebAuthn/passkeys                | Browser, IdP     |
| 11  | Implement mutual TLS identities            | Rust, OpenSSL    |
| 12  | Integrate workload identity                | SPIFFE/SPIRE     |
| 13  | Implement privileged access workflows      | Vault            |
| 14  | Build identity lifecycle automation        | Python           |
| 15  | Implement authorization audit logging      | PostgreSQL       |
| 16  | Perform multi-tenant authorization testing | Rust, Python     |
| 17  | Implement device certificate enrollment    | PKI              |
| 18  | Design a payment-platform IAM architecture | Integrated stack |

## **5.38 Capstone — Secure Identity and Access Platform**

**Objective:** Design and implement a secure IAM platform for a distributed fintech payment ecosystem.

### **Functional requirements**

- Human identity registration.
- Administrative authentication.
- MFA support.
- OIDC-based SSO.
- Machine and device identities.
- Role-based authorization.
- Attribute-based authorization.
- Merchant relationship isolation.
- Privileged-access workflows.
- Token lifecycle management.
- Audit logging.
- Credential revocation.

### **Non-functional requirements**

- High availability.
- Strong cryptographic protection.
- Scalable identity resolution.
- Consistent authorization decisions.
- Secure failure behavior.
- Auditable administrative operations.
- Privacy-aware identity storage.
- Resilient credential lifecycle management.

### **Suggested architecture**

```
             Web / Mobile Clients
                     |
                     v
                API Gateway
                     |
              Authentication
                     |
          +----------+----------+
          |                     |
          v                     v
      Identity Provider     Device PKI
          |                     |
          v                     v
       Human IAM            Device IAM
          |                     |
          +----------+----------+
                     |
                     v
              Authorization
                     |
          +----------+----------+
          |          |          |
          v          v          v
         RBAC       ABAC       ReBAC
          |          |          |
          +----------+----------+
                     |
                     v
              Payment Services
                     |
           +---------+---------+
           |                   |
           v                   v
       PostgreSQL          HSM Gateway
           |                   |
           +---------+---------+
                     |
                     v
             Audit / SIEM Layer
```

### **Capstone deliverables**

1. IAM architecture document.
2. Identity data model.
3. Authentication protocol specification.
4. Authorization policy definitions.
5. Role and permission matrix.
6. Threat model.
7. Secure implementation.
8. IAM test suite.
9. Access review workflow.
10. Security monitoring dashboard.
11. Operational runbook.
12. Compliance evidence mapping.

## **5.39 Advanced Research Frontiers**

1. Decentralized identity and verifiable credentials.
2. Self-sovereign identity architectures.
3. Privacy-preserving authentication.
4. Attribute-based cryptographic access control.
5. Zero-knowledge authentication.
6. Continuous and adaptive authentication.
7. Risk-based authorization.
8. Identity security for autonomous AI agents.
9. Non-human identity governance at scale.
10. Cryptographic agility and post-quantum identity.
11. Hardware-backed device identity.
12. Distributed authorization consistency.
13. Fine-grained authorization in microservices.
14. Formal verification of access-control policies.
15. Identity threat detection using behavioral analytics.

## **5.40 Knowledge Assessment**

### **Conceptual**

1. Differentiate identification, authentication, authorization, and accountability.
2. Explain identity proofing and identity lifecycle management.
3. Compare password-based, passwordless, and certificate-based authentication.
4. Explain FIDO2, WebAuthn, and passkeys.
5. Compare DAC, MAC, RBAC, ABAC, ReBAC, and PBAC.
6. Explain identity federation and SSO.
7. Differentiate OAuth 2.0 and OpenID Connect.
8. Explain the purpose and limitations of JWT.
9. Describe privileged access management.
10. Explain Zero Trust identity architecture.

### **Analytical**

11. Design an authorization model for multi-tenant payment processing.
12. Analyze the consequences of compromised machine identities.
13. Explain how incorrect token validation can compromise an API.
14. Evaluate tradeoffs between centralized and distributed authorization.
15. Design a device identity lifecycle for POS terminals.
16. Explain how to implement separation of duties for HSM operations.

### **Practical**

17. Implement Argon2id password hashing in Rust.
18. Configure OIDC authentication.
19. Implement RBAC and ABAC.
20. Build an authorization test suite.
21. Implement certificate-based service authentication.
22. Design a secure identity revocation workflow.

## **5.41 Standards, Specifications, and Reference Documentation**

### **Identity and authentication**

- [NIST SP 800-63-4 — Digital Identity Guidelines](https://pages.nist.gov/800-63-4/?utm_source=chatgpt.com)
- [FIDO Alliance Specifications](https://fidoalliance.org/specifications/?utm_source=chatgpt.com)
- [W3C Web Authentication](https://www.w3.org/TR/webauthn-3/?utm_source=chatgpt.com)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446?utm_source=chatgpt.com)

### **Federation and tokens**

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html?utm_source=chatgpt.com)
- [RFC 6749 — OAuth 2.0](https://www.rfc-editor.org/rfc/rfc6749?utm_source=chatgpt.com)
- [RFC 7636 — PKCE](https://www.rfc-editor.org/rfc/rfc7636?utm_source=chatgpt.com)
- [RFC 7519 — JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519?utm_source=chatgpt.com)
- [RFC 8725 — JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725?utm_source=chatgpt.com)
- [OASIS SAML Specifications](https://www.oasis-open.org/standard/saml/?utm_source=chatgpt.com)

### **Authorization and identity architecture**

- [NIST SP 800-162 — ABAC](https://csrc.nist.gov/pubs/sp/800/162/upd2/final?utm_source=chatgpt.com)
- [NIST SP 800-207 — Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final?utm_source=chatgpt.com)
- [Open Policy Agent Documentation](https://www.openpolicyagent.org/docs/?utm_source=chatgpt.com)
- [OpenFGA Documentation](https://openfga.dev/docs?utm_source=chatgpt.com)
- [Cedar Policy Language](https://www.cedarpolicy.com/?utm_source=chatgpt.com)
- [SPIFFE and SPIRE Documentation](https://spiffe.io/docs/?utm_source=chatgpt.com)

### **Application security**

- [OWASP ASVS](https://owasp.org/www-project-application-security-verification-standard/?utm_source=chatgpt.com)
- [OWASP API Security](https://owasp.org/API-Security/?utm_source=chatgpt.com)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/?utm_source=chatgpt.com)

# **Chapter 05 — Completion and Progress**

**Volume V — Cybersecurity and Offensive/Defensive Security Engineering**

# **5 / 24**

Chapter completed

# **20.83%**

**Completed chapters**

1. Foundations, Philosophy, and Intellectual Principles of Cybersecurity Engineering
2. History, Evolution, and Landscape of Cybersecurity
3. Security Principles, Models, and Architectural Frameworks
4. Threat Modeling, Attack Surfaces, Risk, and Security Assessment
5. Identity, Authentication, Authorization, and Access Management

**Next — Chapter 06: Applied Cryptography, PKI, and Key Management**