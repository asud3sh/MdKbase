# **Chapter 02 — Evolution and History of Financial Systems and Payments**

**Volume III — Fintech and Payment Systems Engineering**

The evolution of payment systems is closely connected to the evolution of commerce, banking, telecommunications, computing, cryptography, and financial regulation.

Modern payment infrastructure did not emerge simply because cash was replaced by cards. It evolved through successive innovations in monetary instruments, institutional trust, transaction processing, communication networks, and financial settlement.

This chapter examines that evolution and explains how historical developments shaped the architecture of today's payment ecosystems.

## **2.1 — The Origins of Financial Exchange**

Before modern financial institutions existed, economic exchange relied heavily on barter, commodity exchange, and interpersonal trust.

### **2.1.1 Barter systems**

Barter involves directly exchanging one good or service for another.

For example:

```
Farmer                         Blacksmith
  |                                |
  |------ Grain ------------------>|
  |                                |
  |<----- Agricultural tools ------|
```

Barter has several limitations:

- Double coincidence of wants.
- Difficult valuation.
- Limited divisibility.
- Storage difficulties.
- Transportation costs.
- Lack of standardized accounting.

These limitations encouraged the development of commonly accepted exchange instruments.

### **2.1.2 Commodity-based exchange**

Communities began using commodities that were widely accepted as exchange media.

Examples included:

- Grain.
- Salt.
- Livestock.
- Shells.
- Metals.
- Precious stones.

The transition toward standardized monetary units made economic exchange more scalable.

### **2.1.3 Coinage and monetary standardization**

Metal coins introduced standardized units of value.

Their use supported:

- More consistent pricing.
- Easier exchange.
- Tax collection.
- Government finance.
- Long-distance commerce.
- Standardized accounting.

Coinage also introduced the need for verification, minting standards, weight controls, and counterfeit prevention.

These problems have modern parallels in payment authentication, transaction integrity, and financial fraud prevention.

## **2.2 — The Development of Banking**

Banking evolved from activities involving deposits, lending, safekeeping, and the transfer of financial claims.

### **2.2.1 Early banking activities**

Historical banking activities included:

- Safekeeping of valuables.
- Lending against collateral.
- Money changing.
- Deposit-taking.
- Commercial financing.
- Transfer of funds between locations.

As trade expanded, merchants required financial services that were safer and more efficient than transporting physical money.

### **2.2.2 Bills of exchange**

Bills of exchange allowed merchants to arrange payment through financial instruments rather than physically transporting coins or precious metals.

A simplified arrangement:

```
Merchant A
    |
    | Issues payment instruction
    v
Financial Intermediary
    |
    | Confirms obligation
    v
Merchant B
    |
    | Receives payment at agreed location
    v
Settlement
```

Bills of exchange were important precursors to modern documentary payment instruments and financial messaging.

### **2.2.3 Correspondent banking**

Correspondent banking allows one financial institution to provide services to another institution, particularly where the latter lacks direct access to a particular market or payment network.

A simplified model:

```
Bank A
  |
  | Correspondent relationship
  v
Correspondent Bank
  |
  | Access to local financial infrastructure
  v
Bank B
```

Correspondent banking remains important for international payments, foreign exchange, cross-border settlement, and access to foreign financial systems.

### **2.2.4 Banking ledgers and accounting**

As banking expanded, institutions required more sophisticated accounting systems.

The evolution of bookkeeping eventually supported:

- Customer account records.
- General ledgers.
- Loan records.
- Deposit accounting.
- Interest calculations.
- Interbank accounting.
- Settlement records.

Modern core banking systems are digital implementations of these financial recordkeeping functions.

## **2.3 — The Rise of Central Banking and Modern Monetary Systems**

Central banking developed to support monetary stability, government finance, banking-system liquidity, and financial infrastructure.

Important historical developments included:

- Centralized banknote issuance.
- Development of government and commercial banking relationships.
- Management of reserves.
- Monetary policy institutions.
- Lender-of-last-resort functions.
- Centralized payment and settlement infrastructure.

### **2.3.1 Central bank money versus commercial bank money**

A crucial distinction:

**Central bank money** is a liability of the central bank.

**Commercial bank money** is generally a liability of a commercial bank, represented by customer deposits.

These forms of money interact through the banking system.

For example, when two banks settle obligations through central bank accounts, the settlement involves changes in their respective reserve balances.

This distinction becomes important in RTGS systems and other interbank settlement arrangements.

## **2.4 — The Development of Cheques and Paper-Based Payments**

[Wonderful Antique Bankers Cheque USA, Washington DC, the Riggs National Bank 1913! - Etsy Australia](https://images.openai.com/static-rsc-4/Q2BF-RjHwm5Fj61sGQsV1R55KXKJp_s8wSLeEzFfoMFc7PePEYjZfEp28WtMQGZMD3AWijJ2eEnm-cUNldLyt8vT00je2VnrkPfIdl7zMJXxPGIyqgrowGW7pBMXA51dKev9Oh0cTyQaCL45SIHbRP9MRolkp0JvbnqKkrA_B0Y?purpose=inline)

[Federal Reserve Bank of St. Louis Centennial, Electronic Check Sorting \[Photograph\] | FRASER | St. Louis Fed](https://images.openai.com/static-rsc-4/_dUTfJh9x2EsKpourm0C9QK8o74RydCmy4ycleawjifdy_1UJwxAgtfTYCS88Ay3bZj0105cJy__JWBf971YPmT5jeYOLtSNWfKRsrXgjb9iSuAA-Dsc9Vq2H6OcWkPUZGy6t1Wkdkvh3G-_tnQrsc8i-HGntoHAQBmMKQeYWVk?purpose=inline)

[Print Corporate Stationery in Barbados & the Caribbean | COT](https://images.openai.com/static-rsc-4/5sEjg_IioO2k2OA7BUrj5pFSf6UzQrPO2aes7f8hEIO1ImOHllPLOiUndOWziRbLxc3BXqfPO5_fr8JToLbchev9FrRavqNLUbSiqsQaxmDrhxSYA79t1W7NzJ-wlJC8WULQKoS8dSg-FiZyOwo5NamZ4LuqAMV5U2EUYALum7s?purpose=inline)

14

Cheques enabled account holders to instruct financial institutions to transfer money to another party.

A simplified cheque process:

1. The payer writes a cheque.
2. The payee deposits it.
3. The collecting bank submits it for processing.
4. The paying bank validates the instruction.
5. The payment is accepted or rejected.
6. Funds are settled according to the applicable clearing arrangement.

### **2.4.1 Cheque clearing**

Cheque clearing historically required physical transport and manual processing.

Later developments introduced:

- Standardized cheque formats.
- Magnetic Ink Character Recognition (MICR).
- Automated sorting.
- Electronic clearing.
- Image-based cheque processing.

### **2.4.2 MICR technology**

MICR allows specially printed characters to be read by machines.

It helped automate cheque processing by enabling machine recognition of account and routing information.

Its significance extends beyond cheques: it demonstrated how standardized financial data formats and specialized hardware could transform banking operations.

### **2.4.3 Image-based cheque clearing**

Modern systems can process cheque images instead of physically transporting paper instruments between institutions.

This reduces physical handling and supports faster processing, although the applicable legal and operational requirements vary by jurisdiction.

## **2.5 — The Emergence of Electronic Funds Transfer**

Electronic Funds Transfer (EFT) refers broadly to the movement of funds through electronic systems.

EFT transformed banking by reducing dependence on paper instruments and manual processing.

Common EFT activities include:

- Account transfers.
- Salary payments.
- Direct debits.
- Electronic bill payments.
- ATM withdrawals.
- Card transactions.
- Interbank transfers.

### **2.5.1 Batch processing**

Early electronic financial systems often relied on batch processing.

Transactions were accumulated and processed together at scheduled intervals.

```
Transaction Sources
       |
       v
  Transaction Files
       |
       v
   Batch Processor
       |
       v
 Validation and Posting
       |
       v
 Clearing / Settlement
```

Advantages:

- High-volume processing.
- Efficient scheduled workloads.
- Simplified operational windows.
- Easier reconciliation of grouped records.

Limitations:

- Delayed processing.
- Less immediate feedback.
- Cutoff-time dependencies.
- Delayed error resolution.

Batch processing remains useful in payroll, bulk transfers, clearing, settlement, and financial reporting.

### **2.5.2 Real-time processing**

Real-time processing allows transactions to be evaluated and processed individually as they arrive.

It supports:

- Immediate validation.
- Faster transaction feedback.
- Real-time account updates.
- More responsive payment services.

However, real-time processing introduces strict availability, latency, consistency, and recovery requirements.

## **2.6 — The ATM Revolution**

[Bez niego w życiu ani rusz. Pierwszy bankomat powstał 50 lat temu](https://images.openai.com/static-rsc-4/NUFTA1q2l7QiRddKzrYGOa8v-CPprTImMKuhfmSFihGohGlnBTD7avhz15KHMOUUTIwSjJtiBHkjcZ_t4Bsk68MhpSZJnE0_LPPY1SuAXFSBC14-yhG_c6f9j3MtlgKSviOBC-SYsG4GaNAT70bba4UOHA8fDM_J0-I5rullcnw?purpose=inline)

[The rise and fall of Docutel, the Dallas-area company that created the first ATMs](https://images.openai.com/static-rsc-4/w2j7RHh3HOoV76d9fe97CVrH2VNovP_PmN4d5NTr2vGAzqepovtSTT5l1Vqyql6siCTiSHqViUxWHM7q44XV-DFV3YwzROYwe97diINex5FDlEwYRAcn0HoH618h_iW2WSnBvkfS_1jJXyAbxVw89piWhZL5usTYomac2HXsU7o?purpose=inline)

[CommBank opens $4.25m Ballarat branch | Asian Banking & Finance](https://images.openai.com/static-rsc-4/Muj3NHuh388hoshI6IcYHkQ34o5_33ZcDUHs5gbzjXreVlx1Dgzh2A82VOHLTpVBYyRYa_02gkaW7_rQ4YcJs6cCxwsPyntfGs6R7DZs3cb0agvJUYkm0Z5NBdd2m6bnI3HhFItPgCYNw6HQwda5cTA-CKvrno65PHU2fkltjYY?purpose=inline)

13

Automated Teller Machines (ATMs) introduced self-service access to banking services.

Early ATMs focused on cash dispensing. Modern ATMs support a much wider range of functions.

Examples include:

- Cash withdrawal.
- Balance inquiry.
- Mini statements.
- PIN management.
- Cash deposits.
- Fund transfers.
- Bill payments.
- Cardless transactions.

### **2.6.1 ATM architecture**

```
             CARDHOLDER
                 |
                 v
              ATM UI
                 |
        +--------+--------+
        |                 |
        v                 v
   Card Reader        PIN Entry
        |                 |
        +--------+--------+
                 |
                 v
           ATM Controller
                 |
                 v
           Secure Network
                 |
                 v
          ATM Switch / Host
                 |
                 v
          Issuer / Core Banking
                 |
                 v
         Authorization Response
                 |
                 v
          ATM Executes Action
```

### **2.6.2 ATM engineering concerns**

- Secure PIN entry.
- Hardware tamper detection.
- Cash dispenser control.
- Cash inventory.
- Card-reader security.
- Network availability.
- Secure boot.
- Transaction reversal.
- Cash reconciliation.
- Physical security.

ATM infrastructure helped establish many principles later adopted in POS and payment-terminal engineering.

## **2.7 — The Rise of Payment Cards**

[1950s Charga-plate: Seattle, Washington - Embossed Leather Case - Etsy Norway](https://images.openai.com/static-rsc-4/Yo-_gBMsFt_ZFQMe7ZoaxwVlJAc6EYzsMctekrEKhwa9JqNSkkcOIZI_kUV_2YrUXatro6xfznl9N3WnPcYYIioieD6lfDg20vUGxqlc0b_68GuceEfGY8-CoTfY1zKa2hGQ7XWcAY-L3hXNGFwJxTsmv6LClW8B5R8PA2YTWCs?purpose=inline)

[Vintage National Westminster Bank Access MasterCard (Eurocard), Issued 1986  | eBay UK](https://images.openai.com/static-rsc-4/I-seScrnwXc1W541kIvmprzTvr0F3nzjlINbiHBOb_ZPwYtCTTk45LnmcRaeCG56-EB96rGUo_MIgWvDkIuOYMwkrdKo2-4rYJij84kxBK6vNw46mfC6M6Xh2VHtqvH7XB8MbaduoIh4wqFbU19bCItc70koDIqHEWvSNRJXTjM?purpose=inline)

[Allt för din vardagsekonomi - Länsförsäkringar](https://images.openai.com/static-rsc-4/iTMRUAJfGmxctzyArFsUU6F-a8Zn_FffVxwfeAlBPpU-lurbmTDaEEfwP0o2m6HOU8BL8FMiG5ZZcBsFx-Zzrm2sFvT7cYo_BJzRkiuiWJAX07YAIqjCiyRbahYRGGKagSHZJSeib2yFCoQLGO3d2i7uAK5VdSDaFwQ6Gm3nPQY?purpose=inline)

11

Payment cards evolved through several technological generations.

### **2.7.1 Charge cards and early payment cards**

Early card-based systems allowed customers to purchase goods and settle their obligations through a merchant or financial institution.

Some early systems operated through closed merchant networks.

### **2.7.2 Magnetic stripe cards**

Magnetic stripe technology enabled payment cards to store machine-readable data.

It helped standardize card acceptance across multiple merchants and devices.

The magnetic stripe contains encoded information, but it does not provide the same dynamic cryptographic transaction protections associated with modern EMV chip transactions.

### **2.7.3 Online authorization**

Electronic communication between merchants, acquirers, networks, and issuers enabled authorization decisions to be made through interconnected systems.

This transformed card acceptance from largely local or paper-based processing into networked transaction processing.

### **2.7.4 EMV chip cards**

EMV chip technology introduced stronger transaction authentication through cryptographic capabilities in the chip and standardized transaction protocols.

Important capabilities include:

- Dynamic transaction data.
- Application selection.
- Cardholder verification.
- Offline data authentication.
- Transaction cryptograms.
- Risk management.

The EMV ecosystem significantly changed terminal hardware, payment kernels, certification, and transaction-processing architecture.

### **2.7.5 Contactless payments**

Contactless card technology uses short-range communication, typically based on NFC-related technologies, to exchange payment information between a card and terminal.

It enables convenient payment initiation while retaining payment-application and transaction-security requirements.

## **2.8 — The Development of Card Networks and Schemes**

Card networks connect issuers, acquirers, processors, merchants, and other participants through shared rules and technical infrastructure.

Examples include:

- Visa.
- Mastercard.
- American Express.
- Discover.
- UnionPay.

### **2.8.1 Four-party card model**

A simplified four-party card arrangement:

```
                  CARDHOLDER
                      |
                      |
                      v
                   MERCHANT
                      |
                      v
                   ACQUIRER
                      |
                      v
                 CARD NETWORK
                      |
                      v
                    ISSUER
```

The card network provides rules, connectivity, routing, and other network services.

The issuer manages the cardholder-side relationship, while the acquirer manages the merchant-side relationship.

Actual network models vary. Some arrangements use three-party structures or other specialized configurations.

### **2.8.2 Why card schemes matter**

Card schemes establish or coordinate:

- Transaction message requirements.
- Interoperability rules.
- Authorization and clearing processes.
- Dispute procedures.
- Security requirements.
- Merchant acceptance rules.
- Certification programs.
- Financial settlement arrangements.

They are not simply communication networks. They also provide governance and operating rules for the ecosystem.

## **2.9 — The Development of ISO Financial Messaging**

Financial institutions require standardized methods of exchanging payment instructions and transaction information.

Two major messaging families are especially important.

### **2.9.1 ISO 8583**

ISO 8583 is a financial transaction card-originated messages standard used in many card-payment environments.

It defines message structures based on:

- Message Type Indicator (MTI).
- Bitmaps.
- Data Elements (DEs).
- Field encodings.
- Message-specific rules.

Illustrative MTIs include:

| MTI  | Common conceptual purpose      |
| ---- | ------------------------------ |
| 0100 | Authorization request          |
| 0110 | Authorization response         |
| 0200 | Financial transaction request  |
| 0210 | Financial transaction response |
| 0400 | Reversal request               |
| 0410 | Reversal response              |

These are common conventions, not a universal guarantee. Actual message types and meanings depend on the network's implementation profile.

### **2.9.2 ISO 20022**

ISO 20022 is a broader financial messaging standard based on structured business concepts and message definitions.

It is used in areas such as:

- Credit transfers.
- Direct debits.
- Securities.
- Foreign exchange.
- Cash management.
- Financial institution reporting.

It supports structured message models and richer financial information.

### **2.9.3 ISO 8583 versus ISO 20022**

| Dimension           | ISO 8583                            | ISO 20022                                               |
| ------------------- | ----------------------------------- | ------------------------------------------------------- |
| Historical focus    | Card transaction messaging          | Broad financial messaging                               |
| Structure           | MTI, bitmap, data elements          | Business message models                                 |
| Data representation | Profile-dependent field encodings   | Commonly XML or other agreed representations            |
| Main ecosystem      | Card processing and related systems | Banking and financial infrastructure                    |
| Interoperability    | Requires network-specific profiles  | Requires implementation guidelines and message profiles |

Neither standard automatically guarantees interoperability. Participants must agree on message definitions, field usage, validation rules, and operational procedures.

## **2.10 — The Internet and Online Payment Revolution**

The growth of the internet created new payment channels.

Traditional payment acceptance expanded beyond physical terminals into websites, applications, and digital services.

### **2.10.1 Early e-commerce payments**

Early online payment systems often relied on:

- Manual card entry.
- Merchant-hosted payment pages.
- Payment processors.
- Email or telephone order workflows.
- Basic transaction validation.

As e-commerce grew, the need for secure, standardized, scalable payment integrations became more important.

### **2.10.2 Payment gateways**

Payment gateways emerged to provide merchant-facing integration services.

A simplified architecture:

```
Customer Browser / App
          |
          v
      Merchant
          |
          v
    Payment Gateway
          |
          v
   Acquirer / Processor
          |
          v
    Card Network
          |
          v
       Issuer
```

Gateway functionality evolved to include:

- API integration.
- Hosted payment pages.
- Tokenization.
- Fraud controls.
- 3-D Secure integration.
- Webhooks.
- Recurring payments.
- Alternative payment methods.
- Merchant reporting.

### **2.10.3 TLS and secure web payments**

Transport Layer Security became a fundamental component of secure internet-based payment communication.

It protects data in transit through cryptographic mechanisms and authenticated connections.

TLS alone does not secure an entire payment application. Application security, credential handling, key management, access controls, and compliance controls remain necessary.

## **2.11 — Digital Wallets and Mobile Payments**

[The Story Behind the World’s First E-Commerce Mobile | by Simon Robinson | Bootcamp | Medium](https://images.openai.com/static-rsc-4/qdjQQNDJlWkfbVnWsxvS4dT1JCgqN7nsEh18n0ADV2Iu9lEJJWbiV7Q6peg8MHTDhCt970SEsaz_LNQJuT6Q0VfrMFjrUS-0AkmGT6KRkTcHHyzoniPtiTggoWSxlRw-7vakXirzW5NZGjdAoUbdy1J9OOupfDdouYHT6IQBcqE?purpose=inline)

[How banks can shape the next generation of digital wallets | G+D Spotlight](https://images.openai.com/static-rsc-4/RDdCQwBlKlH6u2mdEu_G4kj_-G9sAMhGmgO0AJtMlMvAGCd-ykj81Y9uYhmofHKbWbrDDXGEvc_4NN5YBpnSPAeEtELYH3K20_pwuNZSudhWv3uilmTrgU_iAvrgIPCz11-kJL0CaICXmWOcRB4ucijhkiqK8mkGRz7aNMuiFYc?purpose=inline)

[Bargeldloses Bezahlen: Apple Pay startet in Deutschland | FAZ](https://images.openai.com/static-rsc-4/Oz4R9iGvZpu0pi58fJ9Jf7j8JrAtSmh0gfUqzc_d_F_VgfKXri8VIlx1_toR-JzxNU8FyeqUQUskFvNH58v-p0e8xCu5aF1h8aDEvttufyVhQ0eeEuC6ztxKnCNubpRse9Kq51-3Pda0LL3OO9gs7Yp_4OAOY_StIJj5952gimY?purpose=inline)

14

Mobile technology introduced new interfaces for financial services.

Digital wallets can provide:

- Payment credentials.
- Stored-value functionality.
- Bank account access.
- Payment initiation.
- Tokenized card credentials.
- QR payments.
- NFC payments.
- Transaction history.

### **2.11.1 Mobile wallet architecture**

```
             MOBILE APPLICATION
                     |
                     v
               Wallet Backend
                     |
          +----------+----------+
          |                     |
          v                     v
      Identity              Payment APIs
          |                     |
          v                     v
      Authentication       Payment Processor
                                |
                                v
                         Financial Network
```

### **2.11.2 Card tokenization**

Tokenization replaces a sensitive payment credential, such as a card PAN, with a token used within an approved payment arrangement.

The token may be restricted by:

- Merchant.
- Device.
- Transaction channel.
- Usage conditions.
- Token lifecycle status.

Tokenization can reduce exposure of the original credential, but it does not automatically eliminate all security or compliance responsibilities.

### **2.11.3 NFC mobile wallets**

NFC-enabled mobile wallets can provide contactless card acceptance through compatible payment terminals.

The payment device, wallet, token service, payment network, and issuer may all participate in the transaction.

### **2.11.4 QR-based payments**

QR payments commonly encode information that enables a customer to identify a merchant, payment request, or transaction context.

There are several models:

- Merchant-presented QR.
- Customer-presented QR.
- Static QR.
- Dynamic QR.

A QR code is an information carrier. The actual financial processing occurs through the underlying payment infrastructure.

## **2.12 — Real-Time Payment Systems**

Real-time payment systems support rapid transfers between financial institutions and customers.

They have become an important part of modern national payment infrastructure.

Examples include:

- UPI.
- PIX.
- Faster Payments.
- FedNow.
- SEPA Instant Credit Transfer.

### **2.12.1 Typical real-time payment architecture**

```
             CUSTOMER A
                  |
                  v
              BANK A API
                  |
                  v
             PAYMENT RAIL
                  |
          +-------+-------+
          |               |
          v               v
      Validation       Risk Checks
          |               |
          +-------+-------+
                  |
                  v
             BANK B API
                  |
                  v
              CUSTOMER B
```

The architecture differs between payment systems, especially in how clearing and settlement are arranged.

### **2.12.2 Important engineering requirements**

- Low-latency processing.
- High availability.
- Strong authentication.
- Transaction integrity.
- Duplicate detection.
- Fraud monitoring.
- Liquidity management.
- Interoperability.
- Operational monitoring.
- Recovery and dispute handling.

Real-time payment does not necessarily mean every associated financial process is settled instantly. The system's clearing and settlement model must be examined separately.

## **2.13 — The Evolution of Payment Infrastructure in Nepal**

Nepal's payment ecosystem has developed through banking modernization, electronic payment services, card infrastructure, digital wallets, and interbank payment systems.

A simplified conceptual evolution:

```
Traditional Banking
        |
        v
Electronic Banking Services
        |
        v
ATM and Card Infrastructure
        |
        v
Interbank Electronic Transfers
        |
        v
Digital Wallets and QR Payments
        |
        v
Interoperable Digital Payments
        |
        v
Modern Payment Ecosystem
```

Important participants and infrastructure organizations include:

- Nepal Rastra Bank.
- Nepal Clearing House Limited.
- Fonepay.
- SCT.
- NepalPay.
- connectIPS.
- eSewa.
- Khalti.

These organizations and services have different institutional roles. A payment network, clearing organization, wallet provider, bank, and regulatory authority should not be treated as interchangeable entities.

### **2.13.1 NCHL and electronic payment infrastructure**

Nepal Clearing House Limited has played an important role in the country's electronic payment and clearing infrastructure.

Its services and infrastructure are associated with areas such as:

- Interbank electronic payments.
- Clearing and settlement-related services.
- Digital payment interoperability.
- Financial institution connectivity.

The precise function of each service must be understood from its applicable operating rules and institutional arrangements.

### **2.13.2 Digital wallets**

Digital wallets have expanded access to electronic payments for:

- Utility bills.
- Mobile top-ups.
- Merchant payments.
- QR payments.
- Online purchases.
- Transfers and other supported services.

### **2.13.3 QR payment interoperability**

Interoperable QR ecosystems enable customers to make payments across participating institutions and providers.

This requires agreement on:

- QR specifications.
- Merchant identification.
- Payment message formats.
- Routing.
- Authentication.
- Transaction status.
- Settlement.
- Reconciliation.
- Dispute management.

### **2.13.4 Engineering implications**

A payment engineer working in Nepal should understand both international standards and the local operating environment.

The architecture may involve:

```
Customer
   |
   v
Wallet / Mobile Banking / POS
   |
   v
Payment Service Provider
   |
   v
Payment Network / Switch
   |
   v
Bank / Acquirer / Issuer
   |
   v
Clearing and Settlement
   |
   v
Merchant / Beneficiary
```

This is a conceptual model; the actual path depends on the payment product.

## **2.14 — The Shift Toward API-Driven Financial Infrastructure**

Traditional banking infrastructure often relied on proprietary systems, scheduled files, and institution-specific interfaces.

Modern financial infrastructure increasingly uses APIs and event-driven architectures.

### **2.14.1 API banking**

APIs enable software systems to interact through defined interfaces.

Common API operations include:

- Account inquiry.
- Balance inquiry.
- Payment initiation.
- Transaction status.
- Beneficiary registration.
- Merchant registration.
- Refund processing.
- Webhook notifications.

### **2.14.2 Event-driven payment processing**

An event-driven system communicates state changes through events.

Example:

```
Payment Requested
       |
       v
Payment Validated
       |
       v
Payment Authorized
       |
       v
Payment Posted
       |
       v
Settlement Recorded
       |
       v
Payment Reconciled
```

Events should represent clearly defined business facts, not merely technical actions.

### **2.14.3 Benefits**

- Reduced coupling.
- Independent service deployment.
- Improved integration.
- Better extensibility.
- Asynchronous processing.
- More flexible monitoring.

### **2.14.4 Engineering risks**

- Event duplication.
- Out-of-order delivery.
- Eventual consistency.
- Schema evolution.
- Replay handling.
- Distributed tracing.
- Poison messages.
- Data privacy.

Payment systems require durable event handling and carefully controlled financial state transitions.

## **2.15 — The Evolution of Payment Security**

As payment systems became more interconnected, the threat landscape expanded.

Security evolved from physical controls and signature verification toward cryptographic authentication, secure hardware, network security, and continuous risk monitoring.

### **Major security developments**

| Development                | Security contribution                         |
| -------------------------- | --------------------------------------------- |
| Physical banknote controls | Counterfeit resistance                        |
| Signature verification     | Historical cardholder verification            |
| Magnetic stripe controls   | Machine-readable payment credential           |
| Online authorization       | Centralized issuer-side decision              |
| PIN verification           | Secret-based cardholder verification          |
| EMV chip                   | Dynamic transaction authentication            |
| TLS                        | Protected network communication               |
| HSM                        | Protected cryptographic operations            |
| Tokenization               | Reduced exposure of sensitive credentials     |
| Secure boot                | Software integrity at startup                 |
| Remote key injection       | Controlled cryptographic provisioning         |
| Fraud analytics            | Detection of suspicious transactions          |
| Continuous monitoring      | Detection and response to operational threats |

### **2.15.1 From perimeter security to layered security**

Modern payment security uses multiple defensive layers.

```
             PAYMENT APPLICATION
                      |
                      v
             Application Security
                      |
                      v
             Identity and Access
                      |
                      v
             Network Protection
                      |
                      v
             Cryptographic Controls
                      |
                      v
              Secure Hardware
                      |
                      v
             Audit and Monitoring
```

No single security mechanism is sufficient.

## **2.16 — Timeline of Major Payment-System Developments**

The following is a simplified conceptual timeline rather than a complete chronology.

| Period                           | Major development                                                                                                                  |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Ancient history                  | Commodity exchange and early monetary instruments                                                                                  |
| Ancient and medieval periods     | Coinage, money changing, merchant finance                                                                                          |
| Medieval to early modern periods | Bills of exchange and expanding banking networks                                                                                   |
| 17th–19th centuries              | Modern banking institutions and central banking development                                                                        |
| 19th–20th centuries              | Cheques and organized clearing arrangements                                                                                        |
| Mid-20th century                 | Modern charge cards and payment cards                                                                                              |
| 1960s–1980s                      | ATM expansion, magnetic stripe cards, electronic banking                                                                           |
| 1980s–1990s                      | Networked card authorization and electronic funds transfer                                                                         |
| 1990s–2000s                      | Internet banking and e-commerce payment gateways                                                                                   |
| 2000s–2010s                      | EMV adoption, mobile banking, digital wallets                                                                                      |
| 2010s–2020s                      | Contactless expansion, QR payments, instant payment systems                                                                        |
| 2020s onward                     | API-driven finance, real-time infrastructure, tokenization, programmable financial services, and advanced AI-assisted risk systems |

The dates are indicative. Adoption timelines differ across countries and payment networks.

## **2.17 — Lessons for Modern Payment-System Architects**

Historical developments reveal several recurring engineering principles.

### **1. Standardization enables interoperability**

Cheques, card networks, ISO messaging, and QR standards all demonstrate the importance of shared specifications.

### **2. Trust requires institutional and technical controls**

Financial systems depend on both governance and technology.

### **3. Faster processing creates new operational requirements**

Real-time systems need stronger recovery, monitoring, and availability engineering.

### **4. Financial correctness is more important than interface convenience**

A polished payment application is not reliable if its underlying ledger is inconsistent.

### **5. Security evolves with the payment mechanism**

New payment channels create new attack surfaces and require new controls.

### **6. Payment infrastructure is a network of institutions**

A payment system cannot be understood solely by studying its software.

### **7. Back-office processes remain essential**

Authorization alone does not complete the entire financial lifecycle. Clearing, settlement, reconciliation, and exception handling remain fundamental.

## **2.18 — Practical Exercise: Trace the Evolution of a Payment**

Select one modern payment method:

- EMV contact chip card.
- Contactless card.
- QR payment.
- Digital wallet.
- Bank account transfer.
- Instant payment.

Document how the method developed from its historical predecessors.

### **Required analysis**

1. What problem did the earlier payment mechanism solve?
2. What limitations did it have?
3. What technology replaced or improved it?
4. What financial institutions participate?
5. What message formats are involved?
6. How does authentication work?
7. How is authorization performed?
8. How does clearing occur?
9. How does settlement occur?
10. What security controls protect the transaction?

### **Suggested research resources**

- [Bank for International Settlements](https://www.bis.org/?utm_source=chatgpt.com) — central banking and payment-system research.
- [Nepal Rastra Bank](https://www.nrb.org.np/?utm_source=chatgpt.com) — Nepal's monetary and regulatory framework.
- [Nepal Clearing House Limited](https://www.nchl.com.np/?utm_source=chatgpt.com) — Nepalese payment infrastructure.
- [EMVCo](https://www.emvco.com/?utm_source=chatgpt.com) — payment technology specifications.
- [ISO 20022](https://www.iso20022.org/?utm_source=chatgpt.com) — financial messaging.
- [PCI Security Standards Council](https://www.pcisecuritystandards.org/?utm_source=chatgpt.com) — payment security standards.

## **2.19 — Chapter 02 Knowledge Checklist**

- Explain the limitations of barter systems.
- Describe the evolution of commodity and metallic money.
- Explain the historical role of bills of exchange.
- Understand correspondent banking.
- Distinguish central bank money from commercial bank money.
- Explain the development of cheques and cheque clearing.
- Understand MICR and image-based cheque processing.
- Explain batch and real-time electronic processing.
- Understand ATM architecture.
- Explain magnetic stripe and EMV chip evolution.
- Understand the four-party card model.
- Explain the historical role of ISO 8583 and ISO 20022.
- Understand the development of payment gateways.
- Distinguish mobile wallets, tokenization, NFC, and QR payments.
- Understand real-time payment infrastructure.
- Identify major participants in Nepal's payment ecosystem.
- Explain the shift toward API-driven financial infrastructure.
- Understand the evolution of payment security.

# **Chapter 02 — Progress**

**Volume III — Fintech and Payment Systems Engineering**

In progress

# **2 / 24**

**8.33% volume completion**

2 completed · 22 remaining

**Completed chapters**

1. Foundations of Money, Finance, and Payment Systems
2. Evolution and History of Financial Systems and Payments

**Next — Chapter 03: Financial Institutions, Participants, and Payment Ecosystem**

The next chapter will examine the institutional architecture of the financial ecosystem in detail: central banks, commercial banks, issuers, acquirers, PSPs, PSOs, card schemes, processors, gateways, switches, settlement banks, HSM providers, merchants, and regulators—and precisely how their responsibilities and financial relationships differ.