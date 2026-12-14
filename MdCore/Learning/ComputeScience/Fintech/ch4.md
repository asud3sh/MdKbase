# **Chapter 04 — Payment Instruments, Channels, and Transaction Models**

**Volume III — Fintech and Payment Systems Engineering**

Payment systems support multiple ways of transferring monetary value. These methods differ in how transactions are initiated, authenticated, authorized, processed, cleared, and settled.

A payment card, mobile wallet, QR code, bank transfer, and cash transaction may all be used to purchase the same product, but their underlying financial and technical architectures are fundamentally different.

This chapter examines the major payment instruments, acceptance channels, transaction models, and processing mechanisms used throughout modern financial infrastructure.

## **4.1 — Understanding Payment Instruments**

A payment instrument is a mechanism through which a payer initiates or authorizes a payment.

Examples include:

- Cash.
- Debit cards.
- Credit cards.
- Prepaid cards.
- Virtual cards.
- Bank transfer instructions.
- Electronic money.
- Mobile wallets.
- Payment tokens.
- Cheques.
- Direct debit mandates.

A payment instrument should be distinguished from:

1. The underlying monetary value.
2. The payment channel.
3. The processing infrastructure.
4. The settlement mechanism.

For example:

- A debit card is a payment instrument.
- A POS terminal is an acceptance device.
- ISO 8583 may be used as a transaction messaging format.
- A payment switch may route the transaction.
- An interbank settlement arrangement may discharge financial obligations.

These are different architectural layers.

## **4.2 — Classification of Payment Instruments**

Payment instruments can be classified by the underlying financial arrangement.

**Payment instrument classification**

**Physical instruments**

Cash, cheques, paper payment orders.

**Card-based instruments**

Debit, credit, prepaid, virtual and commercial cards.

**Account-based instruments**

Bank transfers, direct debits, instant payments.

**Stored-value instruments**

Electronic money, prepaid balances, stored-value wallets.

**Tokenized and device-based instruments**

Network payment tokens, mobile wallets, wearable payment credentials.

The categories can overlap. For example, a mobile wallet may store a tokenized debit-card credential or maintain an electronic-money balance.

## **4.3 — Cash Payments**

[Nepal Currency,नेपाल में नोट फाड़ने या लिखने पर होगी सजा, लगेगा जुर्माना - nepal to imprison, fine those writing on currency notes - Asian countries News - Navbharat Times](https://images.openai.com/static-rsc-4/WN4pheEFx05vqMAyNJVzrdrCbu8qSGdKuGZmWlHq17PHvqgO61RYWqTj_LFdJ2yhbdeY47BCE1qAtzniM_FzC1efkTJ1Um8fwQm65TsfFeSbD-euEkSnKUTZ1MjCejsRcFpeYoYiWhhldbfYodVyI-zCa9X6oIYA-XWa4sXYBEQ?purpose=inline)

[Paying cash](https://images.openai.com/static-rsc-4/aGsjslAYmG_l-QAx70y9rLj1DCg-IZtMgWsAW4gzFh56IwfTVsX9h-95TY_8Dt6twNTRcW1QCdKempTfvfDno9MlMBo83y2NJ1H_s7f4pE83KoLI27_A7PdWgBPCXn9edk7EkCrIyfvDe7Trvrw2WqBgOOnpBc1lJQ2z3o1VilPFs-ApjzjJc7wVG6pLT8wt?purpose=inline)

[MUNBYN IMC51 Money Counter Machine with LCD Display](https://images.openai.com/static-rsc-4/EMftKbzM09kjiGmsVW-h2Ry7XugRi-F9M5xkcpGh6uxGx-05QC7jxYw34inkD9nFExHruZuSosyNiipPpJP5PgEA1GWDjULVTciGHVZ86dUDK01-BIKzTm6BUl6gUC0uLu0ShwdZRE84ylmT42WlSw9onKlJ1_TaKXQQ7rk2BBc?purpose=inline)

6

Cash is a physical monetary instrument, typically issued under the authority of a country's monetary system.

### **4.3.1 Cash transaction model**

```
       PAYER
         |
         | Physical currency
         v
       PAYEE
         |
         v
   Payment obligation fulfilled
```

### **4.3.2 Characteristics**

- Immediate physical transfer.
- No electronic network required for the transfer itself.
- No card authorization infrastructure.
- Physical custody and handling.
- Counterfeit and theft risks.
- Limited remote-payment capability.
- Difficult automated transaction traceability.

### **4.3.3 Cash versus digital payments**

| Dimension                 | Cash                             | Digital payment                                         |
| ------------------------- | -------------------------------- | ------------------------------------------------------- |
| Physical handling         | Required                         | Usually not required                                    |
| Electronic infrastructure | Not required for direct exchange | Required                                                |
| Immediate confirmation    | Physical receipt or acceptance   | System response                                         |
| Traceability              | Often limited                    | Usually electronically recorded                         |
| Remote payment            | Difficult                        | Supported                                               |
| Settlement                | Physical transfer of currency    | Depends on financial arrangement                        |
| Failure modes             | Loss, theft, counterfeit         | Technical, operational, financial and security failures |

Cash remains important even in highly digital economies.

## **4.4 — Debit Cards**

[Debit | Visa](https://images.openai.com/static-rsc-4/4HE9ekE7T2L-Mhf2qgbKFxB4fbtmYfnSgmZ9nJpyNmov0Qw3uRmPPpGhiRXZnOcoRuUdB7PybxzAD1uW9-2XfGYPDa3Ctm-rJbbOxYcU4o4vfhMU50nYukD8_rCBTyERP250MFbAud4tO--qUH5IhSo4z0Af1_b9Y8EvL112w1g?purpose=inline)

[visa.be](https://www.visa.be/nl_BE/run-uw-bedrijf/tools-voor-het-kleinbedrijf/betalingstechnologie/debit.html?utm_source=chatgpt.com)

A debit card is a payment instrument generally linked to a customer's deposit account.

When the customer makes a purchase, the transaction is evaluated under the issuer's authorization rules and applicable network arrangements.

### **4.4.1 Debit card architecture**

```
CARDHOLDER
    |
    v
DEBIT CARD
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
CUSTOMER ACCOUNT
```

### **4.4.2 Transaction characteristics**

- Usually associated with a deposit account.
- Authorization may involve available balance checks.
- May require PIN, signature, or another supported verification method.
- Can support contact and contactless transactions.
- May operate through domestic or international card networks.

### **4.4.3 Available balance versus ledger balance**

A critical distinction in debit-card processing is the difference between:

**Ledger balance:** The recorded account balance.

**Available balance:** The amount available for spending after considering applicable holds, pending transactions, limits, and other restrictions.

For example:

| Item               | Amount     |
| ------------------ | ---------- |
| Ledger balance     | NPR 20,000 |
| Existing holds     | NPR 3,000  |
| Other restrictions | NPR 1,000  |
| Available balance  | NPR 16,000 |

A debit-card authorization may reduce the available balance before final clearing and posting, depending on the issuer's accounting model.

## **4.5 — Credit Cards**

[Desde hoy subiría costo de créditos de consumo y tarjetas, ¿cuál es el punto de quiebre? | TU-DINERO | GESTIÓN](https://images.openai.com/static-rsc-4/aGhZ4t4urH6XNg2ZVZfWJPD5X1e4wfcPRhfpoAgpTHwXbW8fi3qusg7COAp55Ro2_4PcGmN3huhEkh9vmh28VRbBLgtaEWL3lPRXljZEW-VnCCAxDPvEDeH-fBoWvLz1YlaAU2ViE2qT_l20y4qoB77RPRxmEvay50JFXh6nbbE?purpose=inline)

[gestion.pe](https://gestion.pe/tu-dinero/desde-hoy-subiria-costo-de-creditos-de-consumo-y-tarjetas-cual-es-el-punto-de-quiebre-noticia/?utm_source=chatgpt.com)

A credit card allows a cardholder to make purchases using a credit facility provided by the issuer.

Unlike a conventional debit transaction, the payment does not necessarily depend on the customer's current deposit balance.

### **4.5.1 Credit card model**

```
             ISSUER
                |
                v
          Credit Facility
                |
                v
            CARDHOLDER
                |
                v
             PURCHASE
                |
                v
        Issuer Records Debt
                |
                v
          Billing Cycle
                |
                v
          Repayment
```

### **4.5.2 Credit-card transaction lifecycle**

1. Cardholder initiates a purchase.
2. Merchant submits the authorization request.
3. Issuer evaluates the account and credit facility.
4. Issuer approves or declines.
5. An approved amount may be reserved against available credit.
6. Transaction enters clearing.
7. The issuer posts the transaction.
8. The cardholder receives a statement.
9. The cardholder makes repayment.

### **4.5.3 Credit-card financial concepts**

| Concept           | Explanation                                      |
| ----------------- | ------------------------------------------------ |
| Credit limit      | Maximum permitted credit exposure                |
| Available credit  | Remaining available credit                       |
| Statement balance | Amount shown on the billing statement            |
| Minimum payment   | Minimum amount required by the agreement         |
| Due date          | Deadline for required payment                    |
| Interest          | Financing charge under applicable terms          |
| Cash advance      | Cash obtained through a credit facility          |
| Reversal          | Transaction adjustment or cancellation mechanism |

### **4.5.4 Debit versus credit**

| Dimension            | Debit card                                | Credit card                       |
| -------------------- | ----------------------------------------- | --------------------------------- |
| Funding source       | Deposit account                           | Credit facility                   |
| Customer liability   | Normally linked to account funds          | Credit obligation                 |
| Authorization        | Balance, limits, risk                     | Credit availability, limits, risk |
| Repayment cycle      | Not typically a separate billing cycle    | Usually periodic billing          |
| Interest             | Generally not charged as revolving credit | May apply under credit agreement  |
| Financial accounting | Deposit liability decreases               | Credit receivable increases       |

The exact authorization and posting behavior varies by product and institution.

## **4.6 — Prepaid Cards**

A prepaid card provides access to value funded in advance.

It may be issued as:

- Reloadable prepaid card.
- Non-reloadable prepaid card.
- Gift card.
- Travel card.
- Payroll card.
- Corporate expense card.

### **4.6.1 Prepaid architecture**

```
CUSTOMER / ORGANIZATION
          |
          v
     LOAD VALUE
          |
          v
   PREPAID ACCOUNT
          |
          v
     PAYMENT CARD
          |
          v
    MERCHANT PAYMENT
          |
          v
   PREPAID BALANCE UPDATE
```

### **4.6.2 Prepaid versus debit versus credit**

| Dimension        | Debit                     | Credit              | Prepaid                                 |
| ---------------- | ------------------------- | ------------------- | --------------------------------------- |
| Primary funding  | Deposit account           | Credit facility     | Prefunded value                         |
| Available amount | Account availability      | Credit availability | Remaining prepaid balance               |
| Issuer exposure  | Deposit account liability | Credit exposure     | Prepaid or stored-value obligation      |
| Reloading        | Account funding           | Credit repayment    | Depends on product                      |
| Typical use      | Everyday banking          | Credit purchases    | Controlled or purpose-specific spending |

Prepaid products may have special regulatory, safeguarding, expiry, and customer-identification requirements.

## **4.7 — Virtual Cards and Tokenized Cards**

Virtual cards are card credentials that may exist without a conventional physical card.

They are often used in:

- E-commerce.
- Corporate payments.
- Subscription payments.
- Temporary purchasing credentials.
- Expense management.
- Digital wallet provisioning.

### **4.7.1 Virtual card architecture**

```
       CUSTOMER / BUSINESS
                |
                v
        VIRTUAL CARD PLATFORM
                |
                v
         CARD CREDENTIAL
                |
                v
         PAYMENT GATEWAY
                |
                v
          CARD NETWORK
                |
                v
              ISSUER
```

### **4.7.2 Tokenization**

Tokenization replaces an original sensitive credential with a substitute token under a controlled system.

A simplified flow:

```
Original Card Credential
          |
          v
     Token Service
          |
          v
     Payment Token
          |
          v
    Merchant / Device
          |
          v
     Token Validation
          |
          v
    Authorized Processing
```

Tokenization may reduce exposure of the original PAN, but the token's security depends on the tokenization architecture, domain controls, mapping infrastructure, and transaction validation.

### **4.7.3 Important tokenization terms**

- PAN — Primary Account Number.
- Payment token — Substitute credential used under a tokenization arrangement.
- Token Requestor — Entity requesting a token.
- Token Service Provider — Entity managing token lifecycle services.
- Token Domain — Defined usage context for a token.
- Token Assurance — Information about the confidence or verification associated with provisioning, according to the applicable system.

Tokenization is not equivalent to encryption. Encryption transforms data using cryptographic keys; tokenization substitutes one identifier for another through a controlled mapping or token system.

## **4.8 — Cheques and Paper-Based Payment Orders**

Cheques remain relevant in some business and institutional environments.

A cheque instructs a financial institution to pay a specified amount from the drawer's account, subject to validation and applicable rules.

### **Cheque transaction lifecycle**

```
DRAWER
  |
  v
ISSUES CHEQUE
  |
  v
PAYEE DEPOSITS CHEQUE
  |
  v
COLLECTING BANK
  |
  v
CHEQUE CLEARING
  |
  v
PAYING BANK
  |
  v
VALIDATION
  |
  v
PAYMENT OR RETURN
```

Important operational controls include:

- Signature verification.
- Account status.
- Available funds.
- Stop-payment instructions.
- Cheque image integrity.
- Duplicate detection.
- Clearing deadlines.
- Return reasons.
- Fraud detection.

A cheque is not equivalent to an immediate electronic transfer. Its processing and settlement depend on the applicable clearing arrangements.

## **4.9 — Account-to-Account Payments**

Account-to-account (A2A) payments transfer value between financial accounts.

They may be initiated through:

- Mobile banking.
- Internet banking.
- Branch banking.
- Corporate treasury platforms.
- Payment APIs.
- QR payment applications.
- Instant payment interfaces.

### **4.9.1 Basic A2A architecture**

```
              PAYER
                |
                v
         BANK A APPLICATION
                |
                v
          PAYMENT API
                |
                v
         PAYMENT SYSTEM
                |
                v
             BANK B
                |
                v
             PAYEE
```

### **4.9.2 A2A payment characteristics**

- Account-based transfer.
- No physical card necessarily required.
- May use real-time or deferred processing.
- Can support domestic and cross-border transfers.
- Requires account identification and authorization.
- May use clearing and settlement infrastructure.

### **4.9.3 Common account identifiers**

Depending on the payment system:

- Account number.
- IBAN.
- Bank identifier.
- Branch identifier.
- Routing number.
- Mobile number mapped to an account.
- Alias or proxy identifier.

An alias is not necessarily the actual account identifier. A mapping service may resolve it to the appropriate destination account.

## **4.10 — Direct Debit and Standing Instructions**

Direct debit allows an authorized payee or collecting institution to initiate a debit against a payer's account under a valid mandate.

Examples include:

- Utility bills.
- Insurance premiums.
- Loan repayments.
- Subscription payments.
- Recurring service payments.

### **4.10.1 Direct debit model**

```
              CUSTOMER
                  |
                  v
             MANDATE
                  |
                  v
               PAYEE
                  |
                  v
          COLLECTION REQUEST
                  |
                  v
             BANK / RAIL
                  |
                  v
            PAYER ACCOUNT
                  |
                  v
           DEBIT / REJECTION
```

### **4.10.2 Direct debit versus standing instruction**

| Dimension     | Direct debit                         | Standing instruction                       |
| ------------- | ------------------------------------ | ------------------------------------------ |
| Initiation    | Payee or collecting institution      | Payer's bank under customer instruction    |
| Amount        | May vary according to mandate        | Often fixed or rule-defined                |
| Frequency     | Defined by collection arrangement    | Defined by customer instruction            |
| Authorization | Mandate                              | Standing payment instruction               |
| Typical use   | Utility and subscription collections | Scheduled transfers and recurring payments |

Exact terminology and legal requirements vary between jurisdictions.

## **4.11 — Electronic Money and Stored-Value Wallets**

Electronic money is a digitally stored monetary value represented by a claim on an issuer, subject to the applicable legal definition and regulatory framework.

A wallet may hold:

- Electronic money.
- A prepaid balance.
- A representation of a bank account.
- Payment credentials.
- Tokenized card credentials.
- A combination of these.

### **4.11.1 Stored-value wallet architecture**

```
             CUSTOMER
                 |
                 v
           WALLET APP
                 |
                 v
          WALLET BACKEND
                 |
        +--------+--------+
        |                 |
        v                 v
   Wallet Ledger      Identity / Risk
        |
        v
  Payment Processing
        |
        v
  Bank / Payment Network
        |
        v
  Merchant / Beneficiary
```

### **4.11.2 Wallet ledger considerations**

A wallet system should maintain:

- Customer wallet identity.
- Available balance.
- Ledger balance.
- Transaction history.
- Pending transactions.
- Holds or reservations.
- Refunds.
- Reversals.
- Limits.
- Reconciliation records.

A wallet balance must be backed by a well-defined financial and operational arrangement. It should not be treated as an arbitrary application variable.

## **4.12 — Payment Channels**

A payment channel describes the interface or environment through which a payment is initiated or accepted.

Common channels include:

1. Physical POS.
2. E-commerce.
3. Mobile applications.
4. Internet banking.
5. ATM.
6. QR acceptance.
7. SoftPOS.
8. Agent banking.
9. Branch banking.
10. Corporate banking APIs.

### **4.12.1 Channel comparison**

| Channel           | Main interface            | Typical technology                                       |
| ----------------- | ------------------------- | -------------------------------------------------------- |
| POS               | Physical terminal         | EMV, contactless, ISO 8583                               |
| E-commerce        | Website or app            | APIs, TLS, 3-D Secure                                    |
| Mobile banking    | Banking application       | REST APIs, authentication                                |
| ATM               | Self-service machine      | Card interfaces, secure PIN entry                        |
| QR                | Scanned or displayed code | QR specification, payment APIs                           |
| SoftPOS           | Commercial mobile device  | NFC, secure software, MPoC requirements where applicable |
| Agent banking     | Agent interface           | Banking APIs, authentication                             |
| Corporate banking | Business systems          | APIs, files, ISO 20022 or proprietary formats            |

A channel does not necessarily define the underlying payment rail.

For example, a mobile banking application may initiate an account transfer through an instant payment rail or a conventional bank transfer system.

## **4.13 — POS Payments: Contact and Contactless**

Physical POS acceptance is a major part of card-payment infrastructure.

### **4.13.1 Contact EMV**

A contact chip card is inserted into a compatible terminal.

The card and terminal exchange application data through the chip interface.

Typical functions include:

- Application selection.
- Data processing.
- Card authentication.
- Cardholder verification.
- Terminal risk management.
- Transaction cryptogram generation.
- Online authorization.

### **4.13.2 Contactless EMV**

A contactless card communicates with a terminal using short-range radio communication.

Typical technology includes NFC and applicable EMV contactless specifications.

The terminal and card exchange the information required by the relevant payment application and transaction profile.

### **4.13.3 Contact versus contactless**

| Dimension            | Contact EMV                 | Contactless EMV                        |
| -------------------- | --------------------------- | -------------------------------------- |
| Physical interaction | Card inserted               | Card or device presented near reader   |
| Communication        | Electrical contacts         | Short-range radio                      |
| Transaction protocol | EMV contact application     | Contactless kernel and specifications  |
| User experience      | Insert and interact         | Tap or hold near terminal              |
| Terminal hardware    | Contact reader              | NFC/contactless reader                 |
| Security             | Cryptographic chip controls | Cryptographic and contactless controls |

### **4.13.4 POS transaction architecture**

```
          PAYMENT CARD
                |
                v
          EMV INTERFACE
                |
                v
          PAYMENT KERNEL
                |
                v
         TRANSACTION MANAGER
                |
                v
         TERMINAL APPLICATION
                |
                v
          COMMUNICATION STACK
                |
                v
          ACQUIRER / SWITCH
```

The EMV kernel, terminal application, and communication components perform different functions and must be integrated correctly.

## **4.14 — NFC and Mobile Wallet Payments**

Near Field Communication (NFC) supports short-range communication between compatible devices.

It is used in:

- Contactless cards.
- Mobile wallets.
- Wearable payment devices.
- Some secure access applications.
- Device pairing and data exchange.

### **4.14.1 NFC payment model**

```
         MOBILE DEVICE
               |
               v
       PAYMENT CREDENTIAL
               |
               v
           NFC RADIO
               |
               v
         POS TERMINAL
               |
               v
        PAYMENT PROCESSING
```

Mobile wallets may use tokenized credentials, device-specific security, and transaction cryptography.

### **4.14.2 Secure Element and Host Card Emulation**

Two important approaches to mobile payment credential handling are:

**Secure Element (SE):** A protected hardware or hardware-backed environment used to store and process sensitive credentials.

**Host Card Emulation (HCE):** An architecture that allows a device to emulate a card interface through software, generally working with remote or device-based security arrangements.

Their actual security properties depend on platform architecture, provisioning, operating-system controls, and the payment implementation.

## **4.15 — QR Payments**

QR payments use machine-readable codes to initiate or facilitate payment transactions.

[How Small Businesses Can Use QR Codes to Increase Sales in 2025](https://images.openai.com/static-rsc-4/5wwmegf_1T7izhNYbjd383gGg_0nHdSZCGaMYLrpxkAmrxzwaDloY854O7szL4wmaBrMY7u5b1v3XOA-jJOzuDi8VHgZX9l2gi5PgywwwkYRwiZcWKzxXvpunJAyU98AaEDMhxHxKleVqyfFd9xNkto6gBVe4Z2TY5Lk5NUiB3I?purpose=inline)

[昭和の買い物は楽だった！？　支払い方法、ポイントカード、レジ袋と確認事項が増加「全然スマートじゃない」指摘に共感の声｜まいどなニュース](https://images.openai.com/static-rsc-4/sWjJ37EZdJ1pvV1uShJFpsmgOfz2BAKvshCywBq9LzynMvZSoYlMHSjedt7HOsOovRGZT4GpnTuVP3J4prVbnsHEFgOmUKwYbuNwllojZOsnzNpnFwhQtmuSp0kbjGSAG8su6u5C4e7yEnHUlV1dlO0tLtlpBJ_h3Sc7fad0K5Q?purpose=inline)

[Kaspi Касса заменит бухгалтера малому бизнесу?](https://images.openai.com/static-rsc-4/qc4H2vMRXYeSYNyOt5jZ1Re4s3wMhENhgt5nRtl-nAaD_65Pj7evSXxGSRxaUuA_42wzzYpLWicCjYZuMNfoTlp6zMUiNWMzqF72oM8s-bDN5CQzx7MtJcooK1pmYV184d2bqmB-LjUMFq-f1LfLe-rVc3xi7HK1VIjoirhXeDc?purpose=inline)

15

### **4.15.1 Merchant-presented QR**

The merchant displays a QR code and the customer scans it.

```
MERCHANT
   |
   v
DISPLAY QR
   |
   v
CUSTOMER SCANS
   |
   v
PAYMENT APP
   |
   v
AUTHENTICATION
   |
   v
PAYMENT REQUEST
   |
   v
PROCESSING / AUTHORIZATION
   |
   v
MERCHANT CONFIRMATION
```

### **4.15.2 Customer-presented QR**

The customer displays a QR code and the merchant scans it.

```
CUSTOMER APP
     |
     v
GENERATE QR
     |
     v
MERCHANT SCANS
     |
     v
MERCHANT SYSTEM
     |
     v
PAYMENT PROCESSING
     |
     v
CONFIRMATION
```

### **4.15.3 Static versus dynamic QR**

| Dimension              | Static QR                           | Dynamic QR                                   |
| ---------------------- | ----------------------------------- | -------------------------------------------- |
| Generated              | Usually fixed                       | Generated per transaction or payment request |
| Amount                 | May require customer entry          | Can carry a predefined amount                |
| Merchant identity      | Encoded or resolved                 | Encoded or resolved                          |
| Reusability            | Reusable                            | Usually transaction-specific                 |
| Reconciliation         | Requires careful reference matching | Can provide stronger transaction association |
| Operational complexity | Lower                               | Higher                                       |

### **4.15.4 QR security concerns**

- QR substitution.
- Merchant identity spoofing.
- Fake payment confirmation.
- Amount manipulation.
- Replay.
- Duplicate processing.
- Incorrect beneficiary resolution.
- Unauthorized transaction initiation.

A screenshot of a successful-looking payment is not authoritative proof of settlement. Merchant confirmation should be obtained through a trusted payment-system integration or verified transaction-status mechanism.

## **4.16 — SoftPOS and Tap-to-Phone**

SoftPOS allows a compatible commercial device, typically a smartphone, to accept contactless payments through an approved software-based payment acceptance solution.

It differs from traditional POS hardware because the payment acceptance functionality is provided through a combination of software, platform security, device capabilities, and certified solution components.

### **4.16.1 SoftPOS architecture**

```
           CUSTOMER CARD / DEVICE
                     |
                     v
              NFC INTERFACE
                     |
                     v
             SOFTPOS APPLICATION
                     |
                     v
           SECURE PAYMENT COMPONENTS
                     |
                     v
             PAYMENT PROCESSING
                     |
                     v
                ACQUIRER
```

### **4.16.2 Engineering considerations**

- Device integrity.
- Platform security.
- Secure credential handling.
- NFC compatibility.
- Application integrity.
- Runtime protection.
- Device lifecycle management.
- Security monitoring.
- Certification.
- PCI MPoC requirements where applicable.

SoftPOS should not be treated as an ordinary NFC application. Payment acceptance requires a controlled and appropriately assessed security architecture.

## **4.17 — Automated Clearing House (ACH) Payments**

An Automated Clearing House is a payment-system arrangement used to process electronic transfers, commonly in batch or scheduled processing models.

ACH systems may support:

- Salary payments.
- Supplier payments.
- Direct debits.
- Recurring transfers.
- Bulk credit transfers.
- Government payments.

### **4.17.1 ACH architecture**

```
              ORIGINATOR
                  |
                  v
             ORIGINATING
             INSTITUTION
                  |
                  v
              ACH SYSTEM
                  |
          +-------+-------+
          |               |
          v               v
       Validation       Clearing
          |               |
          +-------+-------+
                  |
                  v
             RECEIVING
             INSTITUTION
                  |
                  v
              BENEFICIARY
```

### **4.17.2 ACH characteristics**

- Often supports bulk processing.
- May use scheduled clearing windows.
- Can support credit and debit transactions.
- Has defined return and exception processes.
- May use net settlement.
- Requires careful file and transaction reconciliation.

ACH does not refer to one global technical implementation. Different countries operate different systems with different message formats, rules, and settlement models.

## **4.18 — Real-Time Gross Settlement (RTGS)**

RTGS is a settlement arrangement in which eligible payment instructions are settled individually and continuously, or near-continuously, during operating hours.

"Gross" means transactions are settled individually rather than being combined into a net obligation for settlement.

### **4.18.1 RTGS architecture**

```
                 BANK A
                    |
                    v
              RTGS INTERFACE
                    |
                    v
              CENTRAL BANK
              RTGS SYSTEM
                    |
                    v
              SETTLEMENT
                    |
                    v
                 BANK B
```

### **4.18.2 Characteristics**

- Individual transaction settlement.
- Settlement finality under applicable system rules.
- High importance for liquidity management.
- Strong operational controls.
- Critical infrastructure requirements.
- Typically designed for high-value or systemically important payments, though implementations vary.

### **4.18.3 ACH versus RTGS**

| Dimension            | ACH                                    | RTGS                                     |
| -------------------- | -------------------------------------- | ---------------------------------------- |
| Processing           | Often batch-oriented                   | Transaction-by-transaction               |
| Settlement           | Often deferred or net                  | Gross                                    |
| Typical use          | Bulk and retail transfers              | High-value and time-critical transfers   |
| Liquidity needs      | Depends on settlement model            | Requires sufficient settlement liquidity |
| Transaction finality | Depends on system rules                | Generally achieved at settlement         |
| Operational model    | Scheduled cycles or other arrangements | Continuous or defined operating window   |

## **4.19 — Instant Payment Systems**

Instant payment systems support near-immediate payment processing and beneficiary confirmation.

Examples include:

- UPI in India.
- PIX in Brazil.
- Faster Payments in the UK.
- FedNow in the US.
- SEPA Instant Credit Transfer in the euro area.

### **4.19.1 Common architecture**

```
              PAYER APP
                  |
                  v
              PAYER BANK
                  |
                  v
           INSTANT PAYMENT RAIL
                  |
          +-------+-------+
          |               |
          v               v
      Validation       Fraud Checks
          |               |
          +-------+-------+
                  |
                  v
             PAYEE BANK
                  |
                  v
              PAYEE APP
```

### **4.19.2 Engineering characteristics**

- Low-latency processing.
- Continuous availability expectations.
- Strong authentication.
- Rapid fraud detection.
- Idempotency.
- Reliable participant connectivity.
- Transaction-status handling.
- Dispute and exception processes.
- Liquidity and settlement management.

A payment system can provide instant customer confirmation while using a separate arrangement for final interbank settlement. These are related but distinct concepts.

## **4.20 — Cross-Border Payments**

Cross-border payments transfer value between parties in different countries or monetary jurisdictions.

They introduce additional complexity:

- Multiple currencies.
- Foreign exchange.
- Correspondent banking.
- International messaging.
- Different regulatory regimes.
- Sanctions screening.
- AML/CFT controls.
- Settlement risk.
- Fees and intermediary deductions.
- Time-zone and operating-window differences.

### **4.20.1 Correspondent banking architecture**

```
           SENDER
              |
              v
          BANK A
              |
              v
       CORRESPONDENT A
              |
              v
      INTERNATIONAL NETWORK
              |
              v
       CORRESPONDENT B
              |
              v
          BANK B
              |
              v
          BENEFICIARY
```

Not every cross-border payment uses this exact route. Alternative arrangements include card networks, specialist payment providers, regional payment systems, and direct connections.

### **4.20.2 Foreign exchange**

If the payer sends one currency and the beneficiary receives another, a currency conversion may be necessary.

For example:

\\[ \text{Amount}\_{B} = \text{Amount}\_{A} \times \text{FX Rate} \\]

If a customer sends USD 100 and the applicable exchange rate is 1 USD = 133 NPR:

\\[ 100 \times 133 = 13{,}300\ \text{NPR} \\]

This is a simple illustrative conversion before fees, spreads, and other adjustments.

### **4.20.3 Cross-border transaction lifecycle**

1. Payment initiation.
2. Customer authentication.
3. Sender-side validation.
4. Compliance and sanctions checks.
5. Currency conversion, if applicable.
6. Intermediary routing.
7. Beneficiary-side validation.
8. Settlement.
9. Beneficiary credit.
10. Reconciliation and reporting.

## **4.21 — Payment Transaction Models**

Payment instruments describe how a payment is initiated or represented. Transaction models describe how the payment is processed and how financial obligations are handled.

### **4.21.1 Push payments**

The payer initiates the transfer of funds.

Examples:

- Bank transfers.
- Instant payments.
- Many wallet transfers.
- Credit transfers.

```
PAYER
  |
  | Initiates payment
  v
PAYMENT SYSTEM
  |
  v
PAYEE
```

### **4.21.2 Pull payments**

The payee or an authorized collecting party initiates a request to debit the payer's account under an approved arrangement.

Examples:

- Direct debit.
- Certain recurring payment arrangements.

```
PAYEE
  |
  | Initiates authorized collection
  v
PAYMENT SYSTEM
  |
  v
PAYER ACCOUNT
```

### **4.21.3 Single payments**

A single payment is initiated and processed as an individual payment instruction.

### **4.21.4 Recurring payments**

A recurring payment repeats according to an agreement or schedule.

Examples:

- Subscriptions.
- Loan repayments.
- Insurance premiums.
- Utility collections.

### **4.21.5 Bulk payments**

Bulk payments contain multiple payment instructions processed through a common submission or processing arrangement.

Examples:

- Salary payments.
- Supplier disbursements.
- Government benefit payments.

### **4.21.6 On-us payments**

An on-us transaction occurs within the same institution or processing environment.

For example, a transfer between two accounts held at the same bank may be processed internally.

### **4.21.7 Off-us payments**

An off-us transaction involves separate institutions or processing participants.

For example, a payment initiated at one bank and received by another bank.

## **4.22 — Authorization Models and Transaction Outcomes**

Payment systems use different authorization and confirmation models.

### **4.22.1 Online authorization**

A transaction request is sent to an external or centralized authorization system for a decision.

Common in card payments and many account-based transfers.

### **4.22.2 Offline authorization**

Certain card-payment arrangements allow a terminal and card to perform an authorization decision locally, subject to the relevant rules and limits.

Offline approval does not necessarily mean the transaction has been finally settled.

### **4.22.3 Deferred authorization or processing**

A transaction may be accepted for later processing or validation.

This can occur in specific merchant, offline, batch, and financial-service arrangements.

### **4.22.4 Transaction outcomes**

A payment application should distinguish at least the following states:

| State      | Meaning                                   |
| ---------- | ----------------------------------------- |
| Initiated  | Request created                           |
| Pending    | Processing not yet complete               |
| Authorized | Approval received                         |
| Declined   | Payment not approved                      |
| Reversed   | Previous financial effect is being undone |
| Failed     | Processing failure established            |
| Settled    | Settlement condition satisfied            |
| Reconciled | Records successfully matched              |

These are conceptual states. Real systems often have more detailed state machines.

### **4.22.5 Why&#x20;**`UNKNOWN`**&#x20;matters**

A transaction may have an unknown outcome when a response is lost or a timeout occurs.

It should not automatically be treated as failed.

```
REQUEST SENT
     |
     v
WAITING FOR RESPONSE
     |
     v
TIMEOUT
     |
     v
UNKNOWN OUTCOME
     |
     +----------------------+
     |                      |
     v                      v
STATUS INQUIRY        CONTROLLED RECOVERY
     |                      |
     +-----------+----------+
                 |
                 v
       AUTHORITATIVE STATUS
```

This distinction is essential in payment-switch and gateway design.

## **4.23 — Comparative Payment Instrument Matrix**

The following table summarizes the major payment arrangements.

| Payment type          | Primary funding model                        | Initiation channel      | Typical processing                  |
| --------------------- | -------------------------------------------- | ----------------------- | ----------------------------------- |
| Cash                  | Physical currency                            | In person               | Physical transfer                   |
| Debit card            | Deposit account                              | POS / online            | Card authorization                  |
| Credit card           | Credit facility                              | POS / online            | Issuer authorization                |
| Prepaid card          | Prefunded value                              | POS / online            | Stored-value authorization          |
| Virtual card          | Depends on underlying card                   | Online / API            | Card processing                     |
| Bank transfer         | Deposit account                              | Bank application / API  | Account transfer                    |
| Direct debit          | Deposit account                              | Payee collection        | Mandate-based debit                 |
| Wallet                | Stored value or linked account               | Mobile application      | Wallet or linked payment processing |
| QR payment            | Depends on underlying arrangement            | QR scan                 | Wallet, card, or account processing |
| NFC wallet            | Tokenized card or other supported credential | Contactless             | Contactless payment processing      |
| ACH                   | Bank account                                 | Bank / file / API       | Batch or scheduled processing       |
| RTGS                  | Bank settlement accounts                     | Bank / system interface | Gross settlement                    |
| Instant payment       | Bank or wallet account                       | Mobile / API            | Instant payment rail                |
| Cross-border transfer | Bank or other approved funding source        | Bank / PSP              | Correspondent or network processing |

## **4.24 — Practical Engineering Exercise: Multi-Channel Payment Platform**

**Project: Design a unified payment acceptance platform**

Build a conceptual platform that supports four channels:

1. Physical POS.
2. E-commerce.
3. QR payments.
4. Account-to-account transfers.

### **4.24.1 Architecture**

```
                  CUSTOMER / MERCHANT
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
         POS           E-COMMERCE             QR
          |                 |                 |
          +-----------------+-----------------+
                            |
                            v
                     PAYMENT GATEWAY
                            |
                            v
                      PAYMENT SWITCH
                            |
          +-----------------+-----------------+
          |                 |                 |
          v                 v                 v
      CARD RAIL         WALLET RAIL         BANK RAIL
          |                 |                 |
          +-----------------+-----------------+
                            |
                            v
                     LEDGER / PROCESSOR
                            |
                            v
                  CLEARING / SETTLEMENT
                            |
                            v
                       RECONCILIATION
```

### **4.24.2 Suggested technology stack**

| Component         | Suggested technology                           |
| ----------------- | ---------------------------------------------- |
| POS firmware      | C / Rust                                       |
| Payment APIs      | Python / Django REST                           |
| Switch core       | Rust                                           |
| Financial ledger  | PostgreSQL                                     |
| Transaction cache | Redis                                          |
| Message transport | MQTT / AMQP / Kafka, depending on requirements |
| API security      | TLS, OAuth 2.0 or appropriate authentication   |
| Observability     | Prometheus / Grafana                           |
| Testing           | Pytest, integration tests, protocol simulators |
| Deployment        | Docker and Linux                               |
| Documentation     | OpenAPI and Markdown                           |

### **4.24.3 Required transaction capabilities**

- Unique transaction identifiers.
- Merchant and terminal identification.
- Idempotent request handling.
- Channel-specific validation.
- Payment-method routing.
- Transaction status inquiry.
- Controlled reversal.
- Refund processing.
- Ledger posting.
- Clearing and settlement records.
- Reconciliation.
- Audit logging.

### **4.24.4 Suggested domain model**

```
CUSTOMER
   |
   v
PAYMENT_INSTRUMENT
   |
   v
PAYMENT_REQUEST
   |
   v
PAYMENT_TRANSACTION
   |
   +-------------------+
   |                   |
   v                   v
AUTHORIZATION       TRANSACTION_EVENTS
   |
   v
FINANCIAL_POSTING
   |
   v
LEDGER_ENTRY
   |
   v
SETTLEMENT_RECORD
   |
   v
RECONCILIATION_RECORD
```

### **4.24.5 Engineering questions**

1. How do you prevent the same payment from being processed twice?
2. How should the platform handle a timeout after issuer approval?
3. Should every payment channel use the same transaction state machine?
4. How should card transactions differ from account transfers?
5. How do you handle a QR payment that is initiated but never confirmed?
6. How do you distinguish authorization from settlement?
7. How should refunds and reversals be represented?
8. How can a transaction be reconstructed across multiple services?

## **4.25 — Chapter 04 Knowledge Checklist**

- Distinguish payment instruments, channels, processing systems, and settlement mechanisms.
- Explain cash payment architecture.
- Understand debit, credit, and prepaid cards.
- Distinguish virtual cards from tokenized cards.
- Explain cheques and cheque clearing.
- Understand account-to-account payments.
- Distinguish direct debit from standing instructions.
- Understand stored-value and electronic-money wallets.
- Compare POS, e-commerce, mobile, ATM, QR, and SoftPOS channels.
- Explain contact and contactless EMV acceptance.
- Understand NFC, Secure Element, and HCE.
- Distinguish static and dynamic QR payments.
- Explain ACH and RTGS.
- Understand instant payment architecture.
- Explain cross-border payment complexity.
- Distinguish push and pull payments.
- Understand on-us and off-us transactions.
- Explain online and offline authorization.
- Handle unknown transaction outcomes correctly.
- Design a multi-channel payment platform.

# **Chapter 04 — Progress**

**Volume III — Fintech and Payment Systems Engineering**

In progress

# **4 / 24**

**16.67% volume completion**

4 completed · 20 remaining

**Completed chapters**

1. Foundations of Money, Finance, and Payment Systems
2. Evolution and History of Financial Systems and Payments
3. Financial Institutions, Participants, and Payment Ecosystem
4. Payment Instruments, Channels, and Transaction Models

**Next — Chapter 05: Banking Systems, Core Banking, and Financial Ledgers**

Chapter 05 will move deeper into the financial foundations behind payment processing: core banking architecture, customer and account management, deposit and loan systems, double-entry accounting, subledgers, general ledgers, transaction posting, holds, available balances, financial consistency, and ledger engineering with PostgreSQL.