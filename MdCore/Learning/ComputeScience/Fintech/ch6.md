# **Chapter 06 — Card Payment Ecosystems: Issuing, Acquiring, and Schemes**

**Volume III — Fintech and Payment Systems Engineering**

Card payments are among the most sophisticated and widely deployed components of modern financial infrastructure. A simple card purchase involves multiple independent organizations, financial accounts, processing platforms, communication protocols, cryptographic controls, and settlement arrangements.

When a customer taps a card at a POS terminal, the transaction may involve:

- The cardholder and issuing bank.
- The merchant and acquiring bank.
- A card scheme or payment network.
- Issuer and acquirer processing platforms.
- Payment gateways and switches.
- Secure payment terminals.
- HSMs and cryptographic key infrastructure.
- Clearing and settlement systems.

Understanding these relationships is essential for engineering POS platforms, payment switches, card processors, merchant-acquiring systems, and financial transaction infrastructure.

This chapter examines the complete card ecosystem from both the business and technical perspectives.

## **6.1 — What Is a Card Payment Ecosystem?**

A card payment ecosystem is the interconnected financial and technical environment that enables a payment card to be used for purchases, cash withdrawals, and other financial transactions.

It includes the organizations that issue cards, accept payments, process transactions, establish network rules, manage risk, and settle financial obligations.

### **6.1.1 Core participants**

| Participant            | Primary responsibility                                     |
| ---------------------- | ---------------------------------------------------------- |
| Cardholder             | Uses the payment card                                      |
| Issuer                 | Provides the card and manages the cardholder relationship  |
| Merchant               | Accepts the payment                                        |
| Acquirer               | Provides merchant acquiring services                       |
| Card scheme            | Defines network rules and facilitates network connectivity |
| Issuer processor       | Processes transactions for the issuer                      |
| Acquirer processor     | Processes transactions for the acquirer                    |
| Payment gateway        | Connects merchant systems to payment infrastructure        |
| Payment switch         | Processes and routes transaction messages                  |
| HSM                    | Performs protected cryptographic operations                |
| Settlement institution | Supports settlement of financial obligations               |

The same organization may perform several of these roles, depending on its business model and network arrangement.

### **6.1.2 Simplified ecosystem**

```
                  CARDHOLDER
                      |
                      v
                  PAYMENT CARD
                      |
                      v
                   MERCHANT
                      |
                      v
                  POS TERMINAL
                      |
                      v
                 ACQUIRER BANK
                      |
                      v
                 CARD NETWORK
                      |
                      v
                  ISSUER BANK
                      |
                      v
               CARDHOLDER ACCOUNT
```

The diagram represents a simplified authorization path. Actual networks may involve gateways, processors, domestic switches, multiple intermediaries, and alternative routing arrangements.

## **6.2 — The Four-Party Model**

The four-party card model is one of the most important conceptual foundations of card payment processing.

The four primary parties are:

1. Cardholder.
2. Issuer.
3. Merchant.
4. Acquirer.

The card scheme provides the network rules and connectivity between the issuing and acquiring sides.

[Payment schemes | Verestro Developer Zone](https://images.openai.com/static-rsc-4/lhP7w3rlUlnnAtYpWfi2cQSal8mo3eECbuZw7M1kKXSyxOWTRHyVTNQNFu_SEL-lTa3D_xiOhEf6sR0P4OoRUzMzB80k_vyZ-jg-tReTlYSimLLdZjEMyYOa4tuWVP4NC61bYzWuBFbw2o0zkCgkqpuQ8e5FFJJh4oG4l3D3oV4?purpose=inline)

[developer.verestro.com](https://developer.verestro.com/books/knowledge-center/page/payment-schemes?utm_source=chatgpt.com)

### **6.2.1 Four-party architecture**

```
                 CARD SCHEME
             NETWORK / PAYMENT RAIL
                /             \
               /               \
              v                 v
         ISSUER BANK       ACQUIRER BANK
              |                 |
              v                 v
          CARDHOLDER          MERCHANT
```

### **6.2.2 Cardholder**

The cardholder is the individual or authorized entity using the payment credential.

Responsibilities include:

- Protecting card credentials.
- Authenticating transactions when required.
- Maintaining sufficient funds or available credit.
- Reporting unauthorized activity.
- Complying with cardholder agreements.

### **6.2.3 Issuer**

The issuer is the financial institution that issues the card and manages the cardholder's financial relationship.

Issuer responsibilities include:

- Card issuance.
- Customer identification and verification.
- Card activation and lifecycle management.
- Authorization decisions.
- Available balance or credit checks.
- Fraud detection.
- Cardholder account management.
- Statement generation.
- Dispute processing.
- Card blocking and replacement.

### **6.2.4 Merchant**

The merchant is the business accepting payment for goods or services.

Merchant responsibilities include:

- Accepting valid payment instruments.
- Using approved acceptance infrastructure.
- Protecting cardholder information.
- Submitting transaction records.
- Handling refunds.
- Maintaining transaction evidence.
- Reconciling sales and settlements.

### **6.2.5 Acquirer**

The acquirer provides merchant acquiring services.

Acquirer responsibilities include:

- Merchant onboarding.
- Merchant underwriting.
- Merchant account management.
- POS terminal provisioning.
- Transaction processing.
- Authorization routing.
- Clearing submission.
- Merchant settlement.
- Chargeback management.
- Merchant risk monitoring.

### **6.2.6 The card scheme**

The card scheme establishes the rules and technical arrangements governing transactions across its network.

Examples include:

- Visa.
- Mastercard.
- American Express.
- Discover.
- UnionPay.

Scheme responsibilities may include:

- Network participation rules.
- Transaction messaging specifications.
- Interchange arrangements.
- Clearing services.
- Dispute and chargeback rules.
- Brand standards.
- Security requirements.
- Certification programs.
- Network monitoring.

Not every card network follows an identical four-party model. Some arrangements combine issuing and network functions.

## **6.3 — Issuing and Acquiring: Two Sides of Card Processing**

Card processing has two major operational domains.

**Issuing:** Managing cardholders and the cards they use.

**Acquiring:** Managing merchants and the transactions they accept.

These systems interact through card networks and associated processing infrastructure.

### **6.3.1 Issuing architecture**

```
             CARDHOLDER
                  |
                  v
              CARD / APP
                  |
                  v
             ISSUER CHANNEL
                  |
                  v
          ISSUER PROCESSOR
                  |
        +---------+---------+
        |         |         |
        v         v         v
      Card     Account    Fraud
    Management  System   Engine
        |         |         |
        +---------+---------+
                  |
                  v
           ISSUER DECISION
                  |
                  v
          APPROVE / DECLINE
```

### **6.3.2 Acquiring architecture**

```
                MERCHANT
                    |
                    v
               POS / GATEWAY
                    |
                    v
              ACQUIRER SYSTEM
                    |
          +---------+---------+
          |         |         |
          v         v         v
       Merchant  Terminal   Risk
       Management Management Engine
          |         |         |
          +---------+---------+
                    |
                    v
              ROUTING ENGINE
                    |
                    v
               CARD NETWORK
```

### **6.3.3 Issuing versus acquiring**

| Dimension                | Issuing                               | Acquiring                             |
| ------------------------ | ------------------------------------- | ------------------------------------- |
| Customer                 | Cardholder                            | Merchant                              |
| Primary relationship     | Cardholder agreement                  | Merchant agreement                    |
| Main credential          | Payment card                          | Merchant and terminal identifiers     |
| Core system              | Card management system                | Merchant management system            |
| Financial responsibility | Cardholder account or credit facility | Merchant settlement obligations       |
| Authorization            | Issuer decision                       | Transaction acceptance and forwarding |
| Risk focus               | Cardholder and transaction fraud      | Merchant and acceptance risk          |
| Settlement               | Issuer-side obligations               | Merchant-side settlement              |

An organization may operate both issuing and acquiring businesses, but their operational responsibilities and financial records must remain clearly defined.

## **6.4 — Card Schemes and Payment Networks**

A card scheme is a network arrangement that enables issuing and acquiring participants to exchange payment transactions under common rules.

### **6.4.1 Global card networks**

[Acolchado Todo Hogar - Materiales para tapicería y decoración](https://images.openai.com/static-rsc-4/B5NFAzxCnUqeVjPFgw4v-ZD3xDYXBNj0yt_rn4JgpEKut7iZCG_c7QWlH8Lm2sZXG8vs4zby6lDmV_SRnRD6PJ1xPEa2npTt5Lw2ORdZF8iY8heoDe-mO-QUY47XD2uGk0f4sqZO4EHtzZv8VwXUzNUKz7ZI_txZaDg5BfHAsHU?purpose=inline)

**Visa**

Global card network providing payment network services and associated products.

Official website: [visa.com](https://www.visa.com/?utm_source=chatgpt.com)

[What Is the Law of Proximity & Why Does it Matter in UX Design?](https://images.openai.com/static-rsc-4/XF0x6m4fv7yuknTWfOjeHTvF39bHOI6hQB4DdkzAzSVMOOzv4B5hesG02ti1auPuBwJwm_QZY6xhMUVyd_LGbg5-sUCr-U9rQj2RcsbR0rbDsWzpadNBc4HCqoTu1NX1uQCMvZtBP_ZM6lNZTIjOCdJG0H4eqH8or8xQJ5MMcAs?purpose=inline)

**Mastercard**

Payment network supporting card-based transactions and related payment services.

Official website: [mastercard.com](https://www.mastercard.com/?utm_source=chatgpt.com)

[Ping Source Global Inc](https://images.openai.com/static-rsc-4/-16X6N9yTa-478O1qfPdVtZ4D7ArVMJEJLLnlqiXDNpzEydI-fMuSt3v4Y_AYoEdyORLq_1Hs8WH05SqrrBs34bk3XCkT5kVgnWMrSzcS6I3U0UTR9zkRL7M3OymTU5HpbD3ALTKdufKthq6xXHOVBZpMVJ--S_jLD5m3PiceeU?purpose=inline)

**American Express**

Operates a payment network and financial services business, including arrangements that can combine issuing and network functions.

Official website: [americanexpress.com](https://www.americanexpress.com/?utm_source=chatgpt.com)

[Grand-Hôtel du Cap-Ferrat, A Four Seasons Hotel (Saint-Jean-Cap-Ferrat) | Destination Côte d’Azur France – Le Site officiel](https://images.openai.com/static-rsc-4/uMdjxK5z8FznPddqy9J9673mBzOsoid0mREcE_Xq6gmZ3kSlJ16Pn8lFi__MNbHAzeKAInG4uxzn1UmGRo_kvVp6fiEq6l5mu0W3TDJbusx0vq65Smu7vp7Q51w3rTjCWY0MLvcoxlX1VsgT8qxiyWIUzUH9l3fCeuHG4QssOs8?purpose=inline)

**UnionPay**

International payment card network with significant presence in China and international markets.

Official website: [unionpayintl.com](https://www.unionpayintl.com/?utm_source=chatgpt.com)

### **6.4.2 Domestic card networks**

Domestic card networks operate within a country's payment ecosystem and may provide:

- Domestic card issuance.
- Merchant acceptance.
- ATM interoperability.
- POS interoperability.
- Domestic transaction routing.
- Local settlement arrangements.
- Reduced dependence on international network routing.

For Nepal, examples of relevant domestic or locally operated payment-network arrangements include SCT and NepalPay-related infrastructure.

Their precise institutional roles, products, and current interoperability arrangements should be distinguished rather than assumed to be identical.

### **6.4.3 Domestic versus international routing**

A domestic card transaction may be routed through a domestic switch or network when the card, terminal, acquirer, and issuer participate in a compatible arrangement.

An international card transaction may be routed through the relevant international scheme.

```
DOMESTIC TRANSACTION

POS
 |
 v
ACQUIRER
 |
 v
DOMESTIC SWITCH
 |
 v
DOMESTIC ISSUER


INTERNATIONAL TRANSACTION

POS
 |
 v
ACQUIRER
 |
 v
INTERNATIONAL SCHEME
 |
 v
ISSUER PROCESSOR
 |
 v
ISSUER
```

Routing is determined by scheme participation, card product, acceptance configuration, regulatory arrangements, and network rules.

## **6.5 — Card Numbering: PAN, BIN/IIN, and Card Identification**

Payment cards use structured identifiers that allow processing systems to identify the relevant account and routing context.

### **6.5.1 PAN — Primary Account Number**

The PAN is the primary card number used to identify a payment card account or credential within the relevant payment system.

A conventional PAN consists of:

- Issuer Identification Number (IIN).
- Individual account-identifying portion.
- Check digit.

Historically, the first six digits were commonly called the BIN. Modern standards support an eight-digit IIN allocation model as well.

### **6.5.2 Illustrative PAN structure**

```
4 123456 789012 3456
| |      |      |
| |      |      +---- Check digit
| |      |
| |      +----------- Account-identifying portion
| |
| +------------------ IIN / BIN allocation
|
+-------------------- Major industry identifier
```

This is a conceptual illustration, not a valid card number.

Actual PAN length and structure vary by network and applicable specification.

### **6.5.3 IIN/BIN**

The Issuer Identification Number identifies the issuer or card-program allocation context according to the relevant numbering arrangements.

Common engineering uses include:

- Issuer identification.
- Card-product identification.
- Routing decisions.
- Domestic versus international classification.
- Debit versus credit product classification where available.
- Card-program analytics.

Do not assume that a fixed six-digit prefix is sufficient for all modern BIN-related operations.

### **6.5.4 Luhn algorithm**

The Luhn algorithm is a checksum method used to detect certain card-number transcription errors.

It does not prove that a card is genuine, active, authorized, or valid for a payment.

For a number with digits \\(d_1, d_2, \ldots, d_n\\), starting from the rightmost digit, alternate digits are doubled. If a doubled result exceeds 9, subtract 9.

The checksum is valid when:

\\[ \left(\sum\_{i=1}^{n} d_i'\right) \bmod 10 = 0 \\]

where \\(d_i'\\) represents the appropriately transformed digit.

### **6.5.5 Other card data**

| Field                | Meaning                                         |
| -------------------- | ----------------------------------------------- |
| PAN                  | Primary Account Number                          |
| Expiry date          | Card validity end date                          |
| Cardholder name      | Name associated with card                       |
| Service code         | Card-service usage information where applicable |
| CVV/CVC              | Card verification value or code                 |
| Track data           | Magnetic-stripe data                            |
| EMV application data | Data used by chip payment applications          |
| Payment token        | Substitute payment credential                   |

Sensitive authentication data and stored account data must be handled according to applicable PCI DSS requirements. Sensitive authentication data must not be retained after authorization, even if encrypted, subject to the specific PCI DSS rules and limited exceptions.

## **6.6 — Card Lifecycle Management**

A payment card is not simply generated and permanently activated. It follows a controlled lifecycle.

### **6.6.1 Card lifecycle**

```
        CUSTOMER ONBOARDING
                 |
                 v
           CARD APPLICATION
                 |
                 v
            CARD APPROVAL
                 |
                 v
             CARD ISSUANCE
                 |
                 v
          PERSONALIZATION
                 |
                 v
           CARD DELIVERY
                 |
                 v
              ACTIVATION
                 |
                 v
              ACTIVE
                 |
       +---------+---------+
       |         |         |
       v         v         v
    BLOCKED   EXPIRED   REPLACED
       |         |         |
       +---------+---------+
                 |
                 v
             TERMINATED
```

### **6.6.2 Issuing lifecycle operations**

A Card Management System (CMS) commonly supports:

- Card application.
- Card product selection.
- PAN assignment.
- Card personalization.
- PIN management.
- Card activation.
- Card blocking.
- Card unblocking.
- Replacement.
- Renewal.
- Expiry.
- Card cancellation.
- Limit management.
- Channel controls.
- Transaction restrictions.

### **6.6.3 Card status model**

| Status                  | Meaning                             |
| ----------------------- | ----------------------------------- |
| CREATED                 | Card record exists                  |
| PENDING_PERSONALIZATION | Awaiting card production            |
| ISSUED                  | Card has been issued                |
| INACTIVE                | Not yet activated                   |
| ACTIVE                  | Eligible for permitted transactions |
| TEMPORARILY_BLOCKED     | Temporarily restricted              |
| PERMANENTLY_BLOCKED     | Permanently restricted              |
| EXPIRED                 | Validity period ended               |
| REPLACED                | Superseded by another card          |
| CLOSED                  | Card relationship terminated        |

A real card-management platform will often require additional statuses and reason codes.

### **6.6.4 Card replacement**

Replacement may be required because of:

- Loss.
- Theft.
- Damage.
- Suspected compromise.
- Expiry.
- Product migration.
- Customer request.

Replacement should preserve the relationship between old and new card records without treating them as the same physical credential.

## **6.7 — Card Management System (CMS)**

The Card Management System manages the issuer's card portfolio.

It is distinct from a general Core Banking System, although the two must exchange relevant information.

### **6.7.1 CMS architecture**

```
                 ISSUER BANK
                      |
                      v
              CARD MANAGEMENT SYSTEM
                      |
       +--------------+--------------+
       |              |              |
       v              v              v
    Card          Card Product     Cardholder
    Records       Configuration    Association
       |              |              |
       +--------------+--------------+
                      |
          +-----------+-----------+
          |                       |
          v                       v
      PIN SERVICES           LIMIT SERVICES
          |                       |
          +-----------+-----------+
                      |
                      v
               ISSUER PROCESSOR
                      |
                      v
              AUTHORIZATION ENGINE
```

### **6.7.2 CMS and CBS integration**

The CMS may require information from the CBS about:

- Customer identity.
- Account relationship.
- Account status.
- Available balance.
- Product eligibility.
- Transaction restrictions.
- Customer lifecycle events.

The CBS may receive information from card processing about:

- Card transactions.
- Holds.
- Posting instructions.
- Fees.
- Reversals.
- Settlement-related postings.

### **6.7.3 Critical design principle**

The CMS and CBS should not independently maintain conflicting authoritative versions of the same financial fact.

For example, the CMS may maintain a card's status, while the CBS maintains the underlying deposit account's financial balance.

An authorization engine must evaluate both card-level and account-level eligibility where required.

## **6.8 — Merchant Management System**

An acquiring institution requires a Merchant Management System (MMS) to manage merchant relationships and acceptance infrastructure.

### **6.8.1 Merchant onboarding**

```
           MERCHANT APPLICATION
                    |
                    v
              KYC / KYB
                    |
                    v
            RISK ASSESSMENT
                    |
                    v
           BUSINESS VALIDATION
                    |
                    v
            MERCHANT APPROVAL
                    |
                    v
             MERCHANT RECORD
                    |
                    v
           TERMINAL / API SETUP
                    |
                    v
            PAYMENT ACTIVATION
```

KYC refers to customer identification processes. KYB refers to business verification and due diligence.

### **6.8.2 Merchant data model**

A merchant record may include:

| Field              | Description                      |
| ------------------ | -------------------------------- |
| Merchant ID        | Internal merchant identifier     |
| Legal name         | Registered legal entity          |
| Trading name       | Customer-facing business name    |
| MCC                | Merchant Category Code           |
| Address            | Registered or operating address  |
| Settlement account | Destination for merchant payouts |
| Merchant status    | Operational state                |
| Acquirer ID        | Acquiring institution            |
| Risk category      | Merchant risk classification     |
| Contract           | Commercial and acceptance terms  |

### **6.8.3 MID — Merchant ID**

The Merchant ID identifies a merchant within an acquiring or processing environment.

It may be used for:

- Transaction identification.
- Merchant reporting.
- Settlement.
- Risk controls.
- Routing.
- Reconciliation.

A MID is not necessarily globally unique across all acquirers or networks.

### **6.8.4 MCC — Merchant Category Code**

An MCC classifies the merchant's business activity.

It is used in:

- Scheme rules.
- Interchange calculations.
- Risk assessment.
- Merchant analytics.
- Cardholder controls.
- Transaction restrictions.

The MCC is typically represented as a four-digit category code under the applicable scheme conventions.

### **6.8.5 Merchant hierarchy**

Large merchant organizations may have multiple locations, branches, terminals, and sub-merchants.

```
              MERCHANT GROUP
                    |
          +---------+---------+
          |                   |
          v                   v
      MERCHANT A          MERCHANT B
          |                   |
      +---+---+           +---+---+
      |       |           |       |
      v       v           v       v
     MID 1   MID 2        MID 3   MID 4
      |       |           |       |
      v       v           v       v
     TID     TID         TID     TID
```

The actual hierarchy depends on the acquirer's merchant model.

## **6.9 — Terminal Identification: TID and POS Management**

A Terminal ID (TID) identifies a payment acceptance terminal within a merchant/acquirer environment.

A terminal may be:

- Traditional POS.
- Android POS.
- mPOS.
- SoftPOS device.
- ATM.
- Unattended payment terminal.
- E-commerce terminal or logical acceptance endpoint.

### **6.9.1 MID and TID relationship**

```
MERCHANT
   |
   v
  MID
   |
   +------------------+
   |                  |
   v                  v
 TID-001            TID-002
   |                  |
   v                  v
 POS DEVICE        ANDROID POS
```

### **6.9.2 Terminal registration information**

A terminal management system may maintain:

- TID.
- MID.
- Acquirer identifier.
- Terminal serial number.
- Device model.
- Firmware version.
- Application version.
- Security profile.
- Supported payment applications.
- Communication configuration.
- Key-management state.
- Terminal lifecycle status.

A TID is a logical payment-system identifier, whereas a device serial number identifies physical hardware. They must not be confused.

## **6.10 — Card Payment Processing Architecture**

A card payment involves several processing layers. Understanding these layers helps distinguish the responsibilities of terminals, gateways, switches, processors, and financial institutions.

### **6.10.1 Acquirer-side processing**

The acquirer-side platform receives payment requests from merchants and acceptance devices.

Its responsibilities may include:

- Merchant identification.
- Terminal identification.
- Transaction validation.
- Message normalization.
- Routing.
- Risk assessment.
- Authorization forwarding.
- Response handling.
- Transaction recording.
- Clearing preparation.
- Merchant settlement.

### **6.10.2 Issuer-side processing**

The issuer-side platform receives authorization requests and determines whether the transaction should be approved.

Its responsibilities may include:

- Card validation.
- Card status checking.
- Account identification.
- Available balance or credit checking.
- Transaction limit enforcement.
- PIN and authentication verification where applicable.
- Fraud detection.
- Authorization decision.
- Authorization response generation.
- Hold management.

### **6.10.3 End-to-end architecture**

```
                  CARDHOLDER
                      |
                      v
                  CARD / NFC
                      |
                      v
                 POS TERMINAL
                      |
                      v
             TERMINAL APPLICATION
                      |
                      v
               ACQUIRER HOST
                      |
                      v
              ACQUIRER PROCESSOR
                      |
                      v
                PAYMENT SWITCH
                      |
                      v
                  CARD SCHEME
                      |
                      v
                ISSUER PROCESSOR
                      |
             +--------+--------+
             |        |        |
             v        v        v
           CMS       CBS     FRAUD
             |        |        |
             +--------+--------+
                      |
                      v
               AUTHORIZATION
                   DECISION
                      |
                      v
                RESPONSE PATH
                      |
                      v
                 POS TERMINAL
```

The actual architecture may have fewer or more components. For example, an acquirer may operate its own switch, or a third-party processor may provide several processing functions.

## **6.11 — Card Transaction Authorization**

Authorization is the process through which an issuer or an authorized decision-making system evaluates a payment request.

An approved authorization generally indicates that the transaction is permitted under the decision made at that time. It does not, by itself, mean that final clearing and settlement have occurred.

### **6.11.1 Authorization sequence**

```
CARDHOLDER
    |
    v
MERCHANT PURCHASE
    |
    v
POS TERMINAL
    |
    v
ACQUIRER
    |
    v
CARD NETWORK
    |
    v
ISSUER PROCESSOR
    |
    v
ISSUER AUTHORIZATION ENGINE
    |
    +--------------------+
    |                    |
    v                    v
 APPROVE               DECLINE
    |                    |
    +---------+----------+
              |
              v
       RESPONSE ROUTING
              |
              v
         POS TERMINAL
              |
              v
        MERCHANT RESULT
```

### **6.11.2 Authorization checks**

An issuer authorization engine may evaluate:

| Check                 | Purpose                                             |
| --------------------- | --------------------------------------------------- |
| Card validity         | Verify card or credential eligibility               |
| Card status           | Check active, blocked, expired, or restricted state |
| Account status        | Check linked financial account                      |
| Available funds       | Determine available deposit balance                 |
| Available credit      | Determine remaining credit facility                 |
| Transaction limits    | Enforce amount and frequency restrictions           |
| Merchant restrictions | Apply merchant-category or acceptance restrictions  |
| Country restrictions  | Enforce geographic controls                         |
| Authentication        | Validate required authentication evidence           |
| Fraud score           | Evaluate transaction risk                           |
| Cryptogram validation | Validate applicable EMV transaction cryptography    |

The exact decision rules depend on the issuer, card product, network, and transaction type.

### **6.11.3 Approval and decline**

An authorization response generally contains:

- Response code.
- Transaction reference.
- Authorization identification where approved.
- Relevant network or processor data.
- Additional response information where supported.

The POS should display an appropriate result to the merchant and cardholder.

A technical response from an intermediary is not automatically proof of issuer approval. The terminal and acquiring system must interpret the authoritative transaction response according to the applicable protocol.

### **6.11.4 Authorization holds**

An approved authorization may reserve funds or credit.

For a debit card:

```
AVAILABLE BALANCE = 20,000

AUTHORIZATION = 3,000

AVAILABLE BALANCE AFTER HOLD = 17,000
```

The hold may later be:

- Captured through clearing.
- Partially captured.
- Adjusted.
- Reversed.
- Released through expiry or another permitted mechanism.

The issuer must track authorization state separately from final posted transactions.

## **6.12 — Online, Offline, and Stand-In Authorization**

Card payment authorization can operate under different decision models.

### **6.12.1 Online authorization**

The terminal sends the transaction through the acquiring and network infrastructure to an issuer-side authorization system.

The issuer returns the decision.

Advantages:

- Current account information.
- Centralized risk controls.
- Updated card status.
- Real-time authorization rules.
- Centralized transaction monitoring.

Disadvantages:

- Dependence on network availability.
- Additional communication latency.
- Potential timeout and uncertain-outcome conditions.

### **6.12.2 Offline authorization**

Some EMV transaction profiles support offline approval or offline decline decisions performed by the card and terminal.

The decision is made using the applicable card and terminal risk-management rules.

Offline approval does not mean the issuer has performed a real-time balance check.

### **6.12.3 Stand-in processing**

Stand-in processing occurs when an authorized network or processor makes a decision on behalf of an issuer under predefined rules because the issuer is unavailable or cannot be reached.

The applicable network rules determine:

- Whether stand-in is permitted.
- Eligible transaction types.
- Amount limits.
- Risk controls.
- Card restrictions.
- Authorization response behavior.
- Subsequent issuer reconciliation.

### **6.12.4 Comparison**

| Dimension               | Online             | Offline                | Stand-in                          |
| ----------------------- | ------------------ | ---------------------- | --------------------------------- |
| Decision maker          | Issuer-side system | Card/terminal          | Authorized network or processor   |
| Issuer connectivity     | Normally required  | Not necessarily        | Issuer unavailable or unreachable |
| Current account balance | May be checked     | Usually unavailable    | May be unavailable                |
| Risk controls           | Issuer rules       | EMV and terminal rules | Preconfigured network rules       |
| Final settlement        | Separate process   | Separate process       | Separate process                  |

## **6.13 — Authorization Message Routing**

A payment switch determines where a transaction message should be forwarded.

Routing decisions may use:

- BIN/IIN.
- Card scheme.
- Issuer identifier.
- Acquirer identifier.
- Merchant identifier.
- Terminal identifier.
- Transaction type.
- Processing code.
- Domestic or international classification.
- Network availability.
- Routing configuration.
- Regulatory restrictions.

### **6.13.1 Routing architecture**

```
                 INCOMING REQUEST
                        |
                        v
                 MESSAGE VALIDATION
                        |
                        v
                 EXTRACT ROUTING DATA
                        |
                        v
                  ROUTING ENGINE
                        |
             +----------+----------+
             |          |          |
             v          v          v
         DOMESTIC    VISA RAIL   MASTERCARD
          SWITCH                  RAIL
             |          |          |
             +----------+----------+
                        |
                        v
                DESTINATION HOST
```

### **6.13.2 Routing table example**

| Condition                           | Destination                    |
| ----------------------------------- | ------------------------------ |
| Domestic card, participating issuer | Domestic switch                |
| Visa card                           | Visa network connection        |
| Mastercard card                     | Mastercard network connection  |
| Unsupported issuer                  | Configured fallback or decline |
| Invalid card range                  | Reject or investigate          |
| Network unavailable                 | Controlled exception handling  |

This is an illustrative routing policy. Actual routing is governed by network participation, contracts, technical specifications, and applicable regulations.

### **6.13.3 Routing priority**

A routing engine may use a prioritized rule structure:

```
1. Validate message structure
2. Validate merchant and terminal
3. Identify card range
4. Identify transaction type
5. Determine eligible network
6. Apply domestic routing rules
7. Apply network availability rules
8. Select destination
9. Forward request
10. Record routing decision
```

Every routing decision should be traceable.

A production switch should avoid relying on hardcoded BIN ranges scattered across source code. Routing configurations should be versioned, reviewed, tested, and auditable.

## **6.14 — Payment Processors**

A payment processor provides technical transaction-processing services for one or more participants.

A processor may be responsible for authorization messaging, transaction validation, clearing, settlement preparation, terminal connectivity, or other functions.

### **6.14.1 Issuer processor**

An issuer processor supports card issuing operations.

Typical capabilities:

- Authorization processing.
- Card validation.
- Account integration.
- PIN verification integration.
- Card lifecycle integration.
- Fraud controls.
- Authorization holds.
- Transaction posting instructions.
- Issuer reporting.

### **6.14.2 Acquirer processor**

An acquirer processor supports merchant acquiring operations.

Typical capabilities:

- POS connectivity.
- Merchant and terminal validation.
- Transaction acceptance.
- Routing.
- Authorization forwarding.
- Response processing.
- Clearing preparation.
- Settlement calculations.
- Merchant reporting.

### **6.14.3 Processor versus switch**

| Dimension           | Processor                                      | Switch                                       |
| ------------------- | ---------------------------------------------- | -------------------------------------------- |
| Primary role        | Transaction-processing services                | Message routing and exchange                 |
| Validation          | Often extensive                                | Usually includes message validation          |
| Business logic      | May include authorization and processing rules | May include routing and transaction logic    |
| Connectivity        | Participant and network integration            | Multiple network and participant connections |
| Financial functions | May support clearing and settlement            | Depends on implementation                    |
| Scope               | Can be issuer- or acquirer-specific            | Often connects multiple participants         |

The distinction is functional, not absolute. A modern payment platform may combine processing and switching in one integrated architecture.

## **6.15 — Interchange Fees**

Interchange is a financial transfer associated with certain card transactions, generally between the acquiring and issuing sides under the applicable network arrangements.

In a typical four-party model, interchange is commonly paid by the acquirer to the issuer.

It compensates for aspects of issuing-side participation and risk, according to the applicable scheme rules.

### **6.15.1 Simplified interchange flow**

```
          CARDHOLDER
               |
               v
            MERCHANT
               |
               v
           ACQUIRER
               |
               | Interchange
               v
             ISSUER
```

The merchant does not ordinarily send a separate interchange payment directly to the issuer. The fee is generally reflected in the acquiring economics and settlement arrangements.

### **6.15.2 Factors affecting interchange**

Depending on the scheme and jurisdiction, interchange may depend on:

- Card product.
- Debit or credit classification.
- Consumer or commercial card.
- Domestic or cross-border transaction.
- Merchant category.
- Card-present or card-not-present.
- Authentication method.
- Transaction qualification.
- Clearing data quality.
- Applicable regulatory caps.

### **6.15.3 Illustrative example**

Suppose a merchant processes a card purchase of NPR 10,000.

Assume an illustrative interchange rate of 1.5%.

\\[ \text{Interchange} = 10{,}000 \times 0.015 \\]

\\[ \text{Interchange} = NPR\ 150 \\]

This is only a mathematical example. It is not a statement of actual Nepalese or international interchange rates.

## **6.16 — Merchant Discount Rate (MDR)**

The Merchant Discount Rate is the fee charged to a merchant for card acceptance services under its acquiring agreement.

MDR may include several cost components.

Typical components include:

- Interchange.
- Scheme or network fees.
- Acquirer processing costs.
- Processor fees.
- Risk and operational costs.
- Acquirer margin.

### **6.16.1 Simplified MDR composition**

```
                  MERCHANT MDR
                       |
       +---------------+---------------+
       |               |               |
       v               v               v
  INTERCHANGE       SCHEME FEES    ACQUIRER COST
       |               |               |
       +---------------+---------------+
                       |
                       v
               ACQUIRER MARGIN
```

This is a conceptual cost model. Actual fee structures vary.

### **6.16.2 Example**

Suppose:

- Transaction amount: NPR 10,000.
- MDR: 2%.

\\[ \text{MDR} = 10{,}000 \times 0.02 \\]

\\[ \text{MDR} = NPR\ 200 \\]

Illustrative merchant proceeds before any other adjustments:

\\[ 10{,}000 - 200 = NPR\ 9{,}800 \\]

### **6.16.3 MDR versus interchange**

| Dimension     | MDR                                     | Interchange                               |
| ------------- | --------------------------------------- | ----------------------------------------- |
| Charged to    | Merchant                                | Generally acquiring side                  |
| Received by   | Acquirer or acquiring arrangement       | Issuer                                    |
| Purpose       | Merchant acceptance service             | Network-defined issuer/acquirer economics |
| Determined by | Merchant agreement and applicable rules | Network rules and applicable regulation   |
| Components    | May include multiple fees               | A specific inter-participant fee          |

MDR and interchange are related but not interchangeable concepts.

## **6.17 — Card Clearing**

Clearing is the process through which transaction information is exchanged, validated, calculated, and prepared for settlement.

Authorization and clearing are separate activities.

### **6.17.1 Authorization versus clearing**

**Authorization:** Determines whether the transaction is approved.

**Clearing:** Establishes the financial transaction information that participants use to calculate their obligations.

### **6.17.2 Clearing architecture**

```
              MERCHANT TRANSACTIONS
                       |
                       v
                ACQUIRER RECORDS
                       |
                       v
               CLEARING SUBMISSION
                       |
                       v
                SCHEME / NETWORK
                       |
                       v
                CLEARING VALIDATION
                       |
                       v
              INTER-PARTICIPANT TOTALS
                       |
                       v
              SETTLEMENT INSTRUCTIONS
```

### **6.17.3 Clearing activities**

- Transaction submission.
- Data validation.
- Duplicate detection.
- Transaction matching.
- Fee calculation.
- Interchange calculation.
- Adjustments.
- Rejection processing.
- Net obligation calculation.
- Settlement preparation.

### **6.17.4 Clearing data**

Clearing records may contain:

- Transaction identifier.
- Retrieval Reference Number (RRN).
- Authorization code.
- PAN or permitted tokenized representation.
- Transaction amount.
- Currency.
- Merchant identifier.
- Terminal identifier.
- MCC.
- Transaction date.
- Processing date.
- Fee data.
- Scheme-specific fields.

Data retention and protection requirements apply to the information handled throughout clearing.

## **6.18 — Card Settlement**

Settlement is the financial process through which the obligations generated by card transactions are discharged.

It is important to distinguish two related settlement activities:

1. Inter-participant settlement.
2. Merchant settlement.

### **6.18.1 Inter-participant settlement**

Issuers, acquirers, and other participants settle their financial obligations through the applicable network and settlement arrangements.

```
                 ISSUER
                    |
                    | Financial obligation
                    v
             SETTLEMENT SYSTEM
                    |
                    v
                 ACQUIRER
```

The exact settlement structure may involve net settlement, gross settlement, settlement banks, central-bank money, or other permitted arrangements.

### **6.18.2 Merchant settlement**

The acquirer calculates the merchant's payable amount and transfers the proceeds to the merchant's designated settlement account according to the merchant agreement.

```
            MERCHANT TRANSACTIONS
                     |
                     v
             ACQUIRER PROCESSING
                     |
                     v
              CLEARING RECORDS
                     |
                     v
            MERCHANT PAYABLE
                     |
                     v
              FEE DEDUCTIONS
                     |
                     v
             SETTLEMENT ENGINE
                     |
                     v
              MERCHANT BANK
                     |
                     v
             MERCHANT ACCOUNT
```

### **6.18.3 Merchant settlement example**

Suppose a merchant processes three transactions:

| Transaction     | Amount         |
| --------------- | -------------- |
| TXN-001         | NPR 5,000      |
| TXN-002         | NPR 3,000      |
| TXN-003         | NPR 2,000      |
| **Gross total** | **NPR 10,000** |

Assume:

- MDR: NPR 200.
- Other contractual deductions: NPR 50.
- Refunds and adjustments: NPR 0.

Then:

\\[ \text{Net Settlement} = 10{,}000 - 200 - 50 \\]

\\[ \text{Net Settlement} = NPR\ 9{,}750 \\]

The acquirer should maintain a detailed settlement breakdown so that the merchant can reconcile its sales against the payout.

## **6.19 — Card Transaction Financial Lifecycle**

A card transaction should be modeled as a lifecycle rather than a single `SUCCESS` flag.

### **6.19.1 Conceptual lifecycle**

```
        TRANSACTION INITIATED
                 |
                 v
             AUTHORIZATION
                 |
         +-------+-------+
         |               |
         v               v
      APPROVED         DECLINED
         |
         v
     AUTHORIZATION HOLD
         |
         v
     CLEARING SUBMISSION
         |
         v
     CLEARING VALIDATION
         |
         v
       PRESENTMENT
         |
         v
       SETTLEMENT
         |
         v
       POSTING / FINALIZATION
         |
         v
      RECONCILIATION
```

The ordering of clearing, posting, and settlement varies by network and issuer architecture. The diagram illustrates the major conceptual stages rather than imposing a universal processing sequence.

### **6.19.2 Important transaction references**

A robust card-processing system should preserve relationships among:

- Terminal transaction reference.
- Acquirer transaction reference.
- RRN.
- Authorization code.
- Network reference.
- Issuer transaction reference.
- Clearing reference.
- Settlement reference.
- Reversal reference.
- Refund reference.

A single transaction may have different identifiers across different systems.

### **6.19.3 Why reference mapping matters**

Suppose a merchant reports that a payment was deducted from a customer's account but the POS printed a timeout receipt.

An investigation may require:

1. Terminal transaction reference.
2. Acquirer transaction reference.
3. RRN.
4. Authorization response.
5. Issuer posting record.
6. Clearing record.
7. Reversal or adjustment status.

Without reference mapping, resolving transaction disputes becomes significantly harder.

## **6.20 — Card Transaction Types**

Card systems support multiple transaction types.

| Transaction type     | Description                                                       |
| -------------------- | ----------------------------------------------------------------- |
| Purchase             | Merchant payment for goods or services                            |
| Cash withdrawal      | Cash obtained through ATM or other permitted channel              |
| Balance inquiry      | Request to obtain account balance                                 |
| Refund               | Credit returned to cardholder                                     |
| Reversal             | Counteracting an eligible previous transaction                    |
| Pre-authorization    | Authorization before final capture                                |
| Completion / capture | Final submission of an authorized amount                          |
| Cash advance         | Credit-card cash transaction                                      |
| Recurring payment    | Repeated merchant-initiated payment under an arrangement          |
| Account verification | Limited transaction used to verify account or credential validity |

Not every scheme or processor supports all transaction types in the same way.

### **6.20.1 Purchase**

The ordinary merchant purchase transaction is initiated at the POS or online acceptance channel.

### **6.20.2 Pre-authorization and completion**

Common use cases include:

- Hotels.
- Car rentals.
- Fuel.
- Services where the final amount is unknown at the time of initial authorization.

A pre-authorization reserves an amount. Completion submits the final transaction amount under the relevant rules.

### **6.20.3 Refund**

A refund is a separate credit transaction associated with a previous purchase.

It should preserve the reference to the original purchase and should not be confused with an authorization reversal.

### **6.20.4 Reversal**

A reversal is used to undo or correct a previous transaction or authorization effect where permitted.

It may be initiated because of:

- Terminal timeout.
- Communication failure.
- Merchant cancellation.
- Processing error.
- Duplicate transaction detection.

The reversal must follow network and processor rules.

## **6.21 — Chargebacks and Card Disputes**

A chargeback is a scheme-governed process through which an issuer disputes a transaction with the acquiring side under defined reason codes and evidence requirements.

It is not the same as a refund.

### **6.21.1 Dispute lifecycle**

```
              CARDHOLDER
                   |
                   v
              DISPUTE FILED
                   |
                   v
                 ISSUER
                   |
                   v
             CHARGEBACK CASE
                   |
                   v
               ACQUIRER
                   |
                   v
                MERCHANT
                   |
                   v
              EVIDENCE REVIEW
                   |
             +-----+-----+
             |           |
             v           v
          ACCEPT       CONTEST
             |           |
             v           v
         FINANCIAL    REPRESENTMENT
         ADJUSTMENT       |
                         v
                  FURTHER REVIEW
```

The exact sequence, deadlines, evidence standards, and escalation mechanisms depend on scheme rules.

### **6.21.2 Common dispute categories**

- Fraudulent transaction.
- Cardholder does not recognize transaction.
- Duplicate processing.
- Incorrect amount.
- Goods or services not received.
- Goods or services not as described.
- Credit not processed.
- Processing error.
- Authorization-related dispute.

### **6.21.3 Evidence management**

An acquiring system should preserve appropriate evidence such as:

- Authorization details.
- Transaction timestamp.
- Merchant identity.
- Terminal identity.
- Receipt data.
- Order information.
- Delivery confirmation.
- Customer communication.
- Refund history.
- Applicable authentication evidence.

Evidence should be retained and shared only in accordance with applicable rules, privacy requirements, and security policies.

## **6.22 — E-Commerce Card Processing**

Card-not-present (CNP) transactions occur when the physical payment card is not presented directly to a merchant's payment terminal.

Examples include:

- E-commerce purchases.
- Mobile application purchases.
- Subscription payments.
- Mail-order and telephone-order transactions.
- Merchant-initiated recurring payments.

### **6.22.1 E-commerce architecture**

```
             CUSTOMER
                 |
                 v
          MERCHANT WEBSITE
                 |
                 v
          CHECKOUT APPLICATION
                 |
                 v
           PAYMENT GATEWAY
                 |
                 v
          ACQUIRER PROCESSOR
                 |
                 v
             CARD SCHEME
                 |
                 v
          ISSUER PROCESSOR
                 |
                 v
              ISSUER
```

### **6.22.2 Payment gateway responsibilities**

A gateway may provide:

- Merchant API integration.
- Payment session management.
- Transaction validation.
- Credential tokenization integration.
- 3-D Secure integration.
- Acquirer connectivity.
- Payment routing.
- Transaction status inquiry.
- Webhook notifications.
- Refund initiation.
- Merchant reporting.

A gateway is not necessarily the acquiring bank or the card network.

### **6.22.3 Card-present versus card-not-present**

| Dimension        | Card-present                                     | Card-not-present                               |
| ---------------- | ------------------------------------------------ | ---------------------------------------------- |
| Card interaction | Physical or supported contactless presentation   | Remote credential use                          |
| Typical channel  | POS                                              | Web or mobile                                  |
| EMV chip         | Common in contact transactions                   | Not directly used in ordinary browser checkout |
| Authentication   | EMV, PIN, contactless verification as applicable | 3-D Secure or other supported controls         |
| Fraud exposure   | Counterfeit and lost/stolen card risks           | Credential theft and remote fraud              |
| Terminal         | POS or compatible acceptance device              | Gateway and merchant application               |

### **6.22.4 3-D Secure**

3-D Secure (3DS) is a protocol family designed to support cardholder authentication in remote card transactions.

It allows merchants, issuers, and other participants to exchange authentication information.

A simplified flow:

```
CUSTOMER CHECKOUT
       |
       v
MERCHANT / 3DS REQUESTOR
       |
       v
3DS SERVER
       |
       v
DIRECTORY SERVER
       |
       v
ISSUER ACCESS CONTROL SERVER
       |
       +----------------------+
       |                      |
       v                      v
   FRICTIONLESS           CHALLENGE
   AUTHENTICATION        AUTHENTICATION
       |                      |
       +----------+-----------+
                  |
                  v
          AUTHENTICATION RESULT
                  |
                  v
          PAYMENT AUTHORIZATION
```

Authentication and authorization are separate processes.

A successful 3DS authentication does not automatically guarantee payment authorization.

### **6.22.5 Tokenized e-commerce payments**

A merchant can use a tokenization service to reduce the need to handle raw card credentials.

```
CUSTOMER
   |
   v
PAYMENT CREDENTIAL
   |
   v
TOKENIZATION SERVICE
   |
   v
PAYMENT TOKEN
   |
   v
MERCHANT / GATEWAY
   |
   v
PAYMENT PROCESSING
```

Tokenization can reduce the merchant's exposure to sensitive card data, but it does not automatically eliminate PCI DSS scope.

The actual scope depends on the integration architecture, system boundaries, access to cardholder data, and applicable assessment requirements.

## **6.23 — Card Security Architecture**

Card payment security involves several layers of protection.

These include:

1. Physical payment-card security.
2. EMV chip security.
3. PIN security.
4. Terminal security.
5. Network communication security.
6. HSM-backed cryptographic services.
7. Cardholder-data protection.
8. Merchant application security.
9. Issuer authorization security.
10. Operational monitoring and incident response.

### **6.23.1 Security architecture**

```
              PAYMENT CARD
                   |
                   v
             EMV / NFC SECURITY
                   |
                   v
              SECURE POS
                   |
                   v
             ENCRYPTED CHANNEL
                   |
                   v
              ACQUIRER SYSTEM
                   |
                   v
             HSM / KEY SERVICES
                   |
                   v
              ISSUER SYSTEM
                   |
                   v
            AUTHORIZATION ENGINE
```

### **6.23.2 Important security standards**

| Standard / framework | Main focus                                                             |
| -------------------- | ---------------------------------------------------------------------- |
| PCI DSS              | Protection of cardholder data environments                             |
| PCI PTS              | Security of payment transaction devices                                |
| PCI PIN Security     | PIN processing and management security                                 |
| PCI P2PE             | Protection of account data from capture to secure decryption           |
| PCI Secure Software  | Secure software development and maintenance                            |
| PCI 3DS              | Security requirements for 3-D Secure environments                      |
| EMVCo specifications | Chip, contactless, and payment technology specifications               |
| PCI MPoC             | Security framework for mobile payment acceptance on commercial devices |

These standards serve different purposes. Certification or compliance with one does not establish compliance with all the others.

### **6.23.3 PCI DSS considerations**

Card-processing environments should address:

- Network segmentation.
- Access control.
- Strong authentication.
- Secure configuration.
- Vulnerability management.
- Malware protection where applicable.
- Logging and monitoring.
- Cryptographic protection.
- Secure development.
- Incident response.
- Third-party service-provider management.
- Data retention and secure deletion.

The applicable PCI DSS version and assessment requirements should be verified against the current PCI Security Standards Council publications and the entity's assessment scope.

## **6.24 — Card Data Protection and PCI Scope**

Card data must be classified according to its sensitivity and the applicable payment-security requirements.

### **6.24.1 Cardholder data**

Common cardholder-data elements include:

- PAN.
- Cardholder name.
- Expiration date.
- Service code.

### **6.24.2 Sensitive authentication data**

Examples include:

- Full track data.
- Card verification codes or values.
- PIN data.
- PIN blocks.

Sensitive authentication data has strict storage restrictions. It must not be retained after authorization, even if encrypted, except where a narrowly defined applicable requirement permits it.

### **6.24.3 Data minimization**

A payment system should avoid collecting card information that it does not need.

```
              CUSTOMER
                  |
                  v
             PAYMENT FORM
                  |
                  v
          SECURE PAYMENT COMPONENT
                  |
                  v
            TOKENIZATION / GATEWAY
                  |
                  v
          MERCHANT APPLICATION
                  |
                  v
          NON-SENSITIVE REFERENCE
```

The merchant application should retain a transaction reference rather than unnecessary raw payment credentials.

### **6.24.4 PCI scope reduction**

Potential scope-reduction approaches include:

- Hosted payment fields.
- Redirect-based checkout.
- Validated point-to-point encryption solutions.
- Tokenization.
- Network segmentation.
- Isolation of sensitive payment components.
- Restricted administrative access.

These approaches require correct implementation and assessment. A payment gateway does not automatically remove the merchant from PCI DSS obligations.

## **6.25 — Card Processing Data Models**

A modern card-processing platform should maintain a clear distinction between cardholders, cards, merchants, terminals, transactions, authorizations, and settlement records.

### **6.25.1 Core domain entities**

```
CARDHOLDER
    |
    v
CARD ACCOUNT
    |
    v
CARD CREDENTIAL
    |
    v
AUTHORIZATION

MERCHANT
    |
    v
MERCHANT ACCOUNT
    |
    v
TERMINAL
    |
    v
TRANSACTION

AUTHORIZATION
    |
    v
CLEARING RECORD
    |
    v
SETTLEMENT RECORD
```

### **6.25.2 Suggested database entities**

| Entity                  | Responsibility                      |
| ----------------------- | ----------------------------------- |
| cardholders             | Cardholder records                  |
| card_accounts           | Financial card account relationship |
| cards                   | Issued card records                 |
| card_products           | Card product configuration          |
| issuers                 | Issuing institution information     |
| acquirers               | Acquiring institution information   |
| merchants               | Merchant records                    |
| merchant_accounts       | Acquiring merchant accounts         |
| terminals               | POS and acceptance device records   |
| card_schemes            | Scheme configuration                |
| authorization_requests  | Authorization request records       |
| authorization_responses | Issuer/network decisions            |
| transactions            | Transaction master records          |
| clearing_records        | Clearing information                |
| settlement_records      | Settlement information              |
| transaction_events      | Transaction lifecycle events        |
| reversals               | Reversal relationships              |
| refunds                 | Refund records                      |
| disputes                | Chargeback and dispute cases        |

### **6.25.3 Why separate authorization and transaction records?**

A transaction may have:

- An original authorization.
- A partial authorization.
- An incremental authorization.
- Multiple clearing or completion events.
- A reversal.
- A refund.
- A dispute.

Combining all of these into one mutable transaction row makes financial history difficult to reconstruct.

A better design models the transaction as an aggregate with related, independently traceable events.

## **6.26 — Card Transaction State Machine**

A card-processing platform should define its transaction state transitions explicitly.

### **6.26.1 Simplified state machine**

```
              CREATED
                 |
                 v
          AUTHORIZATION_PENDING
                 |
          +------+------+
          |             |
          v             v
       APPROVED       DECLINED
          |
          v
      AUTHORIZED
          |
          v
    CLEARING_PENDING
          |
          v
       CLEARED
          |
          v
     SETTLEMENT_PENDING
          |
          v
       SETTLED
          |
          v
     RECONCILED
```

Exceptional paths:

```
AUTHORIZED
    |
    +----> REVERSAL_PENDING
    |             |
    |             v
    |          REVERSED
    |
    +----> EXPIRED
    |
    +----> PARTIALLY_CAPTURED
    |
    +----> DISPUTED
```

This is a conceptual model. A real processor must support scheme-specific lifecycle states and distinguish authorization, clearing, posting, and settlement events.

### **6.26.2 State-transition rules**

Examples:

| Current state         | Event                    | Permitted next state  |
| --------------------- | ------------------------ | --------------------- |
| CREATED               | Authorization submitted  | AUTHORIZATION_PENDING |
| AUTHORIZATION_PENDING | Approval received        | AUTHORIZED            |
| AUTHORIZATION_PENDING | Decline received         | DECLINED              |
| AUTHORIZED            | Clearing submitted       | CLEARING_PENDING      |
| CLEARING_PENDING      | Clearing accepted        | CLEARED               |
| CLEARED               | Settlement confirmed     | SETTLED               |
| SETTLED               | Reconciliation completed | RECONCILED            |
| AUTHORIZED            | Valid reversal           | REVERSAL_PENDING      |
| REVERSAL_PENDING      | Reversal confirmed       | REVERSED              |

A transaction-state engine should reject invalid transitions rather than relying on application clients to maintain correct status.

### **6.26.3 Event-driven architecture**

A payment platform can publish transaction events such as:

```
CardAuthorizationRequested
CardAuthorizationApproved
CardAuthorizationDeclined
CardReversalRequested
CardReversalConfirmed
CardClearingSubmitted
CardClearingAccepted
CardSettlementCompleted
CardTransactionReconciled
```

Consumers may include:

- Merchant notification service.
- Ledger service.
- Fraud monitoring.
- Reconciliation engine.
- Reporting platform.
- Customer notification service.

Event delivery should be designed for retries, duplicate messages, ordering limitations, and idempotent consumption.

## **6.27 — Payment Switch Design for Card Ecosystems**

A payment switch is one of the central components in card-processing infrastructure.

It connects participants, validates messages, identifies destinations, and manages transaction exchange.

### **6.27.1 Logical architecture**

```
                INBOUND CONNECTIONS
                         |
         +---------------+---------------+
         |               |               |
         v               v               v
       POS           GATEWAY         BANK HOST
         |               |               |
         +---------------+---------------+
                         |
                         v
                  COMMUNICATION LAYER
                         |
                         v
                   MESSAGE PARSER
                         |
                         v
                 MESSAGE VALIDATION
                         |
                         v
                 TRANSACTION ENGINE
                         |
              +----------+----------+
              |                     |
              v                     v
        ROUTING ENGINE         RISK ENGINE
              |                     |
              +----------+----------+
                         |
                         v
                 DESTINATION CONNECTOR
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      DOMESTIC         SCHEME A       SCHEME B
       SWITCH
```

### **6.27.2 Switch responsibilities**

- Connection management.
- Protocol parsing.
- Message validation.
- Transaction identification.
- Routing.
- Timeout management.
- Response mapping.
- Duplicate detection.
- Reversal handling.
- Network health monitoring.
- Transaction persistence.
- Audit logging.
- Reconciliation support.

### **6.27.3 Performance requirements**

A production card switch should be designed around:

- Predictable latency.
- High throughput.
- Low error rates.
- Connection resilience.
- Horizontal scalability where appropriate.
- Controlled backpressure.
- Bounded resource usage.
- High availability.
- Observability.
- Transaction durability.

A switch should not report a transaction as successfully completed merely because it successfully forwarded a message.

The business outcome must be derived from the appropriate authoritative response or later status resolution.

## **6.28 — Card Payment APIs and ISO 8583 Integration**

Card-processing platforms frequently use ISO 8583 for financial transaction messaging.

A REST API may be used between merchant systems and a gateway, while ISO 8583 is used between payment-processing participants.

### **6.28.1 Multi-protocol architecture**

```
           MERCHANT APPLICATION
                    |
                    v
                 HTTPS API
                    |
                    v
              PAYMENT GATEWAY
                    |
                    v
              INTERNAL MODEL
                    |
                    v
               ISO 8583 ADAPTER
                    |
                    v
              ACQUIRER SWITCH
                    |
                    v
               CARD NETWORK
```

### **6.28.2 Why use an internal canonical model?**

Different payment networks may use different message profiles, field definitions, encodings, and processing rules.

An internal transaction model can separate business logic from external protocol implementation.

Example:

```
PaymentTransaction
    transaction_id
    amount
    currency
    transaction_type
    merchant_id
    terminal_id
    card_reference
    authorization_reference
    processing_status
    routing_destination
```

An adapter translates between this internal model and the relevant external message format.

### **6.28.3 ISO 8583 adapter responsibilities**

- Message construction.
- Bitmap generation.
- Data-element mapping.
- Field encoding.
- Message parsing.
- Response-code mapping.
- MAC generation or validation where applicable.
- Network-specific profile handling.
- Protocol error management.

A generic ISO 8583 implementation is not automatically compatible with every network. Network-specific profiles and certification requirements matter.

## **6.29 — Issuing and Acquiring Ledger Architecture**

Financial accounting differs between the issuing and acquiring sides.

### **6.29.1 Issuer-side accounting**

Suppose a debit-card purchase of NPR 2,000 is authorized and later posted.

A simplified issuer-side posting may be:

| Account                    | Debit     | Credit    |
| -------------------------- | --------- | --------- |
| Customer Deposit Liability | 2,000     | —         |
| Card Settlement Payable    | —         | 2,000     |
| **Total**                  | **2,000** | **2,000** |

The issuer's exact accounting entries depend on its settlement arrangements, scheme accounting, and internal accounting policies.

### **6.29.2 Acquirer-side accounting**

Suppose the acquirer receives NPR 2,000 of merchant transaction value and records a merchant settlement obligation.

A simplified example:

| Account                     | Debit     | Credit    |
| --------------------------- | --------- | --------- |
| Card Settlement Receivable  | 2,000     | —         |
| Merchant Settlement Payable | —         | 2,000     |
| **Total**                   | **2,000** | **2,000** |

If an MDR of NPR 40 is recognized:

| Account                     | Debit  | Credit |
| --------------------------- | ------ | ------ |
| Merchant Settlement Payable | 40     | —      |
| Acquiring Fee Revenue       | —      | 40     |
| **Total**                   | **40** | **40** |

The resulting merchant payable is NPR 1,960, before other adjustments.

### **6.29.3 Financial separation**

An acquiring platform should distinguish:

- Transaction amount.
- Interchange.
- Scheme fees.
- Processing fees.
- Merchant discount.
- Merchant payable.
- Settlement receivable.
- Settlement payable.
- Refunds.
- Chargeback liabilities.

These are distinct financial concepts and should not be compressed into a single `net_amount` field.

## **6.30 — Fraud and Risk Management in Card Ecosystems**

Card payment fraud can occur at multiple points in the ecosystem.

A secure architecture must consider risks affecting cardholders, merchants, terminals, acquiring institutions, issuing institutions, and payment networks.

### **6.30.1 Common card fraud categories**

| Fraud category         | Description                                                                           |
| ---------------------- | ------------------------------------------------------------------------------------- |
| Lost/stolen card fraud | Unauthorized use of a lost or stolen card                                             |
| Counterfeit card fraud | Use of compromised or duplicated card credentials                                     |
| Card-not-present fraud | Unauthorized remote card transactions                                                 |
| Account takeover       | Unauthorized access to a cardholder's account                                         |
| Merchant fraud         | Abuse of merchant acquiring privileges                                                |
| Terminal compromise    | Manipulation or compromise of payment acceptance devices                              |
| Application fraud      | Fraudulent card applications                                                          |
| Transaction laundering | Concealing prohibited activity through payment transactions                           |
| Friendly fraud         | Disputes involving transactions the cardholder may have participated in or authorized |

### **6.30.2 Fraud detection architecture**

```
             TRANSACTION REQUEST
                     |
                     v
               RULE ENGINE
                     |
                     v
             VELOCITY CHECKS
                     |
                     v
             RISK SCORING
                     |
          +----------+----------+
          |          |          |
          v          v          v
       Device     Merchant   Cardholder
       Signals     Risk       History
          |          |          |
          +----------+----------+
                     |
                     v
               RISK DECISION
                     |
          +----------+----------+
          |          |          |
          v          v          v
        ALLOW      REVIEW      DECLINE
```

### **6.30.3 Risk signals**

A fraud engine may evaluate:

- Transaction amount.
- Transaction frequency.
- Geographic location.
- Merchant category.
- Card-present or card-not-present status.
- Device reputation.
- Historical behavior.
- Failed authentication attempts.
- Velocity patterns.
- Unusual transaction sequences.
- Known compromised credentials.
- Merchant risk profile.

### **6.30.4 Velocity controls**

Velocity controls limit the frequency or cumulative value of transactions within a defined period.

Example:

```
Rule:
Maximum 5 transactions within 10 minutes.

Observed:
Transaction 1
Transaction 2
Transaction 3
Transaction 4
Transaction 5
Transaction 6

Result:
Transaction 6 triggers the configured risk rule.
```

The system should distinguish a hard decline from a risk alert or additional authentication requirement.

## **6.31 — Card Scheme Fees and Financial Economics**

Card payments involve several economic relationships.

The merchant pays for acceptance services, the issuer and acquirer participate in network economics, and the scheme may charge network-related fees.

### **6.31.1 Main financial components**

| Component        | Description                                         |
| ---------------- | --------------------------------------------------- |
| MDR              | Merchant acceptance fee                             |
| Interchange      | Inter-participant fee, generally acquirer to issuer |
| Scheme fee       | Network-related fee                                 |
| Processor fee    | Processing service charge                           |
| Gateway fee      | Gateway service charge                              |
| Terminal rental  | Payment device service charge                       |
| Chargeback fee   | Fee associated with dispute handling                |
| Cross-border fee | Applicable cross-border processing fee              |

Not all fees apply to every transaction.

### **6.31.2 Example transaction economics**

Assume a merchant processes NPR 20,000.

Illustrative assumptions:

| Component                            | Rate  | Amount  |
| ------------------------------------ | ----- | ------- |
| Merchant discount                    | 2.00% | NPR 400 |
| Interchange                          | 1.20% | NPR 240 |
| Scheme fee                           | 0.10% | NPR 20  |
| Acquirer residual before other costs | 0.70% | NPR 140 |

The calculation:

\\[ 20{,}000 \times 0.02 = NPR\ 400 \\]

\\[ 400 - 240 - 20 = NPR\ 140 \\]

The NPR 140 is not necessarily the acquirer's final profit. Additional processing, infrastructure, risk, operational, and contractual costs may apply.

These are hypothetical rates for demonstrating the financial model, not actual scheme tariffs or Nepalese MDR regulations.

## **6.32 — Card Ecosystem Operations and Reconciliation**

Card processing requires continuous reconciliation across multiple systems.

A transaction may appear differently in:

- POS terminal records.
- Acquirer switch records.
- Issuer authorization records.
- Network clearing records.
- Issuer account records.
- Merchant settlement records.
- General Ledger entries.

### **6.32.1 Reconciliation model**

```
                 POS RECORDS
                     |
                     v
              ACQUIRER RECORDS
                     |
                     v
              NETWORK RECORDS
                     |
                     v
              ISSUER RECORDS
                     |
                     v
               LEDGER RECORDS
                     |
                     v
             SETTLEMENT RECORDS
                     |
                     v
             RECONCILIATION ENGINE
                     |
           +---------+---------+
           |                   |
           v                   v
        MATCHED             EXCEPTIONS
           |                   |
           v                   v
        REPORTING          INVESTIGATION
```

### **6.32.2 Reconciliation controls**

A card-processing platform should support:

- Transaction-level matching.
- Amount matching.
- Currency matching.
- Reference matching.
- Date and processing-window matching.
- Duplicate detection.
- Missing-record identification.
- Fee validation.
- Settlement validation.
- Reversal matching.
- Refund matching.
- Exception assignment.
- Investigation history.
- Controlled adjustment.

### **6.32.3 Operational example**

Suppose the acquirer records a purchase of NPR 3,000 as approved, but the issuer's financial posting record contains NPR 0.

Possible explanations include:

- Authorization was approved but clearing never arrived.
- Clearing was rejected.
- A reversal was processed.
- Issuer posting is delayed.
- Transaction references were mismatched.
- An operational failure occurred.

A reconciliation engine should identify the discrepancy rather than silently assuming that an approval equals a completed payment.

## **6.33 — Card Ecosystem in Nepal**

Nepal's card ecosystem operates through banks, financial institutions, acquiring arrangements, domestic payment infrastructure, and international payment networks.

Relevant organizations and services include:

- Nepal Rastra Bank.
- Nepal Clearing House Limited.
- SCT.
- NepalPay.
- Visa.
- Mastercard.

### **6.33.1 Nepal-focused card infrastructure**

A Nepal-focused card-processing platform may need to integrate:

- Domestic issuer banks.
- Domestic acquiring institutions.
- International scheme connections.
- Domestic routing infrastructure.
- POS and ATM fleets.
- Card management platforms.
- HSM infrastructure.
- Settlement banks.
- Merchant management systems.
- Reconciliation systems.

### **6.33.2 Practical engineering considerations**

When building a card switch or processor for the Nepalese environment, account for:

1. Domestic versus international card identification.
2. Domestic routing and interoperability.
3. Issuer and acquirer participant configuration.
4. NPR financial processing.
5. Card and terminal certification.
6. Merchant settlement arrangements.
7. Scheme-specific message profiles.
8. PCI DSS and applicable device-security requirements.
9. NRB regulatory requirements.
10. Domestic operational and dispute-handling procedures.

Do not assume that all domestic card transactions must use the same network or that every domestic transaction follows identical clearing and settlement arrangements.

## **6.34 — Practical Engineering Project: Build a Miniature Card Processing Platform**

**Project:** Design a simplified card acquiring and issuing platform with a transaction switch.

The objective is to integrate the concepts from this chapter into one coherent architecture.

### **6.34.1 Functional requirements**

The system should support:

**Issuing functions**

- Cardholder management.
- Card issuance records.
- Card status management.
- Account association.
- Authorization decisions.
- Transaction limits.
- Authorization holds.
- Transaction history.

**Acquiring functions**

- Merchant management.
- MID management.
- Terminal registration.
- POS transaction acceptance.
- Authorization forwarding.
- Transaction reporting.
- Merchant settlement calculation.

**Switching functions**

- ISO 8583 message parsing.
- Message validation.
- Routing.
- Timeout management.
- Reversal processing.
- Response handling.
- Transaction persistence.

**Financial functions**

- Double-entry accounting.
- Interchange calculation.
- MDR calculation.
- Merchant payable.
- Settlement records.
- Reconciliation.

### **6.34.2 Proposed architecture**

```
                     CARDHOLDER
                         |
                         v
                      POS / ATM
                         |
                         v
                  TERMINAL MANAGER
                         |
                         v
                   ACQUIRER HOST
                         |
                         v
                  PAYMENT SWITCH
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      DOMESTIC        VISA          MASTERCARD
       ROUTING       CONNECTOR       CONNECTOR
          |              |              |
          +--------------+--------------+
                         |
                         v
                   ISSUER PROCESSOR
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
         CMS            CBS          FRAUD ENGINE
          |              |              |
          +--------------+--------------+
                         |
                         v
                  AUTHORIZATION
                         |
                         v
                   RESPONSE PATH


              FINANCIAL PROCESSING
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
       CLEARING       SETTLEMENT    RECONCILIATION
          |              |              |
          +--------------+--------------+
                         |
                         v
                     GENERAL LEDGER
```

### **6.34.3 Suggested technology stack**

| Component                     | Technology                                           |
| ----------------------------- | ---------------------------------------------------- |
| POS application               | C / Embedded C / Rust                                |
| Switch core                   | Rust                                                 |
| Issuer API                    | Python / Django REST                                 |
| Merchant API                  | Python / Django REST                                 |
| Financial ledger              | PostgreSQL                                           |
| Transaction coordination      | Redis                                                |
| Messaging                     | Kafka or another suitable messaging platform         |
| Secure cryptographic services | HSM integration                                      |
| Protocol implementation       | ISO 8583 library or controlled custom implementation |
| Monitoring                    | Prometheus and Grafana                               |
| Logging                       | Structured JSON logs                                 |
| Testing                       | Pytest, integration testing, simulators              |
| Deployment                    | Linux, Docker, controlled production orchestration   |

### **6.34.4 Suggested project phases**

1. **Phase 1 — Domain modeling**

   Define cardholders, issuers, acquirers, merchants, MIDs, TIDs, cards, transactions, and settlement entities.
2. **Phase 2 — Issuer simulation**

   Implement card validation, account checks, limits, authorization decisions, and holds.
3. **Phase 3 — Acquirer simulation**

   Implement merchant registration, terminal registration, POS transaction intake, and merchant configuration.
4. **Phase 4 — Payment switch**

   Implement transaction parsing, validation, routing, response mapping, and timeout handling.
5. **Phase 5 — ISO 8583 integration**

   Implement a controlled message profile and test with a simulator before considering external certification.
6. **Phase 6 — Financial accounting**

   Implement balanced journals, MDR, interchange, merchant payables, and settlement records.
7. **Phase 7 — Security and reliability**

   Add cryptographic service integration, idempotency, access controls, observability, and recovery mechanisms.
8. **Phase 8 — Reconciliation**

   Build matching, exception identification, and investigation workflows.

### **6.34.5 Essential test scenarios**

| Test                                    | Expected behavior                        |
| --------------------------------------- | ---------------------------------------- |
| Valid card purchase                     | Approved and traceable                   |
| Expired card                            | Declined                                 |
| Blocked card                            | Declined                                 |
| Insufficient funds                      | Declined                                 |
| Invalid EMV cryptogram                  | Rejected according to applicable rules   |
| Duplicate request                       | No duplicate financial posting           |
| Issuer timeout                          | Outcome remains uncertain until resolved |
| Approved transaction with lost response | Status inquiry or controlled recovery    |
| Reversal                                | Correctly linked to original transaction |
| Partial capture                         | Correct remaining authorization amount   |
| Merchant settlement                     | Correct net amount                       |
| Duplicate clearing record               | Detected and handled                     |
| Settlement mismatch                     | Reconciliation exception generated       |
| Database failure                        | No partial journal posting               |
| Switch restart                          | Transaction state recoverable            |

Use simulators and test credentials in a controlled environment. Do not connect experimental systems to live payment networks or production cardholder data.

## **6.35 — Advanced Topics and Research Directions**

Card payment ecosystems continue to evolve beyond traditional plastic-card authorization.

Important areas include:

### **6.35.1 Network tokenization**

Network tokenization reduces exposure of the underlying PAN and supports controlled credential use across digital channels.

### **6.35.2 Click to Pay and streamlined checkout**

Modern remote-payment experiences increasingly use standardized checkout and credential-management capabilities to reduce friction while retaining security controls.

### **6.35.3 Account updater services**

Card account updater services can help participating merchants obtain updated credential information when a card is replaced or renewed, subject to applicable scheme and consent arrangements.

### **6.35.4 Cloud-based payment processing**

Cloud infrastructure can support scalable payment services, but financial processing requires strong controls over:

- Data residency.
- Encryption.
- Network segmentation.
- HSM integration.
- Key custody.
- Availability.
- Recovery.
- Regulatory obligations.

### **6.35.5 Real-time fraud intelligence**

Machine learning can assist with:

- Transaction anomaly detection.
- Behavioral analysis.
- Merchant risk scoring.
- Device risk analysis.
- Account takeover detection.
- Fraud network discovery.

Models must be monitored for false positives, false negatives, drift, and operational explainability.

### **6.35.6 Programmable payment infrastructure**

Modern payment platforms increasingly use:

- API-driven issuing.
- API-driven acquiring.
- Embedded finance.
- Tokenized credentials.
- Event-driven processing.
- Real-time authorization services.
- Distributed fraud intelligence.
- Automated reconciliation.

The central engineering challenge remains unchanged: preserve financial correctness, security, traceability, and operational resilience while improving speed and interoperability.

## **6.36 — Chapter 06 Knowledge Checklist**

### **Card ecosystem foundations**

- Explain the four-party model.
- Distinguish cardholder, issuer, merchant, and acquirer.
- Understand card scheme responsibilities.
- Distinguish issuing and acquiring.
- Understand domestic and international card networks.

### **Card identification and lifecycle**

- Explain PAN and IIN/BIN.
- Understand the Luhn checksum.
- Distinguish cardholder, card account, and card credential.
- Understand CMS architecture.
- Understand card issuance, activation, blocking, and replacement.
- Understand MID, TID, and MCC.

### **Processing architecture**

- Explain issuer and acquirer processing.
- Understand authorization.
- Distinguish online, offline, and stand-in authorization.
- Understand payment-switch routing.
- Distinguish processors, switches, and gateways.
- Understand ISO 8583 integration.

### **Financial operations**

- Explain interchange.
- Explain MDR.
- Understand clearing and settlement.
- Distinguish inter-participant and merchant settlement.
- Understand authorization holds.
- Understand refunds, reversals, and chargebacks.
- Understand issuing and acquiring accounting.
- Design reconciliation workflows.

### **Security and risk**

- Understand EMV and contactless security.
- Understand PCI DSS, PTS, PIN, and P2PE.
- Understand cardholder data and sensitive authentication data.
- Understand 3-D Secure.
- Understand tokenization.
- Understand card fraud categories.
- Understand transaction risk scoring.
- Understand terminal and merchant security.

### **Engineering**

- Design a card-processing domain model.
- Implement a transaction state machine.
- Design a payment switch.
- Handle transaction timeouts.
- Implement idempotent processing.
- Integrate financial ledger posting.
- Design merchant settlement.
- Implement reconciliation and exception handling.

# **Chapter 06 — Progress**

**Volume III — Fintech and Payment Systems Engineering**

# **6 / 24**

**25% volume completion**

6 completed · 18 remaining

**Completed chapters**

1. Foundations of Money, Finance, and Payment Systems
2. Evolution and History of Financial Systems and Payments
3. Financial Institutions, Participants, and Payment Ecosystem
4. Payment Instruments, Channels, and Transaction Models
5. Banking Systems, Core Banking, and Financial Ledgers
6. Card Payment Ecosystems: Issuing, Acquiring, and Schemes

**Next — Chapter 07: POS Terminals, Payment Devices, and Acceptance Infrastructure**

Chapter 07 will focus on payment acceptance hardware and software, including traditional POS, Android POS, mPOS, SoftPOS, ATMs, unattended terminals, terminal architecture, hardware components, operating systems, firmware, secure boot, device identity, terminal applications, communication protocols, device provisioning, and payment-terminal fleet management. It will connect the embedded-systems engineering concepts from Volume II with the payment-processing architecture developed in this volume.&#x20;