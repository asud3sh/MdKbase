# **Chapter 03 — Financial Institutions, Participants, and Payment Ecosystem**

**Volume III — Fintech and Payment Systems Engineering**

A payment ecosystem is a network of financial institutions, technology providers, merchants, customers, regulators, and infrastructure operators that collectively enable payments.

A payment transaction may appear simple to a customer:

1. Present a card.
2. Enter a PIN.
3. Receive an approval.
4. Collect a receipt.

Behind that experience, several independent organizations may participate in authentication, authorization, transaction routing, risk management, clearing, settlement, and reconciliation.

Understanding these participants and their relationships is essential before designing payment gateways, switches, processors, POS platforms, banking systems, or national payment infrastructure.

## **3.1 — Understanding the Payment Ecosystem**

A payment ecosystem consists of several interconnected groups.

| Group                   | Primary responsibility                            |
| ----------------------- | ------------------------------------------------- |
| Customers               | Initiate payments and receive funds               |
| Merchants               | Accept payments for goods and services            |
| Issuers                 | Provide payment instruments and customer accounts |
| Acquirers               | Provide merchant payment acceptance               |
| Payment schemes         | Establish network rules and connectivity          |
| PSPs                    | Provide payment services                          |
| PSOs                    | Operate payment systems                           |
| Processors              | Process transactions on behalf of participants    |
| Gateways                | Provide merchant-facing payment interfaces        |
| Switches                | Route and process financial messages              |
| Settlement institutions | Support discharge of financial obligations        |
| Regulators              | Supervise and regulate relevant activities        |
| Security providers      | Provide cryptographic and security infrastructure |

These roles may be performed by separate organizations or combined within one organization, depending on the jurisdiction and business model.

### **3.1.1 High-level ecosystem architecture**

```
                    REGULATORS
                        |
                        v
                PAYMENT ECOSYSTEM
                        |
       +----------------+----------------+
       |                |                |
       v                v                v
   CUSTOMERS         MERCHANTS       FINANCIAL
                                      INSTITUTIONS
       |                |                |
       v                v                v
   PAYMENT           ACCEPTANCE       ISSUERS /
   INSTRUMENTS        CHANNELS         ACQUIRERS
       |                |                |
       +----------------+----------------+
                        |
                        v
                PAYMENT PROVIDERS
                        |
         +--------------+--------------+
         |              |              |
         v              v              v
      GATEWAYS        SWITCHES       PROCESSORS
         |              |              |
         +--------------+--------------+
                        |
                        v
                PAYMENT NETWORKS
                        |
                        v
                CLEARING / SETTLEMENT
                        |
                        v
                  FINANCIAL LEDGERS
```

This is a logical view, not a universal transaction route.

## **3.2 — Central Banks and Monetary Authorities**

Central banks occupy a foundational position in national financial systems.

Their functions commonly include monetary policy, currency issuance, financial stability, banking-system liquidity, and oversight or operation of payment infrastructure.

### **3.2.1 Central bank responsibilities**

Important functions include:

1. Monetary policy.
2. Currency issuance.
3. Management of official reserves.
4. Banking-system liquidity management.
5. Oversight of payment systems.
6. Financial stability.
7. Settlement services for eligible institutions.
8. Banking supervision, where assigned by law.

### **3.2.2 Central banks and payment infrastructure**

Central banks may operate or oversee systems that support interbank payment settlement.

A simplified model:

```
              CENTRAL BANK
                   |
          +--------+--------+
          |                 |
          v                 v
       Bank A             Bank B
          |                 |
          +--------+--------+
                   |
             Interbank
             Payments
                   |
                   v
          Settlement Accounts
```

The exact architecture depends on the country's financial infrastructure.

### **3.2.3 Nepal Rastra Bank**

Nepal Rastra Bank is Nepal's central bank.

Its responsibilities include monetary and financial-system functions, along with regulatory and supervisory responsibilities assigned under Nepalese law.

For payment-system engineers, important areas include:

- Licensing and oversight of payment institutions.
- Regulation of payment systems.
- Banking and financial institution supervision.
- Payment-system safety and efficiency.
- Digital financial services.
- Risk management.
- AML/CFT-related regulatory requirements.
- Consumer protection.

**Engineering implication:** Regulatory obligations should be translated into architecture requirements, operational controls, transaction monitoring, access governance, reporting, and auditable evidence.

## **3.3 — Commercial Banks**

Commercial banks provide the accounts and financial services used by customers, businesses, and other institutions.

They commonly participate in payment ecosystems as:

- Issuers.
- Acquirers.
- Account-holding institutions.
- Settlement participants.
- Correspondent banks.
- Payment service providers, where authorized.
- Sponsors or participants in payment networks.

### **3.3.1 Main banking functions**

| Function           | Description                                        |
| ------------------ | -------------------------------------------------- |
| Deposit management | Maintaining customer deposit accounts              |
| Lending            | Providing credit facilities                        |
| Account transfers  | Moving value between accounts                      |
| Card issuing       | Providing debit, credit, or prepaid cards          |
| Merchant acquiring | Supporting merchant payment acceptance             |
| Treasury           | Managing liquidity and financial assets            |
| Foreign exchange   | Supporting currency conversion                     |
| Settlement         | Participating in financial settlement arrangements |

### **3.3.2 Core banking systems**

A Core Banking System (CBS) manages fundamental banking operations.

Common modules include:

- Customer information.
- Account management.
- Deposits.
- Loans.
- Interest calculation.
- General ledger.
- Payments.
- Transaction processing.
- Regulatory reporting.

```
                 CORE BANKING SYSTEM
                          |
       +------------------+------------------+
       |                  |                  |
       v                  v                  v
   Customer             Account            Lending
   Management           Management         Management
       |                  |                  |
       +------------------+------------------+
                          |
                          v
                    General Ledger
                          |
                          v
                    Financial Reports
```

A payment switch may communicate with core banking systems to validate account status, balances, limits, or transaction eligibility.

However, authorization responsibilities are not always located in the core banking system itself. Banks may use separate issuer-processing platforms.

## **3.4 — Issuing Banks and Issuer Processors**

An issuer is an institution that provides a payment instrument or financial account to a customer.

In card payments, the issuer generally manages the cardholder relationship and the underlying payment account or credit facility.

### **3.4.1 Issuer responsibilities**

- Card issuance.
- Customer onboarding.
- Card activation.
- Card lifecycle management.
- PIN management.
- Account management.
- Authorization decisions.
- Fraud monitoring.
- Cardholder servicing.
- Dispute handling.
- Billing and statements.

### **3.4.2 Issuer processor**

An issuer processor provides technology and processing services to support issuer operations.

It may provide:

- Authorization processing.
- Card-management interfaces.
- Card-status validation.
- Account balance checks.
- Transaction limits.
- PIN verification integration.
- Fraud-rule integration.
- Clearing-file processing.
- Transaction reporting.

### **Issuer-side architecture**

```
                  CARDHOLDER
                      |
                      v
                 PAYMENT CARD
                      |
                      v
                CARD NETWORK
                      |
                      v
                ISSUER PROCESSOR
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
   Card Mgmt       Authorization    Fraud Engine
       |              |              |
       +--------------+--------------+
                      |
                      v
                 Core Banking
                      |
                      v
                 Customer Ledger
```

### **3.4.3 Authorization decision**

A simplified issuer authorization process:

1. Receive the authorization request.
2. Validate message structure.
3. Identify the card and account.
4. Check card status.
5. Check account or credit status.
6. Evaluate transaction limits.
7. Evaluate fraud indicators.
8. Perform required cryptographic or PIN-related checks through approved components.
9. Approve or decline.
10. Return the authorization response.

A simplified decision model:

\\[ A = f(C,S,B,L,R,P) \\]

Where:

- \\(C\\) = card validity.
- \\(S\\) = account status.
- \\(B\\) = available balance or credit.
- \\(L\\) = transaction limits.
- \\(R\\) = risk assessment.
- \\(P\\) = payment-specific verification requirements.

This is conceptual, not a standardized issuer algorithm.

## **3.5 — Acquiring Banks and Merchant Acquirers**

An acquirer provides payment acceptance services to merchants.

An acquirer establishes the relationship that allows a merchant to accept specified payment methods and receive proceeds under the applicable agreement.

### **3.5.1 Acquirer responsibilities**

- Merchant onboarding.
- Merchant underwriting.
- Merchant identification.
- Terminal provisioning.
- Transaction acceptance.
- Transaction forwarding.
- Merchant settlement.
- Merchant reporting.
- Fee management.
- Refund processing.
- Dispute management.
- Risk and fraud monitoring.

### **3.5.2 Acquiring architecture**

```
                  MERCHANT
                      |
                      v
                POS / E-COMMERCE
                      |
                      v
                ACQUIRER HOST
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
  Merchant Mgmt    Transaction     Risk Controls
                   Processing
       |              |              |
       +--------------+--------------+
                      |
                      v
                 CARD NETWORK
                      |
                      v
                   ISSUER
```

### **3.5.3 Merchant onboarding**

Merchant onboarding is not merely creating a record in a database.

It can involve:

- Legal identity verification.
- Business registration verification.
- Ownership information.
- Beneficial ownership checks.
- Business-category classification.
- Risk assessment.
- Merchant agreement.
- Settlement account configuration.
- Transaction limits.
- Terminal assignment.

The applicable checks depend on local laws, acquiring rules, and the merchant's business category.

### **3.5.4 Merchant identifiers**

Common identifiers include:

| Identifier               | Purpose                                                        |
| ------------------------ | -------------------------------------------------------------- |
| MID                      | Merchant ID                                                    |
| TID                      | Terminal ID                                                    |
| Merchant category code   | Merchant business classification                               |
| Acquiring institution ID | Identifies the acquiring institution or processing participant |
| Settlement account       | Account designated to receive proceeds                         |

Identifiers must be consistently managed across merchant management, terminal management, transaction processing, and settlement systems.

## **3.6 — Payment Service Providers (PSPs)**

A Payment Service Provider is an organization providing payment-related services.

The exact legal meaning of PSP depends on the jurisdiction.

A PSP may provide:

- Digital wallets.
- Payment acceptance.
- Payment initiation.
- Merchant payment aggregation.
- Account transfers.
- Payment processing.
- Bill payments.
- API-based payment services.
- Stored-value functionality, where permitted.

### **3.6.1 PSP architecture**

```
               CUSTOMER / MERCHANT
                        |
                        v
                  PSP APPLICATION
                        |
                        v
                   PSP BACKEND
                        |
       +----------------+----------------+
       |                |                |
       v                v                v
   Identity         Payment API       Risk Engine
   Services             |                |
       |                |                |
       +----------------+----------------+
                        |
                        v
                  PAYMENT NETWORK
                        |
                        v
                BANK / ACQUIRER / ISSUER
```

### **3.6.2 PSP versus bank**

| Dimension              | Bank                                 | PSP                                                           |
| ---------------------- | ------------------------------------ | ------------------------------------------------------------- |
| Core function          | Banking and financial intermediation | Payment services                                              |
| Deposit-taking         | Subject to banking authorization     | Not inherent to PSP status                                    |
| Lending                | Commonly offered                     | Depends on authorization and business model                   |
| Payment processing     | Often provided                       | Commonly provided                                             |
| Account infrastructure | May maintain deposit accounts        | May operate wallet or payment accounts under applicable rules |
| Regulation             | Banking framework                    | Payment-service framework or other applicable framework       |

A PSP should not automatically be assumed to be a bank.

## **3.7 — Payment System Operators (PSOs)**

A Payment System Operator operates or manages a payment system or payment infrastructure.

The exact legal definition and permitted activities depend on the regulatory framework.

Common responsibilities may include:

- Operating payment infrastructure.
- Maintaining participant connectivity.
- Processing payment instructions.
- Operating clearing arrangements.
- Managing system rules.
- Providing technical interoperability.
- Monitoring system availability.
- Managing participant access.
- Supporting dispute and exception processes.

### **3.7.1 PSO architecture**

```
                PARTICIPATING BANKS
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
        Bank A         Bank B         Bank C
          |              |              |
          +--------------+--------------+
                         |
                         v
                 PAYMENT SYSTEM
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
       Routing         Clearing       Monitoring
          |              |              |
          +--------------+--------------+
                         |
                         v
                SETTLEMENT ARRANGEMENT
```

### **3.7.2 PSP versus PSO**

The distinction is important.

| Dimension            | PSP                                                  | PSO                                                 |
| -------------------- | ---------------------------------------------------- | --------------------------------------------------- |
| Primary role         | Provides payment services to customers or businesses | Operates payment infrastructure or a payment system |
| Typical relationship | Customer and merchant facing                         | Participant and infrastructure facing               |
| Main focus           | Payment service delivery                             | Payment-system operation                            |
| Example function     | Wallet or merchant payment service                   | Interbank payment processing infrastructure         |

An organization may perform multiple roles if authorized.

## **3.8 — Card Schemes and Payment Networks**

Card schemes establish the operating framework and connectivity used by participating institutions.

Examples include Visa, Mastercard, American Express, Discover, and UnionPay.

### **3.8.1 Main responsibilities**

- Network connectivity.
- Transaction-message specifications.
- Authorization routing.
- Clearing arrangements.
- Settlement-related rules.
- Dispute procedures.
- Security requirements.
- Certification programs.
- Participant governance.

### **3.8.2 Scheme versus processor**

A card scheme and a processor are not the same thing.

| Card scheme                                   | Processor                                |
| --------------------------------------------- | ---------------------------------------- |
| Defines network rules and specifications      | Executes contracted processing functions |
| Provides or coordinates network connectivity  | Processes and transforms transactions    |
| Establishes participant requirements          | Implements operational processing        |
| Supports clearing and settlement arrangements | May calculate or forward settlement data |
| Defines dispute frameworks                    | May support dispute processing           |

A scheme can have processing capabilities, and a processor can connect to multiple schemes, but their conceptual responsibilities differ.

## **3.9 — Payment Processors**

A payment processor is a technology provider or processing platform that handles payment transactions for institutions, merchants, or payment networks.

Processor functions may include:

- Message parsing.
- Transaction validation.
- Authorization forwarding.
- Response processing.
- Transaction recording.
- Reversal processing.
- Clearing preparation.
- Reporting.
- Fraud-system integration.

### **3.9.1 Processor categories**

**Issuer processor**

Supports cardholder-side processing.

**Acquirer processor**

Supports merchant-side transaction processing.

**Switch processor**

Processes and routes messages across connected institutions.

**Wallet processor**

Supports wallet transactions and associated financial operations.

**Cross-border processor**

Supports payment transactions across multiple jurisdictions and networks.

These labels describe common business and technical roles, not universal licensing categories.

## **3.10 — Payment Gateways**

A payment gateway provides a technical interface between merchants and payment-processing infrastructure.

It is particularly important in e-commerce and API-based payment acceptance.

### **Main gateway functions**

- Merchant API integration.
- Payment-session management.
- Hosted payment pages.
- Tokenization integration.
- Authentication integration.
- Transaction forwarding.
- Webhook delivery.
- Refund initiation.
- Transaction-status inquiries.
- Merchant reporting.

### **Gateway architecture**

```
             CUSTOMER
                 |
                 v
          MERCHANT WEBSITE
                 |
                 v
           PAYMENT GATEWAY
                 |
        +--------+--------+
        |                 |
        v                 v
   Tokenization      Authentication
        |                 |
        +--------+--------+
                 |
                 v
          ACQUIRER PROCESSOR
                 |
                 v
           PAYMENT NETWORK
                 |
                 v
                ISSUER
```

A gateway does not necessarily perform acquiring, issuing, or settlement itself.

## **3.11 — Payment Switches and Routers**

These are central components of transaction-processing infrastructure.

They deserve detailed treatment because they frequently appear together, despite having distinct conceptual responsibilities.

### **3.11.1 Payment switch**

A payment switch receives, validates, processes, and forwards financial transaction messages between participants.

Typical responsibilities:

- Protocol handling.
- Message parsing.
- Message validation.
- Participant identification.
- Transaction routing.
- Response correlation.
- Timeout management.
- Reversal handling.
- Duplicate detection.
- Transaction logging.
- Network monitoring.

### **3.11.2 Payment router**

A payment router selects the destination or processing path for a transaction.

It may consider:

- BIN or card range.
- Issuer.
- Acquirer.
- Merchant.
- Transaction type.
- Payment network.
- Geographic location.
- Availability.
- Cost.
- Routing priority.
- Risk conditions.

### **3.11.3 Switch versus router**

| Dimension             | Switch                                    | Router                       |
| --------------------- | ----------------------------------------- | ---------------------------- |
| Core responsibility   | Transaction processing and forwarding     | Destination selection        |
| Message handling      | Usually extensive                         | Depends on implementation    |
| Routing decisions     | May include routing logic                 | Primary responsibility       |
| Transaction lifecycle | May manage state and response correlation | May be stateless or stateful |
| Protocol translation  | Common in many implementations            | Depends on architecture      |
| Failover              | Often integrated                          | Common routing capability    |

A payment switch may contain its own routing engine. A router may also be implemented as a separate service.

These are architectural choices, not universal definitions.

### **3.11.4 Combined architecture**

```
              INCOMING TRANSACTION
                       |
                       v
                 PAYMENT SWITCH
                       |
             +---------+---------+
             |                   |
             v                   v
       Message Parser       Validation Engine
             |                   |
             +---------+---------+
                       |
                       v
                ROUTING ENGINE
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Route A       Route B      Route C
          |            |            |
          v            v            v
       Bank A        Bank B       Network C
```

## **3.12 — Settlement Banks and Correspondent Institutions**

Settlement institutions provide or participate in the financial arrangements used to discharge obligations.

The settlement bank's role may differ depending on the payment system.

### **3.12.1 Settlement responsibilities**

- Maintaining settlement accounts.
- Processing settlement instructions.
- Supporting interbank transfers.
- Providing liquidity arrangements.
- Recording settlement movements.
- Producing settlement reports.

### **3.12.2 Correspondent banking**

For cross-border payments, correspondent banks may provide access to foreign currencies and payment systems.

A simplified arrangement:

```
              BANK A
                 |
                 v
        CORRESPONDENT BANK A
                 |
                 v
        INTERNATIONAL NETWORK
                 |
                 v
        CORRESPONDENT BANK B
                 |
                 v
              BANK B
```

Cross-border arrangements can involve multiple correspondents, currency conversions, compliance checks, fees, and settlement dependencies.

## **3.13 — Hardware Security Module Providers and Key Infrastructure**

Payment systems require cryptographic operations that must be protected from unauthorized access.

A Hardware Security Module (HSM) is a specialized device designed to perform and protect cryptographic operations.

### **3.13.1 HSM responsibilities**

Depending on its configuration and payment application, an HSM may support:

- PIN translation.
- PIN verification.
- PIN-block operations.
- DUKPT derivation.
- Key generation.
- Key import and export under controlled mechanisms.
- Message authentication.
- Data encryption and decryption.
- Cryptographic key management.
- Key-block processing.

### **3.13.2 HSM integration**

```
               PAYMENT SWITCH
                      |
                      v
              HSM MIDDLEWARE
                      |
                      v
                    HSM
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       PIN Ops     Key Ops     MAC / Crypto
```

The HSM is not a replacement for the payment switch or processor.

It provides protected cryptographic services to authorized systems.

### **3.13.3 Key management ecosystem**

Important participants and systems include:

- Issuer key-management teams.
- Acquirer security teams.
- HSM administrators.
- Key custodians.
- Terminal-management platforms.
- Remote key-injection infrastructure.
- Key-management applications.
- Payment processors.

Sensitive key operations require formal governance, controlled authorization, auditability, and appropriate separation of duties.

## **3.14 — Terminal Management System Providers and Operators**

A Terminal Management System (TMS) manages a fleet of payment terminals.

Its responsibilities may include:

- Terminal registration.
- Device inventory.
- Merchant and terminal mapping.
- Configuration management.
- AID and CAPK distribution.
- Firmware deployment.
- Application deployment.
- Remote diagnostics.
- Key-management integration.
- Software version management.
- Terminal status monitoring.

### **TMS architecture**

```
                TMS PLATFORM
                     |
        +------------+------------+
        |            |            |
        v            v            v
   Inventory     Configuration   Software
   Management    Management      Distribution
        |            |            |
        +------------+------------+
                     |
                     v
               DEVICE SECURITY
                     |
          +----------+----------+
          |                     |
          v                     v
      HSM / RKI             OTA Services
          |                     |
          +----------+----------+
                     |
                     v
              PAYMENT TERMINALS
```

The TMS is a device-management system, not the primary financial ledger or transaction switch.

## **3.15 — Merchants, Aggregators, and Payment Facilitators**

Merchants accept payments for goods or services.

However, merchant acceptance can involve additional intermediary business models.

### **3.15.1 Direct merchant acquiring**

A merchant establishes a direct acquiring relationship.

```
Merchant
    |
    v
Acquirer
    |
    v
Payment Network
```

### **3.15.2 Aggregated merchant model**

An aggregator or payment facilitator may support multiple sub-merchants through a broader acquiring relationship.

```
             ACQUIRER
                 |
                 v
         PAYMENT FACILITATOR
                 |
       +---------+---------+
       |         |         |
       v         v         v
   Merchant A Merchant B Merchant C
```

The contractual, underwriting, onboarding, and settlement responsibilities depend on the applicable model.

### **3.15.3 Merchant management system**

Merchant management platforms may maintain:

- Merchant profile.
- Legal identity.
- Business classification.
- MID.
- TID assignments.
- Settlement accounts.
- Fee plans.
- Transaction limits.
- Terminal inventory.
- Risk status.
- Contract information.

Merchant data must be consistent across acquiring, payment processing, terminal management, and financial reporting.

## **3.16 — Regulators, Compliance Bodies, and Standards Organizations**

Payment ecosystems operate under laws, regulations, technical standards, and contractual rules.

These sources have different authority.

| Institution or organization | Main role                                                           |
| --------------------------- | ------------------------------------------------------------------- |
| Central bank                | Monetary and financial-system authority                             |
| Financial regulator         | Supervisory and licensing authority                                 |
| AML authority               | Financial crime oversight or enforcement, according to jurisdiction |
| PCI SSC                     | Payment security standards organization                             |
| EMVCo                       | Payment technology specification organization                       |
| ISO                         | International standards development                                 |
| Card scheme                 | Network rules and participant requirements                          |
| Independent assessor        | Assessment against defined requirements                             |
| Internal audit              | Independent organizational control evaluation                       |

### **3.16.1 Standards are not laws by default**

For example:

- PCI DSS is an industry security standard with contractual and ecosystem enforcement mechanisms.
- EMV specifications provide technical standards and testing frameworks.
- ISO standards provide internationally recognized specifications.
- National legislation and regulatory directives establish jurisdiction-specific legal obligations.

A payment institution may be subject to multiple overlapping requirements.

### **3.16.2 Compliance engineering**

Compliance requirements should be mapped into engineering controls.

Example:

| Requirement domain       | Engineering implementation                       |
| ------------------------ | ------------------------------------------------ |
| Access management        | RBAC, MFA, privileged access control             |
| Auditability             | Immutable or protected audit records             |
| Cryptographic protection | Approved algorithms and key-management processes |
| Network security         | Segmentation, firewalls, secure transport        |
| Secure development       | Code review, SAST, DAST, SCA                     |
| Vulnerability management | Scanning, remediation, patch management          |
| Operational security     | Monitoring and incident response                 |
| Third-party security     | Supplier assessments and access restrictions     |

## **3.17 — How Participants Interact: End-to-End Card Transaction**

Now combine the institutional roles into a single transaction.

### **Scenario**

A customer purchases goods worth NPR 5,000 from a merchant using a debit card.

### **Authorization flow**

```
CARDHOLDER
    |
    v
MERCHANT
    |
    v
POS TERMINAL
    |
    v
ACQUIRER
    |
    v
ACQUIRER PROCESSOR
    |
    v
PAYMENT SWITCH / NETWORK
    |
    v
ISSUER PROCESSOR
    |
    v
ISSUING BANK
    |
    v
AUTHORIZATION DECISION
    |
    v
RESPONSE TO POS
```

### **Transaction stages**

| Stage | Participant      | Activity                          |
| ----- | ---------------- | --------------------------------- |
| 1     | Cardholder       | Initiates purchase                |
| 2     | Merchant         | Accepts payment                   |
| 3     | POS              | Captures transaction              |
| 4     | Acquirer         | Receives transaction              |
| 5     | Processor        | Processes payment message         |
| 6     | Switch/network   | Routes transaction                |
| 7     | Issuer processor | Evaluates issuer-side transaction |
| 8     | Issuer           | Makes authorization decision      |
| 9     | Network/switch   | Returns response                  |
| 10    | POS              | Displays transaction result       |

### **Clearing and settlement**

Authorization is only one part of the payment lifecycle.

```
Authorization
      |
      v
Transaction Records
      |
      v
Clearing
      |
      v
Settlement Calculation
      |
      v
Financial Settlement
      |
      v
Merchant Funding
      |
      v
Reconciliation
```

The acquirer and merchant relationship determines how merchant proceeds, fees, adjustments, and funding are handled.

## **3.18 — Responsibility Matrix Across the Ecosystem**

A useful engineering exercise is to identify which participant owns each function.

The following matrix is illustrative. Actual responsibilities vary by contract and operating model.

| Function                  | Typical responsible participant                        |
| ------------------------- | ------------------------------------------------------ |
| Customer account          | Issuer / account-holding bank                          |
| Card issuance             | Issuer                                                 |
| Merchant contract         | Acquirer or authorized facilitator                     |
| Merchant onboarding       | Acquirer / payment facilitator                         |
| Terminal deployment       | Acquirer / merchant service provider                   |
| Terminal fleet management | TMS operator                                           |
| POS transaction capture   | POS terminal                                           |
| Transaction routing       | Switch / network / router                              |
| Issuer authorization      | Issuer / issuer processor                              |
| PIN cryptography          | Approved PIN-processing environment and HSM            |
| Payment network rules     | Card scheme or payment-system operator                 |
| Clearing                  | Network / clearing operator                            |
| Settlement                | Relevant settlement participants                       |
| Merchant funding          | Acquirer                                               |
| Financial account posting | Relevant bank or ledger platform                       |
| Fraud monitoring          | Issuer, acquirer, PSP, network, or specialist provider |
| Regulatory supervision    | Applicable regulator                                   |

The purpose of this matrix is to prevent a common architectural mistake: assigning responsibilities to a system simply because that system is technically capable of performing them.

## **3.19 — Architecture Exercise: Design a Payment Ecosystem**

Design an ecosystem for a payment institution that supports:

1. Physical POS terminals.
2. E-commerce payments.
3. QR payments.
4. Merchant onboarding.
5. Terminal management.
6. Card transaction routing.
7. HSM integration.
8. Settlement and reconciliation.
9. Fraud monitoring.
10. Regulatory reporting.

### **Required logical components**

```
                 MERCHANT ECOSYSTEM
                         |
        +----------------+----------------+
        |                |                |
        v                v                v
       POS          E-COMMERCE           QR
        |                |                |
        +----------------+----------------+
                         |
                         v
                 PAYMENT GATEWAY
                         |
                         v
                  PAYMENT SWITCH
                         |
        +----------------+----------------+
        |                |                |
        v                v                v
     ISSUER           ACQUIRER         WALLET / BANK
        |                |                |
        +----------------+----------------+
                         |
                         v
              CLEARING / SETTLEMENT
                         |
                         v
                 FINANCIAL LEDGER
```

Supporting services:

```
TMS ----------- POS Fleet Management
HSM ----------- Cryptographic Operations
RKI ----------- Terminal Key Provisioning
Merchant Mgmt - Merchant Lifecycle
Fraud Engine -- Risk Evaluation
Monitoring ---- System Observability
Audit --------- Compliance Evidence
```

### **Deliverables**

- Ecosystem context diagram.
- Participant responsibility matrix.
- Transaction sequence diagram using ASCII.
- System-boundary diagram.
- Trust-boundary analysis.
- Data-flow diagram.
- Security architecture.
- Clearing and settlement model.
- Failure and recovery scenarios.

## **3.20 — Common Architectural Misunderstandings**

**1. A gateway is not necessarily a switch.**

A gateway generally provides merchant-facing integration, whereas a switch handles transaction processing and routing. They may be combined in a product.

**2. A switch is not necessarily the settlement system.**

A switch may route transaction messages without holding settlement accounts or discharging financial obligations.

**3. A processor is not necessarily a bank.**

A processor may provide technical services without being the institution holding the customer's deposit.

**4. An acquirer is not necessarily the payment network.**

The acquirer manages the merchant relationship; the network provides the relevant network rules and connectivity.

**5. A TMS is not a payment authorization platform.**

It manages terminals rather than serving as the primary transaction authorization engine.

**6. An HSM is not a complete key-management governance system.**

An HSM protects cryptographic operations, but organizational procedures, custody, access controls, ceremonies, and audit remain necessary.

**7. Authorization is not settlement.**

An approved payment is not necessarily a completed transfer of funds to the merchant.

**8. A wallet provider is not automatically a bank.**

Its legal status and financial activities depend on its authorization and business model.

## **3.21 — Chapter 03 Knowledge Checklist**

- Explain the major participants in a payment ecosystem.
- Distinguish central banks from commercial banks.
- Understand the role of core banking systems.
- Distinguish issuers from issuer processors.
- Distinguish acquirers from acquirer processors.
- Explain PSP and PSO roles.
- Understand card scheme responsibilities.
- Explain the difference between a payment gateway and a switch.
- Explain the distinction between a switch and a router.
- Understand settlement institutions and correspondent banking.
- Explain HSM responsibilities.
- Understand the role of TMS and RKI.
- Understand merchant aggregators and payment facilitators.
- Distinguish regulators, standards organizations, and assessors.
- Trace a complete card transaction.
- Map financial and technical responsibilities across participants.
- Design a basic payment ecosystem architecture.

# **Chapter 03 — Progress**

**Volume III — Fintech and Payment Systems Engineering**

In progress

# **3 / 24**

**12.5% volume completion**

3 completed · 21 remaining

**Completed chapters**

1. Foundations of Money, Finance, and Payment Systems
2. Evolution and History of Financial Systems and Payments
3. Financial Institutions, Participants, and Payment Ecosystem

**Next — Chapter 04: Payment Instruments, Channels, and Transaction Models**

The next chapter will examine the technical and financial differences between cash, debit, credit, prepaid, contact, contactless, NFC, QR, wallets, account-to-account payments, instant payments, ACH, RTGS, and cross-border payment models.