

# 20 · FINTECH & PAYMENTS — CONTINUED

## 20.8 Payment Platform Architecture

### Architecture Fundamentals

A payment platform is a collection of coordinated systems responsible for accepting, validating, routing, authorizing, recording, clearing, and settling financial transactions.

A typical architecture:

```text
                 CARDHOLDER
                     |
                     v
              POS / SoftPOS / Web
                     |
                     v
              PAYMENT GATEWAY
                     |
                     v
             ACQUIRING PROCESSOR
                     |
                     v
                PAYMENT SWITCH
                     |
           +---------+---------+
           |                   |
           v                   v
      CARD NETWORK        ALTERNATE RAIL
           |
           v
     ISSUER PROCESSOR
           |
           v
       ISSUER BANK
           |
           v
    AUTHORIZATION DECISION
           |
           v
       RESPONSE PATH
```

Supporting services operate alongside the transaction path:

- Merchant management
- Terminal management
- Card and token management
- Fraud and risk management
- HSM and cryptographic services
- Transaction ledger
- Clearing and settlement
- Reconciliation
- Dispute and chargeback management
- Monitoring and reporting

**Important distinction:** The authorization path is not the same as the settlement path. A transaction can be authorized successfully but fail to clear, settle, or reconcile correctly.

### Logical Architecture Layers

| Layer | Responsibilities |
|---|---|
| Channel | POS, ATM, SoftPOS, mobile, web |
| Acceptance | Terminal integration, card reading, QR, NFC |
| Gateway | API exposure, request validation, authentication |
| Processing | ISO 8583 parsing, transaction normalization |
| Routing | Acquirer, network, issuer, rail selection |
| Decisioning | Authorization, limits, fraud and account checks |
| Cryptography | PIN translation, MAC, key operations, token services |
| Ledger | Financial records and accounting entries |
| Settlement | Clearing files, net positions, fund movement |
| Operations | Reconciliation, disputes, monitoring, reporting |

### Microservices vs Modular Monolith

**Modular monolith:**
- One deployable application.
- Internally separated modules.
- Simpler transactions and deployment.
- Often appropriate for early-stage payment systems.

**Microservices:**
- Independently deployable services.
- Separate scaling and ownership.
- More complex distributed transactions.
- Requires strong observability and reliability engineering.

A possible service decomposition:

```text
                  API GATEWAY
                       |
          +------------+------------+
          |            |            |
          v            v            v
      Merchant      Payment      Terminal
      Service       Service      Management
                       |
            +----------+----------+
            |          |          |
            v          v          v
         Routing    Risk       Crypto
         Service    Service    Service
            |          |          |
            +----------+----------+
                       |
                       v
                  PROCESSING
                       |
              +--------+--------+
              |                 |
              v                 v
            Ledger          Connectors
              |                 |
              v                 v
          Settlement       Networks/Rails
```

**Design principle:** Do not split services merely because business capabilities can be given separate names. Split when independent deployment, scaling, ownership, or security boundaries justify the operational complexity.

**Recall:** *Channels accept; processors interpret; switches route; issuers decide; ledgers record; settlement moves funds.*

---

## 20.9 Merchant Acquiring and Merchant Lifecycle

### Merchant Acquiring

Merchant acquiring enables businesses to accept electronic payments and receive settlement funds.

The acquirer generally manages:

- Merchant onboarding and underwriting.
- Merchant identification and account setup.
- Terminal and channel provisioning.
- Transaction processing.
- Clearing and settlement.
- Chargebacks and disputes.
- Merchant risk monitoring.
- Pricing, fees, and statements.

### Merchant Lifecycle

```text
Merchant Application
        |
        v
Business Verification
        |
        v
KYC / KYB / AML Screening
        |
        v
Risk Assessment
        |
        v
Merchant Approval
        |
        v
Merchant ID Assignment
        |
        v
Terminal / Channel Setup
        |
        v
Transaction Processing
        |
        v
Settlement and Reporting
        |
        v
Ongoing Monitoring
```

**KYC:** Know Your Customer — identity verification of individuals.

**KYB:** Know Your Business — verification of business entities and ownership.

**AML:** Anti-Money Laundering — controls for detecting and preventing illicit financial activity.

**MCC:** Merchant Category Code — identifies the merchant's business category.

**MID:** Merchant Identifier — identifies a merchant within a payment environment.

**TID:** Terminal Identifier — identifies an individual terminal or acceptance device.

### Merchant Risk Classification

Risk assessment can consider:

| Factor | Example |
|---|---|
| Business category | Travel, retail, gaming |
| Geography | Domestic or cross-border |
| Transaction profile | Average amount, volume, frequency |
| Channel | Card-present or e-commerce |
| Chargeback history | Dispute frequency |
| Ownership | Beneficial owners and corporate structure |
| Settlement pattern | Unusual or inconsistent fund flows |

Merchant risk is dynamic. A merchant's classification should be reviewed when transaction patterns, ownership, geography, or business activity change.

### Merchant Fees

A merchant's total payment acceptance cost may contain:

- Interchange fees.
- Network or scheme fees.
- Acquirer processing fees.
- Gateway fees.
- Terminal rental or service fees.
- Cross-border and currency conversion charges.
- Chargeback and other service fees.

**Merchant Discount Rate (MDR):** The fee charged to a merchant for payment acceptance, often expressed as a percentage of transaction value, sometimes with additional fixed charges.

**Recall:** *MID identifies the merchant; TID identifies the terminal; MCC identifies the business category.*

---

## 20.10 POS, Terminal and SoftPOS Engineering

### Terminal Architecture

A payment terminal is a specialized computing device designed to accept payment credentials and communicate securely with payment infrastructure.

Typical terminal architecture:

```text
+---------------------------------------+
|             APPLICATION               |
|                                       |
| Sale | Refund | Void | Settlement     |
+---------------------------------------+
|          PAYMENT FRAMEWORK            |
|                                       |
| Transaction State | UI | Receipts     |
+---------------------------------------+
|          PAYMENT SDK / EMV            |
|                                       |
| EMV | Contactless | PIN | QR          |
+---------------------------------------+
|          SECURITY SERVICES            |
|                                       |
| Secure Storage | Key Operations       |
+---------------------------------------+
|          COMMUNICATION                |
|                                       |
| Ethernet | Wi-Fi | Cellular | TLS     |
+---------------------------------------+
|          OPERATING SYSTEM             |
|                                       |
| Android | Embedded Linux | RTOS       |
+---------------------------------------+
|          HARDWARE                     |
|                                       |
| CPU | Secure Element | NFC | Display  |
| Card Reader | Printer | SAM           |
+---------------------------------------+
```

### Terminal Types

| Type | Characteristics |
|---|---|
| Countertop POS | Fixed installation, often Ethernet |
| Portable POS | Battery-powered, Wi-Fi or cellular |
| Smart POS | Android-based, application ecosystem |
| Traditional POS | Specialized embedded operating system |
| SoftPOS | Smartphone accepting contactless payments |
| PIN Pad | Secure PIN entry peripheral |
| Unattended POS | Kiosk, vending machine, transport terminal |

### Terminal Management System (TMS)

A TMS centrally manages deployed payment terminals.

Typical capabilities:

- Terminal registration and activation.
- Configuration distribution.
- Application and firmware updates.
- Parameter and AID management.
- CAPK management.
- Remote diagnostics.
- Device inventory and status.
- Security policy enforcement.
- Remote Key Injection (RKI), where supported.

**TMS architecture:**

```text
                 TMS SERVER
                     |
          +----------+----------+
          |          |          |
          v          v          v
      Inventory   Software   Parameters
      Management  Updates    Management
          |          |          |
          +----------+----------+
                     |
               Secure Channel
                     |
                     v
                POS TERMINAL
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Payment    EMV Kernel   Security
       App        / Contactless Services
```

A TMS should authenticate devices, verify update integrity, protect configuration confidentiality where necessary, and maintain auditable deployment records.

### EMV Terminal Parameters

Important EMV-related configuration concepts include:

- **AID:** Application Identifier; identifies a payment application.
- **RID:** Registered Application Provider Identifier; identifies the application provider.
- **CAPK:** Certification Authority Public Key; used in applicable offline authentication procedures.
- **TAC:** Terminal Action Code; influences terminal risk-management decisions.
- **IAC:** Issuer Action Code; influences issuer-defined action decisions.
- **CVM:** Cardholder Verification Method.
- **TVR:** Terminal Verification Results.
- **TSI:** Transaction Status Information.

Parameter configuration must be controlled and tested. Incorrect values can cause transaction failures, unexpected CVM behavior, or inconsistent terminal decisions.

### SoftPOS

SoftPOS allows a supported smartphone or tablet to accept contactless payments.

Key engineering concerns:

- NFC reader integration.
- Device and operating-system compatibility.
- Device integrity and attestation.
- Secure PIN entry, where applicable.
- Application and transaction protection.
- Contactless kernel compliance.
- Monitoring and lifecycle management.

SoftPOS is not simply an NFC application. Payment acceptance must satisfy the applicable security, certification, and scheme requirements.

**Recall:** *TMS manages the fleet; the terminal executes acceptance; EMV parameters govern payment application behavior.*

---

## 20.11 Payment Transaction Lifecycle

### Transaction State Machine

A payment must be modeled as a state machine rather than a collection of loosely related status flags.

```text
             INITIATED
                 |
                 v
             VALIDATED
                 |
                 v
             AUTHORIZING
              /      \
             /        \
            v          v
        DECLINED    AUTHORIZED
                       |
                       v
                   CAPTURED
                       |
                       v
                    CLEARED
                       |
                       v
                    SETTLED
                       |
              +--------+--------+
              |                 |
              v                 v
           REFUNDED          DISPUTED
                                |
                                v
                           CHARGEBACK
```

This is a simplified lifecycle. Actual schemes and processors have additional states, including reversals, partial captures, partial refunds, expired authorizations, and representment.

### Important Transaction Operations

| Operation | Purpose |
|---|---|
| Authorization | Requests approval for a transaction |
| Capture | Requests financial completion of an authorized transaction |
| Sale | May combine authorization and capture |
| Void | Cancels an eligible transaction before completion or clearing |
| Reversal | Attempts to undo or release the financial effect of a prior request |
| Refund | Returns funds for a previously completed transaction |
| Settlement | Transfers or accounts for funds through the settlement process |
| Pre-authorization | Reserves an amount for later completion |
| Incremental authorization | Requests an increase to an existing authorization |
| Completion | Finalizes an eligible previously authorized transaction |

**Void vs Reversal vs Refund:**

- A void is a business operation used to cancel an eligible transaction.
- A reversal is a payment-message operation used to correct or undo a previous transaction request or financial effect.
- A refund is a new financial transaction returning funds to the cardholder.

The exact semantics depend on the network, processor, and transaction lifecycle.

### Timeout and Uncertain Outcomes

One of the most important payment engineering problems is the uncertain outcome.

Example:

1. POS sends a payment request.
2. Acquirer processes it.
3. Issuer approves it.
4. Response is lost before reaching POS.
5. POS reports a timeout.

The terminal does not know whether the payment was approved.

```text
POS                  SWITCH                ISSUER
 |                      |                     |
 |------ Request ------>|                     |
 |                      |------ Request ----->|
 |                      |<----- Approved -----|
 |       X              |                     |
 |  Response lost       |                     |
 |                      |                     |
 |------ Retry? ------->|                     |
```

Blindly retrying with a new transaction identity can create duplicate charges.

Correct handling requires:

- Stable transaction identifiers.
- Idempotency controls.
- Duplicate detection.
- Reversal or inquiry procedures.
- Transaction status recovery.
- Persistent transaction journals.

**Recall:** *A timeout does not mean a decline. It means the outcome may be unknown.*

---

## 20.12 Payment Ledger and Accounting

### Ledger Fundamentals

A payment ledger records financial effects. It should not be confused with a transaction log or a payment status database.

**Transaction record:** Describes what happened operationally.

**Ledger entry:** Records the financial effect of an event.

**Settlement record:** Describes funds due, transferred, or received through settlement.

### Double-Entry Bookkeeping

Each financial event is represented by balanced debit and credit entries.

For every journal entry:

\[
\sum \text{Debits} = \sum \text{Credits}
\]

Illustrative merchant settlement accounting:

```text
Customer pays 100
       |
       v
Payment is captured
       |
       v
Merchant receivable: 100
       |
       v
Processing fee: 2
       |
       v
Merchant payable: 98
```

A simplified journal might be:

| Account | Debit | Credit |
|---|---:|---:|
| Settlement receivable | 100 | |
| Merchant payable | | 98 |
| Processing fee revenue | | 2 |
| **Total** | **100** | **100** |

This is illustrative. Actual entries depend on accounting policy, timing, taxes, reserves, and the institution's chart of accounts.

### Ledger Design Principles

- Append-only financial history.
- Immutable posted entries.
- Explicit reversal or adjustment entries.
- Balanced journal entries.
- Currency-aware amounts.
- High-precision monetary representation.
- Unique transaction and journal identifiers.
- Traceability to source events.
- Controlled access and audit history.

**Never use binary floating-point as the authoritative representation of money.**

Prefer integer minor units where suitable, or a decimal representation with explicit precision and currency rules.

For example:

```text
NPR 125.50
    |
    v
Currency: NPR
Amount:   12550
Unit:     Paisa
```

### Ledger vs Event Sourcing

Event sourcing stores state-changing events as the source of truth for application state.

A financial ledger stores accounting entries representing financial effects.

They can complement one another, but they are not interchangeable.

**Recall:** *Payment status explains the workflow; the ledger explains the money.*

---

## 20.13 Clearing, Settlement and Reconciliation

### Clearing

Clearing determines the financial obligations between participants based on processed transactions.

It may involve:

- Transaction submission.
- Validation.
- Interchange calculation.
- Fee calculation.
- Net position calculation.
- Exception handling.
- Clearing file exchange.

### Settlement

Settlement fulfills financial obligations between participants.

It may be:

- Gross or net.
- Real-time or deferred.
- Bilateral or multilateral.
- Prefunded or credit-based.

**Gross settlement:** Each transaction or obligation is settled individually.

**Net settlement:** Obligations are offset, and only the resulting net amount is settled.

### Settlement Example

Suppose an acquirer has the following obligations:

| Item | Amount |
|---|---:|
| Funds collected for merchants | NPR 1,000,000 |
| Interchange and network costs | NPR 12,000 |
| Acquirer fees | NPR 8,000 |
| Other adjustments | NPR 2,000 |
| Merchant settlement | NPR 978,000 |

This simplified example illustrates how gross transaction value differs from the final merchant payout.

### Reconciliation

Reconciliation compares independent records to identify missing, duplicate, mismatched, or incorrectly valued transactions.

Typical reconciliation layers:

1. POS-to-gateway reconciliation.
2. Gateway-to-switch reconciliation.
3. Switch-to-network reconciliation.
4. Clearing-to-settlement reconciliation.
5. Acquirer-to-bank reconciliation.
6. Merchant-to-acquirer reconciliation.
7. Ledger-to-bank reconciliation.

### Reconciliation Matching Keys

Potential matching fields include:

- STAN.
- RRN.
- Transaction ID.
- Authorization code.
- Merchant ID.
- Terminal ID.
- Transaction date and time.
- Amount and currency.
- Card token or masked PAN reference.
- Network reference.

No single identifier is guaranteed to be globally unique across all systems. Matching rules must account for each participant's identifier scope and transaction lifecycle.

### Exception Categories

| Exception | Meaning |
|---|---|
| Missing transaction | Present in one system but absent in another |
| Duplicate | Same financial event recorded more than once |
| Amount mismatch | Different amounts across systems |
| Currency mismatch | Different currency codes |
| Timing mismatch | Records fall into different business dates |
| Unmatched settlement | Funds movement without an expected transaction record |
| Reversal mismatch | Original and reversal records do not correspond |
| Fee mismatch | Expected and actual charges differ |

**Recall:** *Clearing calculates obligations; settlement fulfills them; reconciliation verifies that records agree.*

---

## 20.14 Cryptography, HSM and Key Management

### Payment Cryptography

Payment systems use cryptography to protect sensitive information and authenticate messages.

Important functions:

- PIN encryption and translation.
- Message Authentication Code generation and verification.
- EMV cryptogram processing.
- Data encryption.
- Key generation and distribution.
- Key rotation and revocation.
- Secure device provisioning.

### Hardware Security Module (HSM)

An HSM is a specialized security device that protects cryptographic keys and performs sensitive cryptographic operations.

Typical architecture:

```text
          PAYMENT APPLICATION
                  |
                  v
           CRYPTOGRAPHY API
                  |
                  v
             HSM MIDDLEWARE
                  |
                  v
            HARDWARE HSM
                  |
       +----------+----------+
       |          |          |
       v          v          v
     PIN       MAC /      Key
   Operations  Crypto    Management
```

The application generally requests cryptographic operations without receiving the underlying protected key material.

### Key Hierarchy

A simplified payment key hierarchy:

```text
             ROOT / MASTER KEY
                     |
          +----------+----------+
          |                     |
          v                     v
       KEK / ZMK              Other Keys
          |
          v
    TRANSPORT / WRAPPING
          |
          v
      WORKING KEYS
          |
     +----+----+
     |         |
     v         v
   PIN Key   MAC Key
```

Actual hierarchies vary by environment, scheme, HSM architecture, and key-management standard.

### Common Key Types

| Key | Purpose |
|---|---|
| TMK | Terminal Master Key |
| TPK | Terminal PIN Key |
| TAK | Terminal Authentication Key |
| ZMK | Zone Master Key |
| KEK | Key Encryption Key |
| ZPK | Zone PIN Key |
| ZAK | Zone Authentication Key |
| DEK | Data Encryption Key |
| BDK | Base Derivation Key |

### DUKPT

**DUKPT:** Derived Unique Key Per Transaction.

It is a key-management method that derives transaction-specific keys from a base derivation key and transaction-related derivation data.

Conceptually:

```text
BASE DERIVATION KEY
         |
         v
TERMINAL INITIALIZATION
         |
         v
TRANSACTION COUNTER
         |
         v
UNIQUE TRANSACTION KEY
         |
         v
PIN / DATA / MAC OPERATION
```

DUKPT helps limit the impact of an individual transaction-key compromise. It does not eliminate the need for secure key injection, key protection, counter management, and proper cryptographic controls.

### PIN Block

A PIN block is a structured representation of a PIN combined with other data according to a defined format before encryption.

Important concepts:

- ISO 9564 PIN block formats.
- PIN block formation.
- PIN encryption.
- PIN translation between secure domains.
- HSM-controlled PIN verification.

PIN data must never be logged or stored in plaintext.

### MAC

A Message Authentication Code provides integrity and authenticity assurance using a shared secret key.

It can help detect message modification or unauthorized message creation.

A MAC is not the same as encryption: it authenticates data but does not inherently conceal it.

### TR-31 and TR-34

- **TR-31:** Defines a key-block format for securely exchanging symmetric keys with associated usage and control attributes.
- **TR-34:** Defines mechanisms for secure distribution of symmetric keys using asymmetric cryptography.

**Recall:** *HSM protects key operations; DUKPT derives transaction keys; PIN blocks protect PIN representation; MACs authenticate messages.*

---

## 20.15 Payment Security and Compliance Engineering

### PCI DSS

PCI DSS establishes security requirements for environments that store, process, or transmit payment account data, and systems that can affect the security of the cardholder data environment.

Important areas include:

- Network security.
- Secure configuration.
- Protection of stored account data.
- Encryption during transmission.
- Malware protection.
- Secure software development.
- Access control.
- Authentication.
- Logging and monitoring.
- Security testing.
- Governance and risk management.

### PCI DSS Scope

A system's scope is not limited to the database containing PAN.

It can include systems that:

- Store, process, or transmit account data.
- Connect to the cardholder data environment.
- Can affect the security of that environment.
- Provide security services to in-scope systems.

Network segmentation and tokenization can reduce scope when implemented and validated correctly.

### Secure Software Development

Payment applications should integrate security throughout the SDLC.

```text
Requirements
     |
     v
Threat Modeling
     |
     v
Secure Design
     |
     v
Code Review / SAST
     |
     v
Build and Dependency Checks
     |
     v
DAST / Security Testing
     |
     v
Release Approval
     |
     v
Monitoring and Response
```

Useful controls:

- Threat modeling.
- Secure coding standards.
- Dependency and vulnerability scanning.
- Secrets management.
- Code review.
- Software composition analysis.
- SAST and DAST.
- Penetration testing.
- Release integrity verification.
- Vulnerability response.

### EMV and PCI Are Different

| Standard / Program | Focus |
|---|---|
| PCI DSS | Protection of account data environments |
| PCI PTS | Security requirements for PIN transaction devices |
| PCI P2PE | Protection of account data from capture to decryption |
| PCI Secure Software | Security of payment software |
| EMVCo | Payment chip and related technology specifications |
| Card scheme rules | Network-specific operating and acceptance requirements |

Compliance with one standard does not automatically establish compliance with another.

**Recall:** *PCI protects payment environments; EMV defines payment application technology; schemes define their network rules.*

---

## 20.16 Payment Reliability and Distributed Systems

### Idempotency

An idempotent operation produces the same intended effect when repeated with the same identity.

For payment requests:

```text
Request A
   |
   v
Idempotency Key: PAY-123
   |
   v
Process Payment
   |
   v
Persist Result
   |
   v
Retry with PAY-123
   |
   v
Return Existing Result
```

The same key must not be used for a different business transaction.

### Exactly-Once Processing

Distributed systems cannot generally guarantee exactly-once delivery across arbitrary network boundaries.

Payment platforms instead combine:

- At-least-once delivery.
- Idempotent processing.
- Durable transaction records.
- Duplicate detection.
- Reconciliation.
- Recovery procedures.

The goal is exactly-once financial effect, not necessarily exactly-once message delivery.

### Transactional Outbox

The transactional outbox pattern avoids the problem of updating a database and publishing an event as two unrelated operations.

```text
       DATABASE TRANSACTION
                |
       +--------+--------+
       |                 |
       v                 v
  Update Payment     Insert Outbox
       |                 |
       +--------+--------+
                |
             COMMIT
                |
                v
         OUTBOX PUBLISHER
                |
                v
           MESSAGE BUS
                |
                v
        DOWNSTREAM SERVICE
```

The payment update and outbox event are committed together. A publisher later delivers the event, usually with retry and duplicate handling.

### Circuit Breaker

A circuit breaker prevents repeated calls to a failing downstream service.

States:

- **Closed:** Requests flow normally.
- **Open:** Calls are rejected or redirected.
- **Half-open:** Limited calls test recovery.

### Failover and Routing

Failover can redirect traffic when a processor or network becomes unavailable.

However, payment failover requires care:

- Did the original processor receive the request?
- Could the transaction have been approved?
- Is the alternate processor able to recognize the same transaction?
- Is the transaction permitted to be routed through another path?
- Are scheme and acquirer rules satisfied?

A timeout should not automatically trigger a new financial request through another processor.

**Recall:** *Reliability is not just retrying; it is knowing what happened before retrying.*

---

## 20.17 Fraud, Risk and Dispute Management

### Fraud Categories

| Category | Description |
|---|---|
| Lost/stolen card fraud | Unauthorized use of compromised physical card |
| Counterfeit fraud | Use of copied or cloned card data |
| Card-not-present fraud | Unauthorized remote card transaction |
| Account takeover | Attacker gains control of a legitimate account |
| Application fraud | Fraudulent identity or account creation |
| Merchant fraud | Merchant abuses the payment system |
| Friendly fraud | Legitimate transaction disputed by the cardholder, intentionally or unintentionally |
| First-party misuse | Legitimate account holder abuses payment or credit processes |

### Fraud Detection Pipeline

```text
Payment Request
      |
      v
Feature Extraction
      |
      v
Rules Engine
      |
      v
Risk Model
      |
      v
Decision / Score
      |
 +----+-----+------+
 |          |      |
 v          v      v
Approve   Decline  Review
```

Possible features:

- Transaction amount.
- Velocity and frequency.
- Merchant category.
- Device and network characteristics.
- Geographic consistency.
- Historical behavior.
- Account age.
- Authentication results.
- Previous disputes.

### Fraud Metrics

| Metric | Meaning |
|---|---|
| Fraud rate | Fraudulent value or count relative to total activity |
| False positive rate | Legitimate transactions incorrectly flagged |
| False negative rate | Fraudulent transactions not detected |
| Approval rate | Percentage of approved authorization requests |
| Chargeback rate | Disputed transactions relative to a defined transaction base |
| Precision | Fraction of fraud alerts that are actually fraud |
| Recall | Fraction of actual fraud detected |

A model that blocks every transaction has high fraud detection but no useful payment acceptance. Fraud prevention must balance loss reduction and legitimate approval rates.

### Chargeback Lifecycle

```text
Cardholder Dispute
        |
        v
Issuer Review
        |
        v
Chargeback
        |
        v
Acquirer Notification
        |
        v
Merchant Evidence
        |
        v
Representment
        |
        v
Network / Issuer Decision
        |
        v
Final Financial Outcome
```

**Representment:** The process of presenting evidence to challenge a chargeback.

Evidence may include transaction records, delivery confirmation, authentication results, receipts, and customer communications, subject to scheme rules and applicable law.

**Recall:** *Fraud detection protects transactions; dispute management resolves contested transactions.*

---

## 20.18 Payment APIs and Integration Engineering

### API Design

Payment APIs should expose clear business operations rather than simply mirror internal database structures.

Example resource model:

```text
POST   /payments
GET    /payments/{payment_id}
POST   /payments/{payment_id}/capture
POST   /payments/{payment_id}/void
POST   /payments/{payment_id}/refund
GET    /refunds/{refund_id}
GET    /merchants/{merchant_id}
GET    /terminals/{terminal_id}
```

### Important API Properties

- Authentication and authorization.
- Idempotency.
- Input validation.
- Explicit currency and amount representation.
- Versioning.
- Rate limiting.
- Request correlation.
- Consistent error models.
- Audit logging.
- Secure webhook delivery.

### Webhooks

Webhooks notify external systems about payment events.

Example:

```text
Payment Service
      |
      v
Event Publisher
      |
      v
Merchant Webhook Endpoint
      |
      v
Merchant Application
```

A webhook consumer should:

1. Verify the webhook signature.
2. Validate the event identity.
3. Reject invalid or replayed messages according to policy.
4. Persist the event.
5. Process it asynchronously.
6. Return an appropriate response.
7. Handle duplicate delivery safely.

Webhooks are usually delivered at least once, not guaranteed exactly once.

### Error Classification

| Error class | Example | Typical handling |
|---|---|---|
| Validation | Invalid amount | Correct request |
| Authentication | Invalid credential | Fix authentication |
| Authorization | Insufficient permission | Review access |
| Business decline | Insufficient funds | Present decline |
| Network failure | Connection unavailable | Retry safely |
| Timeout | Outcome unknown | Inquiry/recovery |
| Internal failure | Processing exception | Investigate and recover |
| Duplicate | Reused transaction identity | Return existing result or reject conflict |

**Recall:** *A payment API must communicate business outcomes, not just HTTP status codes.*

---

## 20.19 Payment Operations, Monitoring and Observability

### Operational Metrics

Payment systems require monitoring at transaction, service, network, and business levels.

| Metric | Why it matters |
|---|---|
| Authorization rate | Measures payment acceptance |
| Decline distribution | Reveals issuer and routing patterns |
| End-to-end latency | Measures customer experience |
| Timeout rate | Detects connectivity and processing problems |
| Reversal rate | Highlights uncertain or failed transaction handling |
| Duplicate rate | Detects retry and idempotency issues |
| Settlement delay | Measures funds movement performance |
| Reconciliation breaks | Detects financial inconsistencies |
| Terminal availability | Measures acceptance infrastructure health |
| Fraud loss | Measures financial risk |

### Distributed Tracing

A transaction may pass through many systems. A correlation identifier enables investigation across service boundaries.

```text
POS
 |
 | trace_id = ABC123
 v
Gateway
 |
 | trace_id = ABC123
 v
Switch
 |
 | trace_id = ABC123
 v
Issuer Connector
 |
 | trace_id = ABC123
 v
Issuer
```

Trace identifiers are operational identifiers, not substitutes for payment identifiers such as STAN or RRN.

### Logging

Useful structured fields may include:

- Timestamp.
- Severity.
- Service.
- Environment.
- Event.
- Message.
- Trace ID.
- Transaction reference.
- Merchant and terminal references, subject to access controls.

Never log sensitive authentication data, plaintext PINs, cryptographic keys, or full payment credentials where prohibited.

### Incident Response

A payment incident response process should include:

1. Detection and alerting.
2. Severity classification.
3. Transaction impact assessment.
4. Containment.
5. Recovery and failover.
6. Reconciliation of uncertain transactions.
7. Stakeholder communication.
8. Root-cause analysis.
9. Corrective action.
10. Post-incident review.

**Recall:** *Payment observability must explain both system health and financial correctness.*

---

## 20.20 Nepal Payment Ecosystem and Regulatory Context

### Ecosystem Overview

Nepal's payment environment includes banks and financial institutions, payment system operators, payment service providers, merchants, card networks, and domestic payment infrastructure.

Important institutions and systems include:

- **Nepal Rastra Bank (NRB):** Central bank and payment-system regulator.
- **Nepal Clearing House Limited (NCHL):** Operates payment infrastructure and services.
- **National Payment Switch (NPS):** Domestic payment interoperability initiative and infrastructure.
- **ConnectIPS:** Account-to-account payment service.
- **NEPALPAY QR:** Domestic QR payment ecosystem.
- **Fonepay:** QR and digital payment network.
- **SCT:** Domestic card and payment network.
- **International card schemes:** Visa, Mastercard, and other supported networks.

The roles of these participants differ. A payment network, payment service provider, payment system operator, and acquiring bank are not interchangeable categories.

### Regulatory Areas

A Nepal-focused payment architecture should investigate:

- NRB licensing and regulatory requirements.
- Payment System Operator (PSO) and Payment Service Provider (PSP) requirements.
- Customer due diligence and KYC.
- AML and counter-terrorist financing controls.
- Transaction limits and reporting.
- Consumer protection.
- Data protection and information security.
- Settlement and liquidity requirements.
- Outsourcing and third-party risk.
- Incident reporting and business continuity.

Regulatory requirements evolve. A production system should use the latest applicable NRB directives, circulars, licensing conditions, and scheme rules rather than relying on a static learning summary.

### Domestic vs International Processing

| Area | Domestic processing | International processing |
|---|---|---|
| Currency | Often NPR | Multiple currencies |
| Routing | Domestic participants | International networks and partners |
| Settlement | Domestic settlement arrangements | Cross-border settlement arrangements |
| Compliance | Nepal regulatory requirements | Multiple jurisdictions and scheme rules |
| FX | May be absent | Currency conversion and FX risk |
| Reconciliation | Domestic participants | Multiple institutions and time zones |

### Practical Engineering Context

For a domestic POS payment platform, the architecture may include:

```text
          BANK / FINANCIAL INSTITUTION
                       |
                       v
                PAYMENT GATEWAY
                       |
                       v
                  CORE SWITCH
                       |
          +------------+------------+
          |            |            |
          v            v            v
       ACQUIRER      QR RAIL      CARD RAIL
          |            |            |
          +------------+------------+
                       |
                       v
                 SETTLEMENT
                       |
                       v
                   MERCHANT
```

The actual architecture depends on the contractual and technical responsibilities of each participant.

**Recall:** *Understand the regulator, operator, provider, network, and bank as distinct roles.*

---

## 20.21 Payment Data and Financial Messaging Beyond ISO 8583

### ISO 8583 vs ISO 20022

| Dimension | ISO 8583 | ISO 20022 |
|---|---|---|
| Typical use | Card transaction messaging | Broad financial messaging |
| Structure | Bitmap and data elements | Structured message model |
| Representation | Often packed or encoded binary/ASCII | XML or other defined representations |
| Data richness | Often constrained by field definitions | Richer structured business information |
| Extensibility | Network-specific implementation | Business model and message definitions |
| Typical participants | Acquirers, issuers, card networks | Banks, payment systems, financial institutions |

Neither standard simply replaces the other across all payment systems.

### ISO 20022 Message Families

| Family | General purpose |
|---|---|
| pain | Payment initiation |
| pacs | Payments clearing and settlement |
| camt | Cash management |
| admi | Administrative messages |
| reda | Reference data |

Examples:

- `pain.001`: Customer credit transfer initiation.
- `pacs.008`: Financial institution to financial institution customer credit transfer.
- `pacs.002`: Payment status report.
- `pacs.009`: Financial institution credit transfer.
- `camt.053`: Bank-to-customer statement.
- `camt.054`: Bank-to-customer debit/credit notification.

The exact message version and implementation guidelines matter. A message name alone does not guarantee interoperability.

### Financial Message Mapping

When translating between ISO 8583 and ISO 20022, systems must consider:

- Different transaction models.
- Field cardinality.
- Data length and precision.
- Currency representation.
- Participant identifiers.
- Transaction references.
- Remittance information.
- Status semantics.
- Rejection and exception codes.

Translation is not always one-to-one. Some information may be absent in the source format or require a defined mapping policy.

**Recall:** *ISO 8583 is common in card authorization; ISO 20022 provides a broader structured financial messaging model.*

---

## 20.22 Practical Engineering Projects

The following projects progress from message handling to a small payment platform. Use synthetic credentials, test cards, sandbox systems, and simulated financial data.

### Project 1 — ISO 8583 Message Inspector

**Goal:** Understand payment messages at byte and field level.

Tasks:
- Parse MTI.
- Decode primary and secondary bitmaps.
- Identify present data elements.
- Validate field lengths and encodings.
- Display a human-readable message.
- Compare authorization and reversal messages.

Tools:
- Python.
- An ISO 8583 library.
- Hex editors.
- Synthetic message fixtures.

Deliverable: An ISO 8583 parser and message inspector.

### Project 2 — Payment State Machine

**Goal:** Build a payment lifecycle engine.

Tasks:
- Model authorization.
- Implement capture and void.
- Implement refund.
- Define legal state transitions.
- Reject invalid transitions.
- Persist state changes.
- Record an audit history.

Deliverable: A payment state-machine service.

### Project 3 — Idempotent Payment API

**Goal:** Prevent duplicate financial effects.

Tasks:
- Create payment endpoint.
- Add idempotency keys.
- Store request fingerprints.
- Handle concurrent duplicate requests.
- Return existing results for matching retries.
- Reject conflicting reuse of keys.

Deliverable: An API with safe retry behavior.

### Project 4 — Mini Payment Switch

**Goal:** Build a simplified routing engine.

Tasks:
- Normalize inbound requests.
- Configure simulated processors.
- Implement routing rules.
- Add timeouts and circuit breakers.
- Record routing decisions.
- Simulate processor failure.
- Recover uncertain transaction outcomes.

Deliverable: A switch simulator with multiple connectors.

### Project 5 — Double-Entry Ledger

**Goal:** Record financial effects safely.

Tasks:
- Create accounts.
- Implement journal entries.
- Enforce debit-credit equality.
- Support reversal entries.
- Use currency-aware amounts.
- Produce account balances.
- Prevent mutation of posted entries.

Deliverable: A minimal double-entry ledger.

### Project 6 — Settlement and Reconciliation

**Goal:** Understand financial correctness across systems.

Tasks:
- Generate synthetic clearing records.
- Generate settlement records.
- Match transactions.
- Identify duplicates and missing entries.
- Detect amount and currency mismatches.
- Generate exception reports.

Deliverable: A reconciliation engine.

### Project 7 — Terminal-to-Host Simulator

**Goal:** Understand a POS transaction from the terminal to the host.

Tasks:
- Simulate terminal request generation.
- Construct synthetic ISO 8583 messages.
- Add terminal and merchant identifiers.
- Simulate network communication.
- Simulate issuer responses.
- Handle timeout and reversal scenarios.
- Print a transaction receipt.

Deliverable: A POS-to-switch integration simulator.

### Project 8 — Cryptographic Service Simulator

**Goal:** Learn payment cryptographic architecture without handling production keys.

Tasks:
- Understand key hierarchies.
- Simulate key identifiers and key states.
- Explore MAC verification using test keys.
- Model HSM request/response interfaces.
- Simulate key rotation.
- Implement audit logging for cryptographic operations.

Deliverable: A mock HSM service interface.

Do not implement production PIN processing or key management using ordinary application code as a substitute for certified payment security components.

### Project 9 — Fraud Detection Prototype

**Goal:** Build a risk-scoring pipeline.

Tasks:
- Generate synthetic transaction data.
- Engineer velocity and behavioral features.
- Create a rule-based baseline.
- Train a classification model.
- Measure precision, recall, and false positives.
- Evaluate class imbalance.
- Add model monitoring.

Deliverable: A fraud analytics prototype.

### Project 10 — Payment Observability Platform

**Goal:** Monitor a distributed payment workflow.

Tasks:
- Emit structured logs.
- Propagate trace identifiers.
- Collect transaction metrics.
- Build dashboards.
- Add latency and error alerts.
- Track uncertain transactions.
- Create an incident report.

Deliverable: A small payment observability stack.

---

## 20.23 Mastery Checklist

### Ecosystem and Standards
- [ ] Understand issuer, acquirer, network, gateway, and aggregator.
- [ ] Explain four-party and three-party card models.
- [ ] Understand ISO 8583 structure and common MTIs.
- [ ] Understand ISO 20022 message families.
- [ ] Explain dual-message and single-message processing.
- [ ] Distinguish authorization, clearing, and settlement.

### Card and Terminal Technology
- [ ] Explain EMV chip transaction processing.
- [ ] Understand AID, CAPK, CVM, TVR, and TSI.
- [ ] Distinguish contact, contactless, and SoftPOS.
- [ ] Understand PAN tokenization.
- [ ] Explain TMS architecture and remote key injection.
- [ ] Understand terminal security boundaries.

### Processing and Financial Architecture
- [ ] Design a payment switch.
- [ ] Explain issuer decisioning.
- [ ] Model payment state transitions.
- [ ] Implement idempotent requests.
- [ ] Understand uncertain transaction outcomes.
- [ ] Explain double-entry bookkeeping.
- [ ] Design settlement and reconciliation workflows.

### Security and Compliance
- [ ] Understand PCI DSS scope.
- [ ] Distinguish PCI DSS, PTS, P2PE, and EMV.
- [ ] Explain HSM responsibilities.
- [ ] Understand DUKPT, PIN blocks, and MACs.
- [ ] Understand secure key exchange concepts.
- [ ] Apply secure development practices to payment systems.

### Reliability and Operations
- [ ] Implement safe retry behavior.
- [ ] Understand circuit breakers and failover.
- [ ] Design distributed tracing.
- [ ] Monitor approval rates and latency.
- [ ] Handle reversals and reconciliation exceptions.
- [ ] Understand fraud and chargeback workflows.

---

## 20.24 Quick Revision

| Concept | Essential understanding |
|---|---|
| Issuer | Manages cardholder relationship and authorization |
| Acquirer | Enables merchant acceptance and settlement |
| Network | Connects participants and defines scheme rules |
| Gateway | Provides payment connectivity and integration |
| Switch | Routes and processes payment messages |
| ISO 8583 | Common card transaction messaging format |
| ISO 20022 | Structured financial messaging standard |
| EMV | Chip and contactless payment technology |
| AID | Identifies a payment application |
| CAPK | Public key used in applicable EMV authentication |
| Tokenization | Replaces PAN with a surrogate credential |
| TMS | Manages payment terminal fleets |
| HSM | Protects cryptographic keys and operations |
| DUKPT | Derives unique transaction keys |
| Authorization | Requests approval |
| Capture | Requests financial completion |
| Reversal | Corrects or undoes a prior transaction effect |
| Refund | Returns funds |
| Clearing | Determines financial obligations |
| Settlement | Fulfills financial obligations |
| Reconciliation | Compares records across systems |
| Ledger | Records financial effects |
| Idempotency | Prevents repeated requests from creating duplicate effects |
| Saga | Coordinates distributed business transactions |
| Outbox | Reliably publishes events from committed database transactions |
| 3DS | Adds authentication to eligible remote card payments |
| PCI DSS | Protects payment account data environments |
| Chargeback | Dispute-related reversal of a transaction's financial effect |

---

## 20.25 Transition to Next Topic

**Next: #21 · Blockchain & Web3**

The next topic builds on distributed systems, cryptography, ledgers, financial infrastructure, and digital assets.

It will cover:

- Distributed ledger fundamentals.
- Cryptographic hashes and digital signatures.
- Public-key cryptography and wallet architecture.
- Bitcoin and UTXO models.
- Ethereum and account-based models.
- Smart contracts and virtual machines.
- Consensus mechanisms.
- Proof of Work and Proof of Stake.
- DeFi protocols.
- Stablecoins and tokenized assets.
- Bridges and interoperability.
- Layer 2 scaling.
- Blockchain security and smart-contract auditing.
- Privacy, regulation, and enterprise blockchain.

**Conceptual bridge:** Payment platforms maintain trusted financial records through controlled institutions and regulated infrastructure. Blockchain systems explore alternative ways to maintain shared state and verify ownership across distributed participants.

