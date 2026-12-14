# **Chapter 05 — Banking Systems, Core Banking, and Financial Ledgers**

**Volume III — Fintech and Payment Systems Engineering**

Banking systems are the financial foundation upon which payment ecosystems operate. Payment gateways, POS terminals, payment switches, wallets, card processors, and instant payment systems ultimately interact with financial institutions that maintain accounts, enforce financial rules, record obligations, and manage money.

Understanding core banking and financial ledgers is essential for designing payment infrastructure correctly.

A payment transaction is not merely an API request that returns `SUCCESS`. It represents a financial event that may create, modify, or discharge obligations between customers, merchants, banks, payment service providers, and settlement institutions.

This chapter explores the internal architecture of banking systems, financial accounting, ledger engineering, transaction posting, balance management, and the design of reliable financial databases.

## **5.1 — What Is a Banking System?**

A banking system is an integrated collection of financial, operational, regulatory, and technological components through which a financial institution provides banking services.

A modern bank typically operates several interconnected systems:

- Core Banking System (CBS).
- Customer Information System (CIS).
- Deposit Management System.
- Loan Management System.
- Payment Processing System.
- Card Management System.
- Internet and Mobile Banking.
- Treasury Management System.
- General Ledger.
- Anti-Money Laundering and Fraud Monitoring.
- Regulatory Reporting.
- Data Warehouse and Analytics.
- Reconciliation and Settlement Systems.

The Core Banking System is particularly important because it maintains the bank's central operational records for customers, accounts, balances, deposits, loans, and financial transactions.

### **5.1.1 Core banking definition**

Core banking is the centralized or logically integrated banking platform that provides essential banking operations across branches, digital channels, and other access points.

The word CORE is commonly understood as *Centralized Online Real-time Exchange* in banking contexts, although it is not a universally standardized expansion.

### **5.1.2 Core banking capabilities**

| Capability          | Responsibility                       |
| ------------------- | ------------------------------------ |
| Customer management | Customer records and identity        |
| Account management  | Account creation and maintenance     |
| Deposits            | Deposit products and balances        |
| Withdrawals         | Cash and electronic withdrawals      |
| Transfers           | Internal and interbank transfers     |
| Loans               | Loan accounts and repayment          |
| Interest            | Interest calculation and posting     |
| Fees                | Charges and commissions              |
| General ledger      | Financial accounting                 |
| Statements          | Account activity and reporting       |
| Limits              | Transaction and account restrictions |
| Compliance          | Regulatory and financial controls    |

## **5.2 — Evolution of Banking Architecture**

Banking technology evolved from manually operated branch systems into interconnected, centralized, distributed, and API-driven infrastructure.

[El archivo histórico de Citibanamex, el más importante en México, cumple años](https://images.openai.com/static-rsc-4/bkK7N0rCamX74GRmhjPnU8M3XOJrOuU9L--tZH_HMgokRPe96aebD-Uo2VocPeaav3XYs97cso96kOCvGf4taa2R_Zfk0s8Vr36fUIlI2HYwCY1YCYJN_Fvcz1-QpDUHiz-i1MB-moH3dF_9bNs950ZliDaCLa28mMqJQotgzik?purpose=inline)

[Computer Banking](https://images.openai.com/static-rsc-4/6fgjjW7hRS0XCb3U2MxvJgbHw7NUbRiW3P90ENflejTdTk4C5BF5lbXfZOAZ6zAxis6GVvqHMD-hDy5XeN8C8i1wkRaaknSUqs7GekPilEZY1GLozyyR6ZW7E0_w3tlh9vuiNSMaIOxmMvUdUIWhORJv87fKr9PfiLyRl-FGNX6IIM_MPqEKyQ4IWYzDYzzQ?purpose=inline)

[Mainframe use is on the rise—driven by security and compliance requirements | IBM](https://images.openai.com/static-rsc-4/75w_85XF_nSyoKbEqcPYTmc8Pa4vSZzps5Mck8Pvokk8jxG0XtTxE92XjXZlvg8SGhWiULU16eIwH3s1tMOVrMJcJOmJByNchlXntEuN5CVSKUYW__0XnLq64Evu49U7dA9JrPCgwLeEUZBL71e_8UyKf3aFHJC4Cf4d4W3sQuw?purpose=inline)

11

### **5.2.1 Branch-based banking**

Historically, individual branches maintained local records and processed transactions independently.

```
             BANK HEAD OFFICE
                    |
          +---------+---------+
          |         |         |
          v         v         v
        Branch A  Branch B  Branch C
          |         |         |
          v         v         v
       Local      Local      Local
       Records    Records    Records
```

Problems included:

- Delayed inter-branch updates.
- Duplicate customer records.
- Manual reconciliation.
- Limited centralized visibility.
- Operational inefficiency.

### **5.2.2 Centralized banking**

Centralized banking introduced shared systems and centralized financial records.

```
          BRANCH A       BRANCH B       BRANCH C
              |              |              |
              +--------------+--------------+
                             |
                             v
                    CENTRAL BANKING SYSTEM
                             |
                  +----------+----------+
                  |          |          |
                  v          v          v
               Accounts   Deposits    Loans
```

A customer can access services through multiple branches while the bank maintains a logically consistent account record.

### **5.2.3 Modern distributed banking**

Modern banks often combine centralized financial authority with distributed services.

```
                  BANKING CHANNELS
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
        Mobile         Web           Branch
          |              |              |
          +--------------+--------------+
                         |
                         v
                    API GATEWAY
                         |
                         v
                  BANKING SERVICES
                         |
       +-----------------+-----------------+
       |                 |                 |
       v                 v                 v
  Customer Service  Account Service   Payment Service
       |                 |                 |
       +-----------------+-----------------+
                         |
                         v
                  FINANCIAL LEDGER
                         |
                         v
                    CORE BANKING
                         |
                         v
                  GENERAL LEDGER
```

This is a conceptual architecture. Actual implementations may place the ledger within the core banking platform or use integrated accounting services.

**Important architectural principle:** A bank can distribute application workloads across many services without distributing financial authority indiscriminately. The institution must define which system is authoritative for each financial record.

## **5.3 — Types of Financial Institutions and Their Banking Systems**

Different financial institutions operate different types of financial platforms.

| Institution              | Typical systems                                         |
| ------------------------ | ------------------------------------------------------- |
| Commercial bank          | Core banking, deposits, loans, payments                 |
| Development bank         | CBS, development lending, deposits                      |
| Microfinance institution | Microfinance CBS, loan management                       |
| Cooperative              | Member and savings management                           |
| Central bank             | Monetary operations, RTGS, currency management          |
| Payment service provider | Wallet ledger, payment processing                       |
| Payment system operator  | Switching, clearing, participant management             |
| Card issuer              | Card management, authorization, cardholder accounts     |
| Acquirer                 | Merchant management, transaction processing, settlement |

These systems can share architectural components while having different regulatory obligations and financial models.

### **5.3.1 Bank versus payment service provider**

A bank generally operates customer deposit accounts and may participate directly in financial settlement systems.

A payment service provider may provide payment services through an authorized model, including wallets, payment acceptance, or transfers.

A PSP's customer balance is not automatically equivalent to a bank deposit. Its legal and financial treatment depends on the jurisdiction and product structure.

For Nepal, the institutional roles and permissions should be assessed against the applicable Nepal Rastra Bank licensing and regulatory framework.

## **5.4 — Core Banking System Architecture**

A Core Banking System is typically composed of multiple functional modules.

### **5.4.1 Logical architecture**

```
                  EXTERNAL CHANNELS
                          |
             +------------+------------+
             |            |            |
             v            v            v
           Mobile       Internet     Branch
           Banking      Banking     Banking
             |            |            |
             +------------+------------+
                          |
                          v
                    API / CHANNEL
                    INTEGRATION
                          |
                          v
                  CORE BANKING SYSTEM
                          |
       +------------------+------------------+
       |                  |                  |
       v                  v                  v
 CUSTOMER MODULE     ACCOUNT MODULE     TRANSACTION MODULE
       |                  |                  |
       +------------------+------------------+
                          |
          +---------------+---------------+
          |               |               |
          v               v               v
      DEPOSITS           LOANS         PAYMENTS
          |               |               |
          +---------------+---------------+
                          |
                          v
                    LEDGER ENGINE
                          |
                          v
                    GENERAL LEDGER
                          |
                          v
                FINANCIAL REPORTING
```

### **5.4.2 Customer module**

Maintains customer information such as:

- Customer identifier.
- Legal name.
- Contact information.
- Customer classification.
- Identification records.
- KYC status.
- Risk classification.
- Relationship information.
- Customer lifecycle status.

### **5.4.3 Account module**

Maintains financial account information:

- Account identifier.
- Customer ownership.
- Account product.
- Currency.
- Account status.
- Opening date.
- Restrictions.
- Balance information.
- Transaction limits.
- Interest configuration.
- Branch or organizational association.

### **5.4.4 Transaction module**

Responsible for processing financial events.

Typical operations include:

- Deposit.
- Withdrawal.
- Transfer.
- Fee.
- Interest posting.
- Loan repayment.
- Reversal.
- Adjustment.
- Account closure.

### **5.4.5 Ledger module**

The ledger records financial movements and provides the accounting foundation for banking operations.

Its importance cannot be overstated: the ledger must preserve the financial history of the institution, not merely the latest account balance.

## **5.5 — Customer Information and KYC Architecture**

Know Your Customer (KYC) processes establish the identity and risk profile of a customer.

Customer onboarding is not simply the creation of a row in a customer database.

It is a controlled process involving identity verification, due diligence, risk classification, and ongoing monitoring.

### **5.5.1 Customer onboarding lifecycle**

```
          CUSTOMER APPLICATION
                   |
                   v
             DATA COLLECTION
                   |
                   v
            IDENTITY VERIFICATION
                   |
                   v
             DOCUMENT VALIDATION
                   |
                   v
              RISK ASSESSMENT
                   |
                   v
           AML / SANCTIONS SCREENING
                   |
                   v
             APPROVAL DECISION
                   |
             +-----+-----+
             |           |
             v           v
          APPROVED     REJECTED
             |
             v
        CUSTOMER RECORD
             |
             v
        ACCOUNT CREATION
```

### **5.5.2 Customer versus account**

A customer and an account are different entities.

One customer can have multiple accounts.

An account can also have multiple authorized holders or related parties, depending on the product.

```
CUSTOMER
   |
   +----------------------+
   |          |           |
   v          v           v
Savings    Current      Foreign
Account    Account      Currency Account
```

A proper banking data model should not assume a one-to-one relationship between customers and accounts.

### **5.5.3 Customer identification architecture**

A customer record may include:

| Field                    | Purpose                         |
| ------------------------ | ------------------------------- |
| customer_id              | Internal unique identifier      |
| customer_type            | Individual or organization      |
| legal_name               | Verified legal identity         |
| date_of_birth            | Applicable identity information |
| identification_type      | Document category               |
| identification_reference | Document identifier             |
| kyc_status               | Verification state              |
| risk_rating              | Customer risk classification    |
| created_at               | Record creation                 |
| updated_at               | Latest update                   |

Sensitive identity information must be protected through appropriate access controls, encryption, retention policies, and audit trails.

Do not expose raw identity document numbers or personal information in application logs.

## **5.6 — Banking Accounts and Account Types**

A bank account represents a financial relationship between a customer and an institution.

### **5.6.1 Common account types**

**Savings account**

Designed primarily for customer savings and ordinary deposits.

**Current account**

Commonly used for business and transactional banking.

**Fixed deposit**

A deposit maintained under a defined maturity and interest arrangement.

**Recurring deposit**

A structured deposit in which the customer contributes according to a schedule.

**Loan account**

Represents a lending relationship and outstanding borrower obligations.

**Settlement account**

Used by an institution or participant to manage settlement obligations.

**Nostro account**

An account maintained by one bank with another bank, generally in the foreign bank's currency or jurisdiction.

**Vostro account**

An account maintained by a bank on behalf of another bank.

### **5.6.2 Account classification**

Accounts can be classified by:

- Product.
- Currency.
- Ownership.
- Purpose.
- Financial classification.
- Operational status.
- Regulatory treatment.
- Branch or institution.
- Customer segment.

### **5.6.3 Account status lifecycle**

```
         APPLICATION
              |
              v
            OPEN
              |
       +------+------+
       |             |
       v             v
   RESTRICTED     ACTIVE
       |             |
       +------+------+
              |
              v
            DORMANT
              |
              v
            CLOSED
```

This is illustrative. Banks usually maintain more granular statuses, including frozen, blocked, inactive, dormant, deceased, and legally restricted.

Account restrictions must be distinguished from account closure. A frozen account may continue to exist and retain a balance while certain transactions are prohibited.

## **5.7 — Deposit Management**

Deposits are a major source of bank funding.

From the customer's perspective, a deposit represents money held with the bank.

From the bank's accounting perspective, customer deposits are generally liabilities.

### **5.7.1 Deposit accounting**

Suppose a customer deposits NPR 10,000 in cash.

The bank receives an asset (cash) and records a liability (customer deposit).

| Account                    | Debit      | Credit     |
| -------------------------- | ---------- | ---------- |
| Cash                       | 10,000     | —          |
| Customer Deposit Liability | —          | 10,000     |
| **Total**                  | **10,000** | **10,000** |

The accounting equation remains balanced.

\\[ \text{Assets} = \text{Liabilities} + \text{Equity} \\]

### **5.7.2 Deposit withdrawal**

The customer withdraws NPR 2,000.

| Account                    | Debit     | Credit    |
| -------------------------- | --------- | --------- |
| Customer Deposit Liability | 2,000     | —         |
| Cash                       | —         | 2,000     |
| **Total**                  | **2,000** | **2,000** |

The customer's deposit liability decreases, and the bank's cash asset decreases.

### **5.7.3 Deposit interest**

Suppose a bank credits NPR 100 in deposit interest.

A simplified entry:

| Account                    | Debit   | Credit  |
| -------------------------- | ------- | ------- |
| Interest Expense           | 100     | —       |
| Customer Deposit Liability | —       | 100     |
| **Total**                  | **100** | **100** |

Actual posting depends on the bank's interest accrual and posting policies.

## **5.8 — Loan Management Systems**

A Loan Management System (LMS) manages lending operations throughout the loan lifecycle.

### **5.8.1 Loan lifecycle**

```
           LOAN APPLICATION
                  |
                  v
            DOCUMENTATION
                  |
                  v
            CREDIT ANALYSIS
                  |
                  v
            RISK ASSESSMENT
                  |
                  v
             APPROVAL
                  |
                  v
            DISBURSEMENT
                  |
                  v
            REPAYMENT PLAN
                  |
                  v
          INTEREST / PRINCIPAL
                  |
                  v
            LOAN SERVICING
                  |
                  v
             CLOSURE
```

### **5.8.2 Loan financial components**

- Principal.
- Interest.
- Interest rate.
- Repayment frequency.
- Installment.
- Outstanding principal.
- Accrued interest.
- Fees.
- Penalties.
- Collateral.
- Delinquency.
- Provisioning.
- Write-off.

### **5.8.3 Loan repayment example**

Suppose a borrower has:

- Outstanding principal: NPR 100,000.
- Accrued interest: NPR 2,000.
- Repayment: NPR 12,000.

For this simplified example, assume the repayment is allocated first to accrued interest.

| Component                 | Amount     |
| ------------------------- | ---------- |
| Repayment                 | NPR 12,000 |
| Interest settled          | NPR 2,000  |
| Principal reduction       | NPR 10,000 |
| New outstanding principal | NPR 90,000 |

The actual allocation order is determined by the loan agreement, accounting policies, and applicable regulations.

### **5.8.4 Loan repayment accounting**

A simplified repayment entry:

| Account                   | Debit      | Credit     |
| ------------------------- | ---------- | ---------- |
| Cash / Bank               | 12,000     | —          |
| Loan Interest Receivable  | —          | 2,000      |
| Loan Principal Receivable | —          | 10,000     |
| **Total**                 | **12,000** | **12,000** |

This example assumes the interest was already accrued as a receivable.

## **5.9 — Financial Accounting Foundations**

Payment engineering requires an understanding of accounting because every financial transaction must produce coherent financial records.

### **5.9.1 Accounting equation**

\\[ A = L + E \\]

Where:

- \\(A\\) = Assets.
- \\(L\\) = Liabilities.
- \\(E\\) = Equity.

### **5.9.2 Debit and credit**

Debit and credit are accounting directions, not synonyms for increase and decrease.

| Account category | Increase | Decrease |
| ---------------- | -------- | -------- |
| Assets           | Debit    | Credit   |
| Expenses         | Debit    | Credit   |
| Liabilities      | Credit   | Debit    |
| Equity           | Credit   | Debit    |
| Revenue          | Credit   | Debit    |

This distinction is essential when implementing ledger systems.

For example, a customer's bank deposit is a liability of the bank. Increasing the deposit balance therefore generally requires a credit to the customer deposit liability account.

### **5.9.3 Double-entry accounting**

Every accounting transaction must maintain equal total debits and credits.

\\[ \sum \text{Debits} = \sum \text{Credits} \\]

Example: A customer transfers NPR 5,000 to another customer at the same bank.

| Account                      | Debit     | Credit    |
| ---------------------------- | --------- | --------- |
| Customer A Deposit Liability | 5,000     | —         |
| Customer B Deposit Liability | —         | 5,000     |
| **Total**                    | **5,000** | **5,000** |

The bank's total deposit liability remains unchanged, although the ownership of the deposit liability changes.

### **5.9.4 Why double-entry accounting matters**

It provides:

- Financial consistency.
- Auditability.
- Error detection.
- Accountability.
- Reconciliation support.
- Traceability.
- A foundation for financial statements.

A system that only updates a customer's balance without recording corresponding accounting entries is not a sufficient financial ledger.

## **5.10 — Financial Ledger Architecture**

A ledger is a structured record of financial events and balances.

A robust financial platform commonly distinguishes several ledger concepts.

### **5.10.1 Subledger**

A subledger maintains detailed records for a particular financial area.

Examples:

- Customer deposit subledger.
- Loan subledger.
- Cardholder account subledger.
- Merchant settlement subledger.
- Wallet subledger.
- Fees subledger.

### **5.10.2 General Ledger**

The General Ledger (GL) contains the institution's summarized and classified accounting records.

It is used to support:

- Financial statements.
- Trial balances.
- Regulatory reporting.
- Profit and loss reporting.
- Balance-sheet reporting.
- Financial controls.

### **5.10.3 Subledger and GL relationship**

```
             CUSTOMER TRANSACTION
                      |
                      v
                SUBLEDGER
                      |
                      v
              ACCOUNTING MAPPING
                      |
                      v
               GENERAL LEDGER
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
       Assets     Liabilities   Revenue
          |           |           |
          +-----------+-----------+
                      |
                      v
              FINANCIAL REPORTS
```

The subledger retains transaction-level detail. The GL maintains the accounting structure used for institutional financial reporting.

### **5.10.4 Example: Customer transfer**

Customer A transfers NPR 1,000 to Customer B at the same bank.

Subledger:

```
Account A:
    Debit  1,000

Account B:
    Credit 1,000
```

General Ledger:

```
Customer Deposit Liability:
    Debit  1,000
    Credit 1,000
```

The general liability account's net change is zero.

A bank should maintain a clear mapping between operational transaction types and their accounting entries.

## **5.11 — Chart of Accounts**

A Chart of Accounts (CoA) is the structured classification of accounts used in an accounting system.

A simplified banking chart might contain:

```
1000 — ASSETS
    1100 — Cash
    1200 — Bank Balances
    1300 — Loans Receivable
    1400 — Interest Receivable

2000 — LIABILITIES
    2100 — Customer Deposits
    2200 — Settlement Payables
    2300 — Borrowings
    2400 — Interest Payable

3000 — EQUITY
    3100 — Paid-up Capital
    3200 — Retained Earnings

4000 — REVENUE
    4100 — Interest Income
    4200 — Fee Income
    4300 — Other Income

5000 — EXPENSES
    5100 — Interest Expense
    5200 — Operating Expenses
    5300 — Processing Expenses
```

This is an illustrative structure, not a prescribed regulatory chart.

### **5.11.1 Chart-of-accounts design considerations**

- Stable account identifiers.
- Clear financial classifications.
- Currency handling.
- Branch and business-unit dimensions.
- Regulatory reporting mappings.
- Product mappings.
- Accounting period handling.
- Controlled account creation.
- Versioning and migration.
- Reconciliation between subledgers and GL.

A payment processor should not hardcode arbitrary GL account numbers throughout application code. Accounting mappings should be controlled and auditable.

## **5.12 — Transaction Posting and Financial Events**

A payment transaction may generate several financial events.

Consider a cardholder making a purchase of NPR 2,500.

The transaction may involve:

1. Authorization.
2. Hold or reservation.
3. Clearing.
4. Settlement.
5. Posting.
6. Fee calculation.
7. Merchant settlement.

These events are not necessarily one database operation.

### **5.12.1 Authorization versus posting**

Authorization determines whether a transaction is permitted.

Posting records the applicable financial effect in the relevant accounting system.

An authorization may create a hold without creating a final posted debit.

### **5.12.2 Simplified authorization flow**

```
CARDHOLDER
    |
    v
POS TRANSACTION
    |
    v
ISSUER AUTHORIZATION
    |
    v
AVAILABLE BALANCE CHECK
    |
    v
APPROVAL
    |
    v
AUTHORIZATION HOLD
```

### **5.12.3 Clearing and posting flow**

```
MERCHANT TRANSACTION
       |
       v
ACQUIRER SUBMISSION
       |
       v
CLEARING PROCESS
       |
       v
FINANCIAL VALIDATION
       |
       v
ISSUER POSTING
       |
       v
SETTLEMENT
```

Actual posting order and settlement arrangement vary by network and product.

## **5.13 — Available Balance, Ledger Balance, and Holds**

One of the most important concepts in banking software is the difference between an account's ledger balance and its available balance.

### **5.13.1 Ledger balance**

The ledger balance is the balance recorded in the financial ledger at a particular point in time.

### **5.13.2 Available balance**

The available balance is the amount currently available for permitted transactions.

A simplified calculation is:

\\[ B\_{\text{available}} = B\_{\text{ledger}} - H - R \\]

Where:

- \\(B\_{\text{ledger}}\\) = Ledger balance.
- \\(H\\) = Active holds.
- \\(R\\) = Other restrictions or reservations.

Some account products also include approved overdraft facilities or credit limits, which must be modeled separately.

### **5.13.3 Example**

Suppose:

| Component                    | Amount     |
| ---------------------------- | ---------- |
| Ledger balance               | NPR 50,000 |
| Card authorization hold      | NPR 5,000  |
| Pending transfer reservation | NPR 3,000  |
| Restricted amount            | NPR 2,000  |
| Available balance            | NPR 40,000 |

\\[ 50,000 - 5,000 - 3,000 - 2,000 = 40,000 \\]

### **5.13.4 Holds lifecycle**

```
             AUTHORIZATION
                   |
                   v
              CREATE HOLD
                   |
                   v
           AVAILABLE BALANCE
               REDUCED
                   |
         +---------+---------+
         |                   |
         v                   v
      CLEARING            EXPIRY
         |                   |
         v                   v
   POST / ADJUST          RELEASE HOLD
         |
         v
   RECONCILE AMOUNT
```

### **5.13.5 Partial clearing**

Suppose an authorization hold is NPR 5,000, but the final cleared amount is NPR 4,500.

The system must release or adjust the unused NPR 500 according to the applicable processing rules.

A payment system should therefore support:

- Hold creation.
- Hold adjustment.
- Partial capture.
- Hold release.
- Hold expiry.
- Incremental authorization where supported.
- Reconciliation.

## **5.14 — Ledger Engineering Principles**

Financial ledger implementation requires stronger correctness guarantees than ordinary application CRUD.

### **5.14.1 Append-only financial history**

A posted financial transaction should not be silently overwritten or deleted.

Corrections should generally be represented through new compensating entries, reversals, or adjustments.

```
ORIGINAL ENTRY
      |
      v
ERROR IDENTIFIED
      |
      v
COMPENSATING ENTRY
      |
      v
CORRECTED FINANCIAL POSITION
```

This preserves the audit trail.

### **5.14.2 Immutable posted transactions**

A financial ledger should preserve:

- Original transaction reference.
- Posting timestamp.
- Accounting date.
- Debit and credit entries.
- Currency.
- Amount.
- Source system.
- Posting status.
- Reversal relationship.
- Audit metadata.

A transaction may have a lifecycle, but its finalized accounting entries should not be modified invisibly.

### **5.14.3 Atomicity**

A balanced journal should be committed atomically.

A transaction must not debit one account while failing to credit the other.

### **5.14.4 Consistency**

All accounting invariants must hold before and after a committed transaction.

For example:

\\[ \sum D = \sum C \\]

### **5.14.5 Isolation**

Concurrent financial operations must not create incorrect balances.

Two simultaneous withdrawals should not both spend the same available funds.

### **5.14.6 Durability**

Once a financial transaction is committed, it must survive process crashes and normal system restarts under the database's configured durability guarantees.

### **5.14.7 Idempotency**

Repeated submission of the same financial instruction must not produce multiple unintended postings.

### **5.14.8 Auditability**

Every financial event should be reconstructable from its original source and resulting accounting entries.

## **5.15 — Designing a Financial Ledger with PostgreSQL**

PostgreSQL is a strong candidate for implementing ledger systems because it supports:

- ACID transactions.
- Constraints.
- Foreign keys.
- Row-level locking.
- MVCC.
- Unique indexes.
- Transaction isolation.
- Write-ahead logging.
- Point-in-time recovery.
- Replication.
- Partitioning.

However, a correct financial ledger depends on its data model, transaction boundaries, accounting rules, and operational design—not simply the choice of database.

### **5.15.1 Core entities**

A minimal double-entry ledger requires:

1. Ledger accounts.
2. Journal transactions.
3. Journal entries.
4. Currency definitions.
5. Idempotency records.
6. Reversal relationships.
7. Audit metadata.

### **5.15.2 Conceptual relational model**

```
CURRENCY
   |
   v
LEDGER_ACCOUNT
   |
   v
JOURNAL_ENTRY
   |
   v
JOURNAL_TRANSACTION
   |
   +-------------------+
   |                   |
   v                   v
SOURCE_REFERENCE    REVERSAL_REFERENCE
```

A transaction contains one or more journal entries.

A journal transaction is considered balanced when the sum of debit amounts equals the sum of credit amounts for the relevant currency and accounting context.

### **5.15.3 Illustrative SQL schema**

The following is a simplified educational schema. A production implementation needs additional controls for accounting periods, authorization, currency rules, posting states, operational metadata, and multi-tenant or multi-entity accounting.

```

CREATE TABLE currencies (
    currency_code CHAR(3) PRIMARY KEY,
    currency_name TEXT NOT NULL,
    minor_unit SMALLINT NOT NULL
        CHECK (minor_unit BETWEEN 0 AND 6)
);

CREATE TABLE ledger_accounts (
    account_id UUID PRIMARY KEY,
    account_code TEXT NOT NULL UNIQUE,
    account_name TEXT NOT NULL,
    account_type TEXT NOT NULL
        CHECK (
            account_type IN (
                'ASSET',
                'LIABILITY',
                'EQUITY',
                'REVENUE',
                'EXPENSE'
            )
        ),
    currency_code CHAR(3) NOT NULL
        REFERENCES currencies(currency_code),
    is_active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE journal_transactions (
    transaction_id UUID PRIMARY KEY,
    external_reference TEXT UNIQUE,
    transaction_type TEXT NOT NULL,
    transaction_status TEXT NOT NULL
        CHECK (
            transaction_status IN (
                'PENDING',
                'POSTED',
                'REVERSED'
            )
        ),
    description TEXT,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    posted_at TIMESTAMPTZ
);

CREATE TABLE journal_entries (
    entry_id UUID PRIMARY KEY,
    transaction_id UUID NOT NULL
        REFERENCES journal_transactions(transaction_id),
    account_id UUID NOT NULL
        REFERENCES ledger_accounts(account_id),
    entry_side TEXT NOT NULL
        CHECK (entry_side IN ('DEBIT', 'CREDIT')),
    amount_minor BIGINT NOT NULL
        CHECK (amount_minor > 0),
    currency_code CHAR(3) NOT NULL
        REFERENCES currencies(currency_code),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE INDEX idx_journal_entries_transaction
    ON journal_entries(transaction_id);

CREATE INDEX idx_journal_entries_account
    ON journal_entries(account_id, created_at);

```

### **5.15.4 Why use minor currency units?**

Financial amounts should not normally be stored using binary floating-point types.

For example, a floating-point representation may not exactly represent some decimal values.

Instead, store monetary amounts in integer minor units when the currency's precision and business requirements permit it.

For a currency with two decimal places:

\\[ NPR\ 125.75 = 12{,}575\ \text{minor units} \\]

For NPR, the system's supported monetary precision should follow its financial and product rules. Do not assume that every currency has two decimal places.

### **5.15.5 Ledger balance validation**

A journal must satisfy:

\\[ \sum \text{Debit Entries} = \sum \text{Credit Entries} \\]

A simple validation query:

```

SELECT
    transaction_id,
    currency_code,

    SUM(
        CASE
            WHEN entry_side = 'DEBIT'
            THEN amount_minor
            ELSE 0
        END
    ) AS total_debits,

    SUM(
        CASE
            WHEN entry_side = 'CREDIT'
            THEN amount_minor
            ELSE 0
        END
    ) AS total_credits

FROM journal_entries

GROUP BY transaction_id, currency_code

HAVING
    SUM(
        CASE
            WHEN entry_side = 'DEBIT'
            THEN amount_minor
            ELSE 0
        END
    )
    <>
    SUM(
        CASE
            WHEN entry_side = 'CREDIT'
            THEN amount_minor
            ELSE 0
        END
    );

```

This identifies unbalanced transactions. A production ledger should prevent such transactions from being posted in the first place, using controlled posting procedures or deferred constraint enforcement.

### **5.15.6 Important database design warning**

The SQL schema above does not, by itself, guarantee double-entry integrity.

PostgreSQL `CHECK` constraints cannot safely validate aggregate conditions across arbitrary rows in another table.

Production solutions commonly use:

- A controlled posting function or stored procedure.
- Database permissions that prevent direct journal manipulation.
- Deferred constraint triggers or another carefully designed enforcement mechanism.
- Atomic transaction boundaries.
- Immutable posted entries.
- Independent reconciliation and audit processes.

A financial ledger must not depend on every application developer remembering to perform accounting validation correctly.

## **5.16 — Atomic Financial Transfers**

Consider a customer transferring NPR 5,000 from Account A to Account B.

The operation should be atomic.

### **5.16.1 Required logic**

```
BEGIN TRANSACTION
       |
       v
VALIDATE SOURCE ACCOUNT
       |
       v
VALIDATE DESTINATION ACCOUNT
       |
       v
CHECK AVAILABLE BALANCE
       |
       v
CREATE JOURNAL TRANSACTION
       |
       v
CREATE DEBIT ENTRY
       |
       v
CREATE CREDIT ENTRY
       |
       v
VALIDATE BALANCED JOURNAL
       |
       v
COMMIT
```

If any step fails, the transaction should roll back.

### **5.16.2 Simplified PostgreSQL transaction**

```

BEGIN;

-- Lock the relevant account records in a
-- consistent order to reduce race conditions.
SELECT account_id
FROM ledger_accounts
WHERE account_id IN (
    '00000000-0000-0000-0000-000000000001',
    '00000000-0000-0000-0000-000000000002'
)
ORDER BY account_id
FOR UPDATE;

-- Validate account status and available funds
-- through the controlled ledger posting logic.

-- Create journal transaction.
-- Create debit entry.
-- Create credit entry.
-- Verify journal balance.

COMMIT;

```

This is a transaction skeleton, not a complete transfer implementation. In production, account identifiers must be supplied safely as parameters, balance validation must be authoritative, and all journal operations must be performed through a controlled posting mechanism.

### **5.16.3 Concurrency problem**

Suppose an account contains NPR 10,000.

Two withdrawal requests arrive simultaneously:

- Request A: NPR 8,000.
- Request B: NPR 7,000.

Without appropriate concurrency controls, both requests might read the same initial balance and incorrectly approve.

```
INITIAL BALANCE = 10,000

REQUEST A                 REQUEST B
    |                         |
    v                         v
READ 10,000               READ 10,000
    |                         |
    v                         v
WITHDRAW 8,000            WITHDRAW 7,000
    |                         |
    +------------+------------+
                 |
                 v
         INCORRECT OUTCOME
```

The correct design must serialize conflicting operations or use another concurrency strategy that guarantees the financial invariant.

Possible approaches include:

- Row-level locking.
- Atomic conditional updates.
- Serializable transactions.
- Carefully designed account reservation mechanisms.

## **5.17 — Idempotency in Banking Transactions**

Idempotency is one of the most important properties in payment and banking APIs.

It ensures that repeated submissions of the same logical operation do not create multiple financial effects.

### **5.17.1 Example**

A customer submits a transfer of NPR 5,000.

The banking system processes it, but the response is lost.

The client retries the request.

Without idempotency, the customer could be debited twice.

### **5.17.2 Idempotency architecture**

```
CLIENT REQUEST
      |
      v
IDEMPOTENCY KEY
      |
      v
CHECK EXISTING REQUEST
      |
      +--------------------+
      |                    |
      v                    v
   EXISTS               NOT EXISTS
      |                    |
      v                    v
RETURN EXISTING       PROCESS REQUEST
RESULT                     |
                           v
                    STORE RESULT
                           |
                           v
                       RESPOND
```

### **5.17.3 Idempotency record**

A robust idempotency record may contain:

| Field           | Purpose                             |
| --------------- | ----------------------------------- |
| idempotency_key | Unique client request key           |
| customer_id     | Requesting customer                 |
| request_hash    | Detects payload changes             |
| transaction_id  | Associated financial transaction    |
| status          | Processing state                    |
| response_data   | Stored response or result reference |
| created_at      | Initial submission                  |
| expires_at      | Retention boundary                  |

A repeated request with the same key but a different transaction payload should be rejected or handled under an explicitly defined conflict policy.

Idempotency keys should have defined scope, retention, and concurrency behavior.

## **5.18 — Redis and Financial Ledger Architecture**

Redis is useful in payment and banking systems, but it should not automatically become the authoritative financial ledger.

### **5.18.1 Appropriate Redis use cases**

- Session management.
- Rate limiting.
- Idempotency coordination.
- Short-lived transaction status caching.
- Distributed locks where carefully justified.
- Temporary authorization data.
- Frequently accessed non-authoritative metadata.
- Event-processing coordination.

### **5.18.2 PostgreSQL versus Redis**

| Dimension                    | PostgreSQL              | Redis                                          |
| ---------------------------- | ----------------------- | ---------------------------------------------- |
| Primary role                 | Durable relational data | In-memory data structures                      |
| ACID transactions            | Yes                     | Supports transactions with different semantics |
| Complex relational queries   | Strong                  | Limited                                        |
| Persistent financial history | Suitable                | Not normally the primary choice                |
| Low-latency cache            | Not its primary role    | Strong                                         |
| Foreign keys                 | Supported               | Not native relational constraints              |
| Financial reporting          | Strong                  | Requires external processing                   |
| Ledger authority             | Suitable                | Generally unsuitable as sole authority         |

### **5.18.3 Recommended architecture**

```
              PAYMENT REQUEST
                     |
                     v
                API SERVICE
                     |
            +--------+--------+
            |                 |
            v                 v
          REDIS           POSTGRESQL
       Cache / Lock       Authoritative
       Coordination       Financial Ledger
            |                 |
            |                 v
            |           JOURNAL POSTING
            |                 |
            +-----------------+
                     |
                     v
               TRANSACTION RESULT
```

The financial system should remain correct even if the cache is lost or rebuilt.

Redis can improve performance, but the authoritative financial state must be recoverable from durable records.

## **5.19 — Reversals, Adjustments, and Financial Corrections**

Financial systems must correct transactions without destroying their historical record.

### **5.19.1 Reversal**

A reversal counteracts a previous financial transaction or posting, subject to the applicable payment rules.

### **5.19.2 Adjustment**

An adjustment records a controlled correction to an account or financial record.

### **5.19.3 Refund**

A refund is a new payment or credit event that returns value to a customer following a prior purchase.

A refund is not necessarily the same as reversing the original authorization or transaction.

### **5.19.4 Example: Reversing a transfer**

Original transfer:

| Account    | Debit | Credit |
| ---------- | ----- | ------ |
| Customer A | 5,000 | —      |
| Customer B | —     | 5,000  |

Reversal:

| Account    | Debit | Credit |
| ---------- | ----- | ------ |
| Customer B | 5,000 | —      |
| Customer A | —     | 5,000  |

The reversal references the original transaction and creates a separate accounting event.

### **5.19.5 Reversal design requirements**

- Original transaction reference.
- Reversal transaction identifier.
- Reversal reason.
- Amount.
- Currency.
- Initiating system.
- Authorization or approval.
- Processing timestamp.
- Posting timestamp.
- Audit trail.

A reversal should not be accepted merely because a client sends a request to cancel an earlier transaction. The system must verify whether reversal is permitted and whether the financial effect has already been settled or otherwise changed.

## **5.20 — Financial Reconciliation**

Reconciliation compares independent financial records to establish whether transactions and balances agree.

A bank or payment institution may reconcile:

- Operational transaction records.
- Customer subledger.
- General Ledger.
- Payment switch.
- Card processor.
- Acquirer.
- Settlement bank.
- External payment network.
- Merchant settlement records.

### **5.20.1 Reconciliation architecture**

```
        INTERNAL TRANSACTION SYSTEM
                    |
                    v
               SUBLEDGER
                    |
                    v
               GENERAL LEDGER
                    |
                    |
                    v
             RECONCILIATION ENGINE
                    ^
                    |
                    |
          EXTERNAL NETWORK RECORDS
                    |
                    v
            SETTLEMENT STATEMENTS
```

### **5.20.2 Common reconciliation outcomes**

| Outcome           | Meaning                                              |
| ----------------- | ---------------------------------------------------- |
| Matched           | Both records agree                                   |
| Missing internal  | External record has no corresponding internal record |
| Missing external  | Internal record has no external match                |
| Amount mismatch   | Amounts differ                                       |
| Currency mismatch | Currency differs                                     |
| Duplicate         | Same transaction appears multiple times              |
| Timing difference | Records appear in different processing periods       |
| Status mismatch   | Transaction statuses disagree                        |

### **5.20.3 Example**

Internal ledger:

| Reference | Amount |
| --------- | ------ |
| TXN-001   | 1,000  |
| TXN-002   | 2,000  |
| TXN-003   | 3,000  |

External settlement file:

| Reference | Amount |
| --------- | ------ |
| TXN-001   | 1,000  |
| TXN-002   | 1,900  |
| TXN-004   | 4,000  |

Reconciliation:

| Reference | Result           |
| --------- | ---------------- |
| TXN-001   | Matched          |
| TXN-002   | Amount mismatch  |
| TXN-003   | Missing external |
| TXN-004   | Missing internal |

These exceptions should enter a controlled investigation and resolution workflow.

## **5.21 — Banking APIs and Integration Architecture**

Modern banks expose banking capabilities through internal and external APIs.

### **5.21.1 API categories**

- Customer APIs.
- Account APIs.
- Balance APIs.
- Transfer APIs.
- Payment initiation APIs.
- Transaction history APIs.
- Beneficiary APIs.
- Card management APIs.
- Loan APIs.
- Merchant APIs.
- Reconciliation APIs.

### **5.21.2 Example account transfer API**

```

POST /api/v1/transfers
Content-Type: application/json
Authorization: Bearer <access-token>
Idempotency-Key: 4d9c6c42-transaction-001

{
  "source_account": "ACC-10001",
  "destination_account": "ACC-20002",
  "amount": {
    "value_minor": 500000,
    "currency": "NPR"
  },
  "reference": "SUPPLIER-PAYMENT-001",
  "description": "Supplier payment"
}

```

The example uses minor currency units for the amount. The actual representation should be defined consistently across the API and financial system.

### **5.21.3 API response**

```

{
  "transaction_id": "TXN-20261214-000001",
  "status": "PENDING",
  "amount": {
    "value_minor": 500000,
    "currency": "NPR"
  },
  "created_at": "2026-12-14T10:30:00Z"
}

```

A pending response means the operation has not necessarily reached its final financial state.

The API should expose a transaction-status mechanism and define the conditions under which the client can regard the transfer as complete.

### **5.21.4 Banking API security**

Essential controls include:

- TLS.
- Strong client authentication.
- Customer authentication.
- Authorization and entitlement checks.
- Transaction signing where appropriate.
- Idempotency.
- Rate limiting.
- Input validation.
- Account ownership validation.
- Audit logging.
- Sensitive-data protection.
- Fraud monitoring.
- Secure key management.

Authentication alone is not sufficient. A user authenticated to the application must still be authorized to access the specific account and initiate the requested transaction.

## **5.22 — Banking System Reliability and Availability**

Banking systems are critical financial infrastructure.

Their design must account for failures involving:

- Database availability.
- Network connectivity.
- Storage.
- Application services.
- External payment networks.
- HSMs.
- Message brokers.
- Data centers.
- Cloud infrastructure.
- Human operations.

### **5.22.1 High-availability architecture**

```
                  CLIENT CHANNELS
                         |
                         v
                    LOAD BALANCER
                         |
               +---------+---------+
               |                   |
               v                   v
          APP NODE A           APP NODE B
               |                   |
               +---------+---------+
                         |
                         v
                  DATABASE CLUSTER
                    /         \
                   v           v
              PRIMARY       REPLICA
                   |
                   v
             BACKUP STORAGE
```

This is a simplified architecture. A replica is not automatically a backup, and replication does not eliminate logical data corruption or erroneous financial postings.

### **5.22.2 Recovery concepts**

**RPO — Recovery Point Objective**

The maximum acceptable amount of data loss measured in time.

**RTO — Recovery Time Objective**

The target duration within which a service should be restored.

Example:

| Metric | Illustrative target |
| ------ | ------------------- |
| RPO    | 5 minutes           |
| RTO    | 30 minutes          |

These are example targets, not universal banking requirements.

### **5.22.3 Banking resilience requirements**

- Database backups.
- Point-in-time recovery.
- Replication monitoring.
- Disaster recovery.
- Business continuity.
- Failover testing.
- Data integrity verification.
- Reconciliation after recovery.
- Transaction replay controls.
- Recovery of external transaction status.
- Controlled restoration of service.

A recovered payment system must not simply resume accepting traffic. It must also determine which transactions were committed, which were not, and which remain uncertain.

## **5.23 — Banking Systems in Nepal**

Nepal's banking and payment environment includes commercial banks, development banks, finance companies, microfinance institutions, payment service providers, payment system operators, and national financial infrastructure.

[Nepal Rastra Bank (NRB) - the official site of the Central Bank of Nepal](https://images.openai.com/static-rsc-4/7FK22SKwuVrsu0rkQEzGALa8uQzE4ZZ3Au4JL90MAt7xJwz4kzhrsCgxtS3kZ86OZ0m8etT1yHwbR-NetrFb_VjsW02-nJWWNA2jRTWp25TancKIneSOnV_yXzqPp7zPmf71VigDSHsJRfy9c_rYIGVb_8eqpIz_DeousHNZZCs?purpose=inline)

[Why the private sector is spooked | Nepali Times](https://images.openai.com/static-rsc-4/f3Rui6PupZ4a9dbzOQRe2guihgKrBi0QqulJ4bjIyk_XT1u72gu4hSeRpLKsL7FfRw33ayL711x9j7HBpGPYIQGHnEhVnBniPUxjz86t6wowwKrA062K5ICBa3d75td3pZBtVyKwxEv1CgkfQBPNAteGps2LLWqglKHMTr4wm5E?purpose=inline)

[Empowering women through a #DigitALL Nepal](https://images.openai.com/static-rsc-4/-o3f6CbUl2N2dBxgvQq45V7TbXj5J_4pQk5m8nGaO72oevF0YOEG7muxR3TDD5lJXLNimGHlyq4w8v9-qFnAoVbZFFZSB1N3UnlqfmJ9I2VXV3Q0Y8D3Ee1uRQeCTO-jV2fgN60RV79WucaCCBpYMssDoVnvReZdP6BZLJar-zI?purpose=inline)

10

### **5.23.1 Nepal Rastra Bank**

Nepal Rastra Bank is Nepal's central bank and performs central banking and regulatory functions.

Its responsibilities include monetary policy, banking supervision, currency management, and oversight of relevant payment-system activities under applicable laws and regulations.

### **5.23.2 Commercial banking infrastructure**

Commercial banks operate systems for:

- Customer onboarding.
- KYC and AML controls.
- Deposits.
- Lending.
- Payments.
- Cards.
- Branch banking.
- Mobile and internet banking.
- Financial reporting.
- Settlement and reconciliation.

### **5.23.3 Payment infrastructure participants**

Examples of organizations and services within Nepal's payment ecosystem include:

- Nepal Clearing House Limited.
- Fonepay.
- SCT.
- connectIPS.
- eSewa.
- Khalti.

These organizations and products have different legal roles, network arrangements, and services. They should not be treated as interchangeable.

### **5.23.4 Engineering implications for Nepal**

A Nepal-focused banking and payment platform should account for:

- NPR transaction processing.
- Domestic bank and financial institution identifiers.
- Domestic payment-system connectivity.
- QR interoperability.
- Bank-to-bank transfer arrangements.
- Regulatory reporting.
- KYC and AML/CFT requirements.
- Merchant settlement.
- Transaction limits.
- Dispute handling.
- Local accounting and operational requirements.
- Foreign exchange and cross-border compliance where applicable.

For implementation, always verify current NRB directives, circulars, licensing conditions, and the relevant payment-system operating rules rather than relying on an old architecture document.

## **5.24 — Practical Engineering Project: Build a Miniature Core Banking Ledger**

**Project objective:** Design a simplified banking ledger capable of maintaining customer deposit accounts and executing internal transfers.

### **5.24.1 Functional requirements**

The system should support:

1. Customer creation.
2. Account creation.
3. Account status management.
4. Deposit.
5. Withdrawal.
6. Internal transfer.
7. Balance inquiry.
8. Transaction history.
9. Reversal.
10. Financial journal.
11. Idempotency.
12. Reconciliation.

### **5.24.2 Architecture**

```
                  CLIENT APPLICATION
                          |
                          v
                     DJANGO REST
                          |
                          v
                   ACCOUNT SERVICE
                          |
             +------------+------------+
             |                         |
             v                         v
       CUSTOMER MODULE            TRANSACTION MODULE
             |                         |
             +------------+------------+
                          |
                          v
                    LEDGER SERVICE
                          |
             +------------+------------+
             |                         |
             v                         v
        POSTGRESQL                   REDIS
     Financial Authority       Cache / Coordination
             |
             v
       JOURNAL ENTRIES
             |
             v
       GENERAL LEDGER
             |
             v
       RECONCILIATION
```

### **5.24.3 Suggested database entities**

| Entity               | Responsibility                 |
| -------------------- | ------------------------------ |
| customers            | Customer identity              |
| customer_documents   | KYC documents and verification |
| accounts             | Banking accounts               |
| account_holders      | Customer-account relationships |
| currencies           | Currency definitions           |
| ledger_accounts      | Accounting accounts            |
| journal_transactions | Financial transaction headers  |
| journal_entries      | Debit and credit entries       |
| holds                | Reserved funds                 |
| idempotency_records  | Duplicate request protection   |
| reversals            | Reversal relationships         |
| audit_events         | Traceable operational events   |

### **5.24.4 Suggested API endpoints**

```
POST   /api/v1/customers
GET    /api/v1/customers/{id}

POST   /api/v1/accounts
GET    /api/v1/accounts/{id}
GET    /api/v1/accounts/{id}/balance

POST   /api/v1/deposits
POST   /api/v1/withdrawals
POST   /api/v1/transfers

GET    /api/v1/transactions/{id}
GET    /api/v1/accounts/{id}/transactions

POST   /api/v1/transactions/{id}/reversal
GET    /api/v1/reconciliation/reports
```

### **5.24.5 Financial invariants**

The project must enforce the following:

**Invariant 1 — Balanced journal**

\\[ \sum D = \sum C \\]

**Invariant 2 — No unauthorized negative balance**

An account cannot be debited beyond its permitted available balance unless an approved overdraft or credit facility explicitly allows it.

**Invariant 3 — Idempotent financial operation**

The same logical request cannot create multiple unintended financial postings.

**Invariant 4 — Immutable posted history**

Posted financial entries must not be silently edited or deleted.

**Invariant 5 — Currency consistency**

Transactions must use valid currencies, with explicit rules for cross-currency operations.

**Invariant 6 — Complete traceability**

Every financial entry must be traceable to its originating transaction.

**Invariant 7 — Controlled reversal**

Every reversal must reference an eligible original transaction and follow the applicable reversal rules.

### **5.24.6 Testing strategy**

| Test category          | Example                                  |
| ---------------------- | ---------------------------------------- |
| Unit testing           | Debit/credit calculation                 |
| Integration testing    | Transfer across accounts                 |
| Concurrency testing    | Simultaneous withdrawals                 |
| Idempotency testing    | Duplicate transfer requests              |
| Failure testing        | Database failure during posting          |
| Recovery testing       | Restart after transaction timeout        |
| Accounting testing     | Balanced journals                        |
| Security testing       | Unauthorized account access              |
| Reconciliation testing | Compare internal and external records    |
| Audit testing          | Reconstruct complete transaction history |

## **5.25 — Common Banking Architecture Mistakes**

| Mistake                                         | Consequence                              | Correct approach                                    |
| ----------------------------------------------- | ---------------------------------------- | --------------------------------------------------- |
| Treating balance as a simple mutable field      | Financial history becomes unreliable     | Maintain ledger-based financial records             |
| Using floating-point for money                  | Precision errors                         | Use integer minor units or exact decimal arithmetic |
| Treating Redis as the financial source of truth | Loss or inconsistency of financial state | Maintain durable authoritative records              |
| Updating debit and credit separately            | Unbalanced financial entries             | Atomic journal posting                              |
| Deleting erroneous transactions                 | Loss of auditability                     | Compensating entries and reversals                  |
| Ignoring concurrent requests                    | Overspending and inconsistent balances   | Concurrency controls                                |
| Treating timeout as failure                     | Duplicate payments                       | Unknown-state handling and status inquiry           |
| Mixing customer and account identity            | Poor domain modeling                     | Separate customer and account entities              |
| Treating authorization as settlement            | Incorrect transaction status             | Explicit financial lifecycle                        |
| Using logs as the only audit trail              | Incomplete financial reconstruction      | Durable financial audit records                     |

## **5.26 — Chapter 05 Knowledge Checklist**

### **Banking architecture**

- Understand core banking systems.
- Distinguish centralized and distributed banking.
- Understand CBS modules.
- Distinguish banks, PSPs, and PSOs.
- Understand customer and account relationships.

### **Banking operations**

- Understand customer onboarding and KYC.
- Understand account lifecycle.
- Understand deposit management.
- Understand loan management.
- Understand interest, fees, and repayment.

### **Financial accounting**

- Understand assets, liabilities, equity, revenue, and expenses.
- Understand debit and credit.
- Explain double-entry accounting.
- Understand the Chart of Accounts.
- Distinguish subledger and General Ledger.

### **Ledger engineering**

- Understand authorization, posting, clearing, and settlement.
- Distinguish ledger balance and available balance.
- Understand holds and reservations.
- Implement atomic financial transactions.
- Understand append-only financial history.
- Implement idempotency.
- Understand reversals and adjustments.
- Understand financial reconciliation.

### **Technical implementation**

- Design a PostgreSQL ledger schema.
- Use integer minor units or exact decimal arithmetic.
- Enforce balanced journals.
- Handle concurrent financial requests.
- Understand Redis's appropriate role.
- Design secure banking APIs.
- Test transaction failures and recovery.
- Understand RPO, RTO, backup, and disaster recovery.

# **Chapter 05 — Progress**

**Volume III — Fintech and Payment Systems Engineering**

# **5 / 24**

**20.83% volume completion**

5 completed · 19 remaining

**Completed chapters**

1. Foundations of Money, Finance, and Payment Systems
2. Evolution and History of Financial Systems and Payments
3. Financial Institutions, Participants, and Payment Ecosystem
4. Payment Instruments, Channels, and Transaction Models
5. Banking Systems, Core Banking, and Financial Ledgers

**Next — Chapter 06: Card Payment Ecosystems: Issuing, Acquiring, and Schemes**

Chapter 06 will examine the complete card-payment ecosystem, including the four-party model, card schemes, issuers, acquirers, processors, BIN/IIN, PAN, card lifecycle, authorization routing, interchange, merchant discount rates, clearing, settlement, and the technical relationships between issuing and acquiring platforms.