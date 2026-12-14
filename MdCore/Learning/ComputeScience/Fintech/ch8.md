# **Volume III — Fintech and Payment Systems Engineering**

# **Chapter 08 — EMV, Contactless, NFC, and Card Transaction Engineering**

CHAPTER 08 OF 24 · CARD TECHNOLOGY AND TRANSACTION PROTOCOLS

## **1. Introduction to EMV**

EMV is a global technical specification framework for secure payment transactions using integrated circuit payment cards and compatible payment devices.

The name EMV originated from the organizations Europay, Mastercard, and Visa, which established the original specifications. EMV technology has since evolved through EMVCo, which manages specifications and interoperability initiatives.

EMV provides the technical foundation for chip-based and contactless card transactions.

Its primary objectives include:

- Improving payment-card authentication.
- Reducing counterfeit-card fraud.
- Supporting secure cardholder verification.
- Defining terminal-card communication.
- Supporting issuer authentication.
- Enabling transaction cryptography.
- Providing interoperability between payment devices and payment applications.
- Supporting contact and contactless payment environments.

EMV is not a complete payment-processing system. It defines important parts of the interaction between a payment device and a payment application, while authorization, routing, clearing, and settlement involve additional payment infrastructure.

## **1.1 Magnetic stripe versus EMV chip**

A magnetic stripe stores static information that can be copied and reproduced.

An EMV chip is capable of executing cryptographic operations and generating transaction-specific authentication data.

| Characteristic                  | Magnetic stripe              | EMV chip                               |
| ------------------------------- | ---------------------------- | -------------------------------------- |
| Data storage                    | Magnetic encoding            | Integrated circuit                     |
| Transaction authentication      | Primarily static data        | Dynamic cryptographic processing       |
| Counterfeit resistance          | Relatively weak              | Stronger when correctly implemented    |
| Card-terminal interaction       | Stripe reading               | APDU communication                     |
| Transaction-specific cryptogram | No equivalent EMV cryptogram | Supported                              |
| Offline processing              | Limited                      | Supported by applicable configurations |
| Contactless support             | Not inherent                 | Supported by contactless EMV           |

EMV does not eliminate every payment fraud category. Lost and stolen cards, social engineering, account takeover, merchant fraud, and compromised terminals remain relevant threats.

## **1.2 EMV ecosystem**

```
+-------------------------+
|       PAYMENT CARD      |
|                         |
| EMV Chip                |
| Application Data        |
| Cryptographic Functions |
+------------+------------+
             |
             | Contact / NFC
             |
             v
+-------------------------+
|      POS TERMINAL       |
|                         |
| EMV Kernel              |
| Terminal Application   |
| Risk Management         |
| Cardholder Verification|
+------------+------------+
             |
             | Authorization Request
             |
             v
+-------------------------+
|      ACQUIRER HOST      |
+------------+------------+
             |
             v
+-------------------------+
|      PAYMENT SWITCH     |
+------------+------------+
             |
             v
+-------------------------+
|       CARD SCHEME       |
+------------+------------+
             |
             v
+-------------------------+
|         ISSUER          |
|                         |
| Card Validation         |
| Cryptogram Validation   |
| Risk Assessment         |
| Authorization Decision  |
+-------------------------+
```

The card and terminal execute a defined protocol, but the issuer generally makes the online authorization decision.

# **2. EMV Architecture and Specification Structure**

EMV is not a single protocol document. It is a collection of specifications defining different parts of payment acceptance.

## **2.1 Major specification families**

| Specification family                  | Main responsibility                                         |
| ------------------------------------- | ----------------------------------------------------------- |
| EMV Contact Chip                      | Contact chip-card interaction                               |
| EMV Contactless                       | Contactless payment interaction                             |
| EMV Contactless Kernel specifications | Payment-application processing for contactless transactions |
| EMV Card Personalization              | Card application data and personalization concepts          |
| EMV 3-D Secure                        | Authentication in remote card-not-present environments      |
| EMV Secure Remote Commerce            | Remote commerce payment experiences                         |
| EMVCo Tokenisation                    | Payment tokenization framework                              |
| EMV Level 1                           | Physical and electrical interface compliance                |
| EMV Level 2                           | Payment kernel software compliance                          |
| EMV Level 3                           | End-to-end payment acceptance integration testing           |

These families address different technical problems. EMV 3-D Secure, for example, is not the same protocol as contact chip processing.

## **2.2 Four major EMV participants**

1. **Card:** Holds the payment application and performs card-side processing.
2. **Terminal:** Runs the EMV kernel and terminal risk-management logic.
3. **Acquirer:** Receives and forwards the transaction.
4. **Issuer:** Validates the transaction and returns an authorization decision.

The payment scheme coordinates the rules and interoperability requirements between participants.

## **2.3 EMV kernel**

An EMV kernel is the software component responsible for implementing a defined payment-application protocol.

It processes card or contactless-device interaction according to the applicable EMV specification.

Responsibilities include:

- Application selection.
- Data exchange.
- Processing restrictions.
- Cardholder verification coordination.
- Terminal risk management.
- Cryptogram processing.
- Issuer authentication.
- Completion and outcome determination.

The payment application normally integrates with the kernel through an approved interface.

```
+--------------------------------------+
|          POS PAYMENT APP             |
|                                      |
| Purchase / Refund / Reversal         |
| Merchant Interface                   |
| Transaction Management               |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|             EMV INTERFACE            |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|              EMV KERNEL              |
|                                      |
| Application Selection                |
| Data Exchange                        |
| Risk Management                      |
| CVM Processing                       |
| Cryptogram Processing                |
| Issuer Authentication                |
+-------------------+------------------+
                    |
                    v
+--------------------------------------+
|          CARD READER / NFC           |
+--------------------------------------+
```

A terminal may support multiple payment applications and kernels, depending on its market and certification requirements.

# **3. EMV Contact Transaction Architecture**

A contact EMV transaction uses an inserted chip card.

Communication takes place through the card's electrical interface using the ISO/IEC 7816 family of standards and relevant EMV specifications.

## **3.1 Physical interaction**

The card is inserted into the reader.

The terminal establishes communication with the chip and performs the protocol exchange required to process the selected payment application.

The card is not simply read like a storage device. It actively participates in the transaction.

## **3.2 APDU communication**

EMV card communication uses Application Protocol Data Units (APDUs).

An APDU is a structured message exchanged between a terminal and a smart card.

There are two major categories:

- Command APDU: sent by the terminal to the card.
- Response APDU: returned by the card.

A command APDU conceptually contains:

| Field | Meaning                  |
| ----- | ------------------------ |
| CLA   | Instruction class        |
| INS   | Instruction              |
| P1    | Instruction parameter 1  |
| P2    | Instruction parameter 2  |
| Lc    | Length of command data   |
| Data  | Command payload          |
| Le    | Expected response length |

A response APDU generally contains:

| Field         | Meaning                   |
| ------------- | ------------------------- |
| Response Data | Returned application data |
| SW1           | Status word byte 1        |
| SW2           | Status word byte 2        |

Status words communicate the result of the card operation.

For example, a successful operation may use the conventional success status `9000`, although the meaning of other status words depends on the command and specification.

## **3.3 Simplified APDU exchange**

```
TERMINAL                         CHIP CARD
   |                                |
   |------ SELECT APPLICATION ----->|
   |                                |
   |<----- APPLICATION RESPONSE ----|
   |                                |
   |------ READ RECORD ------------>|
   |                                |
   |<----- RECORD DATA -------------|
   |                                |
   |------ PROCESSING COMMAND ----->|
   |                                |
   |<----- PROCESSING RESPONSE -----|
   |                                |
   |------ GENERATE AC ------------>|
   |                                |
   |<----- CRYPTOGRAM RESPONSE -----|
   |                                |
```

This is an illustrative protocol sequence. Actual commands, ordering, and data objects depend on the EMV application and transaction conditions.

# **4. EMV Transaction Lifecycle**

A contact EMV transaction involves several logical phases.

## **4.1 High-level transaction flow**

```
             CARD INSERTED
                   |
                   v
          APPLICATION SELECTION
                   |
                   v
          APPLICATION INITIALIZATION
                   |
                   v
             READ CARD DATA
                   |
                   v
         PROCESSING RESTRICTIONS
                   |
                   v
         OFFLINE DATA AUTHENTICATION
                   |
                   v
          CARDHOLDER VERIFICATION
                   |
                   v
          TERMINAL RISK MANAGEMENT
                   |
                   v
          TERMINAL ACTION ANALYSIS
                   |
                   v
            GENERATE AC #1
                   |
          +--------+---------+
          |        |         |
          v        v         v
        ARQC      TC        AAC
          |
          v
     ONLINE AUTHORIZATION
          |
          v
      ISSUER RESPONSE
          |
          v
       COMPLETION
          |
          v
      FINAL OUTCOME
```

The phases are related but should not be confused with the entire financial transaction lifecycle.

For example, EMV card processing and issuer authorization are different stages.

## **4.2 Phase 1 — Application selection**

A payment card can contain one or more payment applications.

The terminal and card determine which mutually supported application should be used.

The terminal identifies candidate applications based on the applications it supports and the card's advertised application information.

## **4.3 Phase 2 — Application initialization**

The terminal establishes the selected application's processing context.

This includes receiving application-related information and determining the records and data required for subsequent processing.

## **4.4 Phase 3 — Card data reading**

The terminal retrieves the required application data from the card.

The card's records may contain:

- Application identifiers.
- Card application information.
- Application usage controls.
- Expiration information.
- Cardholder verification capabilities.
- Offline authentication data.
- Issuer-related information.

The data is encoded using defined EMV data-object structures.

## **4.5 Phase 4 — Processing restrictions**

The terminal evaluates whether the card application can be used for the requested transaction.

Examples include:

- Application version compatibility.
- Application validity period.
- Application usage controls.
- Domestic or international transaction restrictions.
- Supported transaction type.

## **4.6 Phase 5 — Offline data authentication**

Offline Data Authentication (ODA) provides a mechanism for validating card authenticity without requiring an online issuer connection for that specific authentication step.

The main mechanisms include:

- Static Data Authentication (SDA).
- Dynamic Data Authentication (DDA).
- Combined DDA/Application Cryptogram Generation (CDA).

Their availability and support depend on the card and terminal configuration.

Detailed certificate and CAPK validation is covered later in this chapter.

## **4.7 Phase 6 — Cardholder verification**

The terminal determines how cardholder verification should be performed.

The relevant methods and rules are covered in Section 11.

## **4.8 Phase 7 — Terminal risk management**

The terminal evaluates transaction risk based on configured parameters.

This can include:

- Floor limits.
- Random transaction selection.
- Velocity or frequency controls.
- Exception-file checks.
- Terminal action analysis.

The objective is to determine whether the transaction should proceed online, be approved offline when permitted, or be declined.

## **4.9 Phase 8 — Terminal action analysis**

The terminal combines the results of the applicable risk-management processes and determines the appropriate next action.

## **4.10 Phase 9 — Generate Application Cryptogram**

The terminal requests the card to generate an application cryptogram.

The card's response may indicate:

- Online authorization requested.
- Transaction approved offline.
- Transaction declined offline.

These outcomes are represented by different cryptogram types.

# **5. EMV Data Objects and TLV Encoding**

EMV uses structured data objects to exchange information between cards and terminals.

One important encoding method is BER-TLV.

TLV stands for:

- Tag.
- Length.
- Value.

## **5.1 TLV structure**

```
+-------------+-------------+-------------------+
| TAG         | LENGTH      | VALUE             |
+-------------+-------------+-------------------+
| Data Type   | Data Length | Actual Data       |
+-------------+-------------+-------------------+
```

For example, the following illustrative TLV:

```
5F2A 02 0840
```

Can be interpreted as:

| Field  | Value  |
| ------ | ------ |
| Tag    | `5F2A` |
| Length | `02`   |
| Value  | `0840` |

Tag `5F2A` represents the Transaction Currency Code in EMV. The value is encoded according to the relevant currency-code representation.

## **5.2 Common EMV tags**

The following tags are useful for understanding EMV data and debugging payment integrations.

| Tag    | Name                            | Purpose                                                        |
| ------ | ------------------------------- | -------------------------------------------------------------- |
| `4F`   | ADF Name                        | Application identifier                                         |
| `50`   | Application Label               | Human-readable application label                               |
| `57`   | Track 2 Equivalent Data         | Card application track-equivalent data                         |
| `5A`   | Application PAN                 | Primary Account Number                                         |
| `5F20` | Cardholder Name                 | Cardholder name, if provided                                   |
| `5F24` | Application Expiration Date     | Application expiration                                         |
| `5F2A` | Transaction Currency Code       | Transaction currency                                           |
| `82`   | Application Interchange Profile | Card application capabilities                                  |
| `84`   | Dedicated File Name             | Selected application name                                      |
| `95`   | Terminal Verification Results   | Terminal risk and processing results                           |
| `9A`   | Transaction Date                | Transaction date                                               |
| `9B`   | Transaction Status Information  | Transaction processing status                                  |
| `9C`   | Transaction Type                | Type of transaction                                            |
| `9F02` | Amount, Authorised              | Authorized amount                                              |
| `9F03` | Amount, Other                   | Other amount                                                   |
| `9F10` | Issuer Application Data         | Issuer-defined application data                                |
| `9F26` | Application Cryptogram          | Transaction cryptogram                                         |
| `9F27` | Cryptogram Information Data     | Cryptogram type information                                    |
| `9F33` | Terminal Capabilities           | Terminal capabilities                                          |
| `9F34` | CVM Results                     | Cardholder verification results                                |
| `9F36` | Application Transaction Counter | Card transaction counter                                       |
| `9F37` | Unpredictable Number            | Terminal-generated unpredictable value                         |
| `9F38` | PDOL                            | Processing Options Data Object List                            |
| `9F41` | Transaction Sequence Counter    | Terminal transaction sequence counter                          |
| `9F66` | Terminal Transaction Qualifiers | Contactless terminal capabilities and transaction requirements |

These tags are not all present in every transaction. Their use depends on the selected application, transaction interface, and relevant specification.

## **5.3 BER-TLV parsing**

A robust TLV parser must correctly handle:

- Single-byte and multi-byte tags.
- Short and extended length encodings.
- Constructed and primitive data objects.
- Nested structures.
- Malformed input.
- Unexpected lengths.
- Duplicate or conflicting tags.
- Maximum message sizes.

A parser should never assume that a tag is always represented by a single byte.

### **Example conceptual Rust model**

```
struct Tlv<'a> {
    tag: Vec<u8>,
    value: &'a [u8],
}

fn parse_tlv(input: &[u8]) -> Result<Vec<Tlv<'_>>, TlvError> {
    // Validate tag boundaries.
    // Decode BER length.
    // Check length against available input.
    // Validate maximum allowed sizes.
    // Return parsed objects.
    todo!()
}
```

A production implementation must use bounded parsing and explicit error handling. It should also enforce the relevant EMV-specific data-object rules rather than assuming every valid BER-TLV object is valid EMV transaction data.

# **6. Application Identifiers (AID)**

An Application Identifier identifies a payment application.

AID-based selection enables a terminal to determine which payment application it can use with a card.

## **6.1 AID structure**

An AID generally consists of:

- Registered Application Provider Identifier (RID).
- Proprietary Application Identifier Extension (PIX), where applicable.

The RID identifies the registered application provider. The PIX identifies an application or implementation under that provider.

## **6.2 Example**

```
AID
 |
 +-- RID
 |
 +-- PIX
```

A terminal maintains a configuration of supported applications and associated selection parameters.

This configuration is critical because incorrect AID configuration can cause:

- Application selection failure.
- Unintended application selection.
- Incorrect payment behavior.
- Interoperability problems.

## **6.3 Candidate application selection**

```
CARD
 |
 | Advertises supported applications
 v
TERMINAL
 |
 | Compares with configured AIDs
 v
CANDIDATE LIST
 |
 | Applies selection rules
 v
SELECTED APPLICATION
 |
 v
EMV PROCESSING
```

A terminal may support partial AID matching in applicable configurations. However, matching behavior must follow the relevant payment-application rules and scheme requirements.

# **7. Processing Options and PDOL**

After application selection, the terminal and card exchange information required to initialize transaction processing.

A key mechanism is the Processing Options Data Object List (PDOL).

## **7.1 What is PDOL?**

The PDOL is a list of data objects requested by the card application.

It tells the terminal which values it should provide when requesting processing options.

Depending on the application, requested information can include:

- Transaction amount.
- Other amount.
- Terminal country code.
- Transaction currency code.
- Transaction date.
- Transaction type.
- Terminal capabilities.
- Unpredictable number.

## **7.2 Processing Options Data**

The terminal constructs the required data according to the PDOL definition and sends it through the relevant processing command.

The card returns Application Interchange Profile (AIP) and Application File Locator (AFL) information, which guide subsequent processing.

```
CARD
 |
 | Returns PDOL definition
 v
TERMINAL
 |
 | Builds requested transaction data
 v
PROCESSING OPTIONS COMMAND
 |
 v
CARD
 |
 | Returns AIP and AFL
 v
TERMINAL
 |
 | Reads required records
 v
TRANSACTION PROCESSING
```

The AIP describes supported application capabilities.

The AFL identifies records that the terminal needs to read.

An incorrect PDOL parser or data-construction implementation can cause transaction failures even when the physical card reader works correctly.

# **8. EMV Offline Data Authentication**

Offline Data Authentication helps a terminal evaluate the authenticity of a payment card's application data.

It is based on public-key cryptography and certificate validation.

## **8.1 Why offline authentication exists**

An issuer may not be contacted for every step of a transaction.

A terminal therefore needs a mechanism to authenticate relevant card data locally, subject to the card and terminal's supported capabilities.

Offline authentication does not replace online authorization.

It is one part of the transaction security process.

## **8.2 SDA — Static Data Authentication**

Static Data Authentication verifies signed static application data.

The terminal checks the card's signed data using public-key information rooted in trusted issuer-related certificate infrastructure.

Its limitation is that it does not provide the same dynamic authentication properties as DDA or CDA.

## **8.3 DDA — Dynamic Data Authentication**

Dynamic Data Authentication uses card-generated dynamic data to support authentication.

It provides stronger protection against simple copying of static card data.

## **8.4 CDA — Combined DDA/Application Cryptogram Generation**

Combined DDA/Application Cryptogram Generation combines dynamic authentication with transaction cryptogram generation.

This can help bind authentication evidence to the transaction processing context.

## **8.5 Comparison**

| Mechanism | Authentication type  | Main characteristic                                     |
| --------- | -------------------- | ------------------------------------------------------- |
| SDA       | Static               | Validates signed static data                            |
| DDA       | Dynamic              | Uses dynamic card-generated authentication data         |
| CDA       | Dynamic and combined | Links dynamic authentication with cryptogram generation |

The mechanisms are not interchangeable. The supported method depends on card capabilities, terminal capabilities, application configuration, and applicable payment requirements.

# **9. CAPK and Certificate Validation**

CAPK means Certification Authority Public Key.

It is a foundational part of EMV public-key certificate validation.

The terminal uses trusted public-key information to validate certificate chains associated with card applications.

This is particularly important when processing offline data authentication.

## **9.1 CAPK hierarchy**

A simplified hierarchy:

```
PAYMENT SCHEME / CA
        |
        | Certification Authority Public Key
        v
      CAPK
        |
        | Validates issuer certificate
        v
 ISSUER PUBLIC KEY CERTIFICATE
        |
        | Validates card public key
        v
 CARD PUBLIC KEY CERTIFICATE
        |
        v
 CARD AUTHENTICATION
```

This is a conceptual hierarchy. Actual certificate processing includes defined EMV data structures, signed fields, hashes, key recovery, and certificate-expiration checks.

## **9.2 CAPK components**

A CAPK record commonly includes:

- RID.
- Certification Authority Public Key Index.
- Public-key modulus.
- Public-key exponent.
- Hash algorithm identifier.
- Public-key algorithm identifier.
- Expiration information.
- Checksum or integrity value, as required by the applicable format.

The RID and key index are used to identify the appropriate certification authority key for certificate validation.

## **9.3 CAPK lookup**

The terminal identifies the relevant key using information associated with the payment application.

Conceptually:

```
SELECTED APPLICATION
        |
        v
      RID + CA INDEX
        |
        v
    TERMINAL CAPK STORE
        |
        +---- Key Found?
                |
          +-----+-----+
          |           |
          v           v
        YES           NO
          |           |
          v           v
   VALIDATE CHAIN   AUTHENTICATION
                    CANNOT PROCEED
                    AS REQUIRED
```

An absent, expired, invalid, or incorrectly configured CAPK may cause offline authentication to fail.

The resulting transaction outcome depends on the EMV rules, terminal risk-management configuration, card capabilities, and the remaining transaction path.

It should not be assumed that every CAPK failure automatically means a financial decline.

## **9.4 CAPK lifecycle management**

CAPKs must be managed carefully.

Operational controls include:

1. Obtain keys from an authorized and trusted source.
2. Verify the integrity of the key data.
3. Confirm RID and key index.
4. Validate algorithm and key parameters.
5. Check applicable expiration information.
6. Deploy through controlled configuration management.
7. Maintain deployment audit records.
8. Track key replacement and retirement.
9. Test representative cards and transaction scenarios.
10. Monitor terminal fleets for configuration consistency.

## **9.5 CAPK troubleshooting**

| Symptom                                  | Possible cause                               |
| ---------------------------------------- | -------------------------------------------- |
| Offline authentication failure           | CAPK missing                                 |
| Certificate validation failure           | Incorrect key or index                       |
| Authentication failure on selected cards | Incomplete CAPK set                          |
| Intermittent transaction behavior        | Inconsistent terminal configuration          |
| Validation failure after update          | Incorrect CAPK deployment                    |
| Certificate rejected                     | Expiration or certificate validation problem |

A CAPK issue should be investigated at the terminal configuration and EMV diagnostic level rather than treated as a generic network failure.

# **10. Terminal Risk Management**

EMV defines terminal-side risk-management mechanisms that influence transaction processing.

These mechanisms help determine whether a transaction can be processed offline or should be sent online.

## **10.1 Main terminal risk-management mechanisms**

- Floor limits.
- Random transaction selection.
- Velocity checking where applicable.
- Exception-file checking.
- Terminal action analysis.

The exact mechanisms available depend on the application and transaction interface.

## **10.2 Floor limits**

A floor limit is a configured threshold used in transaction risk management.

A terminal may use it to determine whether certain transactions require online authorization.

It should not be confused with the merchant's maximum transaction limit or the cardholder's credit limit.

## **10.3 Random transaction selection**

A terminal may select some otherwise eligible transactions for online processing based on configured parameters.

This helps improve risk management where offline approval is permitted.

## **10.4 Terminal Verification Results (TVR)**

TVR is a data object that records the results of certain terminal verification and risk-management checks.

It helps communicate relevant terminal findings during transaction processing.

It may reflect conditions such as:

- Offline authentication failure.
- Application expiration.
- Application usage restrictions.
- Cardholder verification failure.
- Terminal risk-management outcomes.

The TVR is not an authorization response. It is one of the inputs used in EMV processing.

## **10.5 Terminal Action Codes**

Terminal Action Codes (TACs) are terminal configuration values used in terminal action analysis.

They include:

- TAC Denial.
- TAC Online.
- TAC Default.

They are evaluated with the applicable Issuer Action Codes (IACs) and TVR information.

The result determines whether the terminal requests an online transaction, declines, or proceeds with an offline outcome when permitted.

# **11. Cardholder Verification Methods (CVM)**

Cardholder Verification Methods are mechanisms used to establish that the person presenting the payment instrument is authorized to use it.

The method depends on card capabilities, terminal capabilities, transaction conditions, and applicable rules.

## **11.1 Common CVMs**

| CVM                    | Description                                                        |
| ---------------------- | ------------------------------------------------------------------ |
| Online PIN             | PIN verified by the issuer or an authorized processing environment |
| Offline plaintext PIN  | PIN verified by the chip under applicable controls                 |
| Offline enciphered PIN | PIN presented in protected form for card verification              |
| Signature              | Cardholder signature                                               |
| No CVM                 | No additional cardholder verification                              |
| Consumer Device CVM    | Verification performed by the consumer device, where supported     |

The exact available methods vary by payment application and acceptance environment.

## **11.2 CVM List**

The card may provide a CVM List defining supported verification methods and associated conditions.

The terminal evaluates this list against its capabilities and transaction conditions.

The terminal records relevant results in the CVM Results data object.

## **11.3 CVM processing architecture**

```
CARD CVM INFORMATION
         |
         v
TERMINAL CAPABILITIES
         |
         v
TRANSACTION CONDITIONS
         |
         v
CVM PROCESSING
         |
    +----+-----+
    |          |
    v          v
SUPPORTED   NOT SUPPORTED
    |          |
    v          v
PERFORM CVM  APPLY RULES
    |          |
    +----+-----+
         |
         v
     CVM RESULTS
```

A terminal must distinguish successful cardholder verification from successful financial authorization.

A successful PIN verification does not itself mean that the payment has been approved.

# **12. Application Cryptograms**

Application cryptograms are central to EMV transaction authentication.

They are generated by the card application using transaction-related information and cryptographic keys.

The three major cryptogram types are:

1. Application Request Cryptogram (ARQC).
2. Transaction Certificate (TC).
3. Application Authentication Cryptogram (AAC).

## **12.1 ARQC**

The ARQC is generated when the card requests online authorization.

The terminal forwards relevant transaction data to the acquirer and issuer through the payment infrastructure.

The issuer validates the transaction and the cryptographic information according to the applicable payment scheme.

## **12.2 TC**

A Transaction Certificate represents an offline approval outcome generated by the card application when applicable transaction conditions permit.

It does not mean the transaction has gone through the ordinary online issuer authorization path.

## **12.3 AAC**

An Application Authentication Cryptogram represents a decline outcome at the EMV application level.

The precise transaction outcome and subsequent handling depend on the application and terminal processing rules.

## **12.4 Comparison**

| Cryptogram | Meaning                               | Typical outcome  |
| ---------- | ------------------------------------- | ---------------- |
| ARQC       | Online authorization requested        | Send online      |
| TC         | Transaction certificate               | Offline approval |
| AAC        | Application authentication cryptogram | Decline          |

## **12.5 First and second Generate AC**

EMV transaction processing may involve two Generate AC stages.

The first request allows the card to provide an initial transaction outcome.

If online authorization is required, the terminal sends the authorization request to the issuer environment.

After receiving the issuer response, the terminal may request a second cryptogram based on the applicable response and transaction conditions.

Conceptually:

```
                TERMINAL
                    |
                    v
             FIRST GENERATE AC
                    |
                    v
                  CARD
                    |
          +---------+---------+
          |         |         |
          v         v         v
        ARQC       TC        AAC
          |
          v
      ONLINE REQUEST
          |
          v
        ISSUER
          |
          v
     ISSUER RESPONSE
          |
          v
     SECOND GENERATE AC
          |
          v
        CARD
          |
          v
    FINAL EMV OUTCOME
```

The second cryptogram is not an unconditional requirement for every transaction. Its use depends on the transaction path and relevant application rules.

# **13. Issuer Authentication and Issuer Scripts**

After online authorization, the issuer may provide information that the terminal passes to the card application.

## **13.1 Issuer Authentication**

Issuer Authentication allows the card to validate issuer-provided authentication information.

It helps establish that the response information originates from an authorized issuer environment.

## **13.2 Issuer Scripts**

Issuer scripts allow an issuer to send instructions to the card for execution.

Examples of broad purposes include:

- Updating card application state.
- Modifying certain card parameters.
- Managing selected application functions.

Scripts are processed according to EMV-defined rules and card capabilities.

Their execution results may be reported through the transaction completion process.

A terminal must not arbitrarily execute, modify, or reinterpret issuer script data.

# **14. Contactless Payments and NFC**

Contactless payment acceptance uses radio-frequency communication between a payment device and terminal.

NFC is based on short-range communication technology and supports several interaction modes.

EMV contactless payment processing uses defined payment application specifications on top of the contactless communication environment.

## **14.1 NFC operating modes**

NFC technology supports different modes, including:

- Reader/writer mode.
- Card emulation mode.
- Peer-to-peer mode.

In a typical payment acceptance scenario, the POS acts as the reader and the card or mobile device acts as the contactless payment instrument.

## **14.2 Contactless transaction architecture**

```
       CONTACTLESS CARD
              |
              | RF Communication
              |
              v
       +--------------+
       | NFC ANTENNA  |
       +--------------+
              |
              v
       +--------------+
       | NFC CONTROLLER|
       +--------------+
              |
              v
       +--------------+
       | EMV KERNEL   |
       +--------------+
              |
              v
       +--------------+
       | PAYMENT APP  |
       +--------------+
              |
              v
       PAYMENT HOST
```

The NFC controller manages the physical contactless communication layer. The payment kernel manages the applicable payment application protocol.

## **14.3 Contactless transaction lifecycle**

A simplified flow:

1. Terminal activates the contactless field.
2. Card or mobile device enters the communication field.
3. Device detection and communication initialization occur.
4. Payment application selection is performed.
5. Required application data is exchanged.
6. Contactless risk-management rules are evaluated.
7. Cardholder verification requirements are evaluated.
8. Cryptographic transaction processing occurs.
9. The terminal determines the next processing action.
10. The transaction is completed or sent online as applicable.

Contactless processing has its own timing, interface, and kernel requirements. It should not simply be treated as contact EMV with a different physical connector.

# **15. Contactless Kernels and Configuration**

A contactless kernel implements the rules required for a specific contactless payment application.

Different payment schemes and application families may use different kernels or kernel specifications.

## **15.1 Kernel responsibilities**

- Contactless application selection.
- Contactless data exchange.
- Transaction processing.
- Risk management.
- Cardholder verification coordination.
- Transaction outcome determination.
- Communication with the terminal application.

## **15.2 Terminal configuration**

Contactless configuration may include:

- Supported AIDs.
- Kernel parameters.
- Contactless transaction limits.
- CVM requirements.
- Terminal capabilities.
- Country and currency configuration.
- Scheme-specific settings.

Incorrect configuration can lead to:

- Application selection failures.
- Unexpected cardholder verification.
- Transaction declines.
- Inconsistent behavior across card products.
- Interoperability problems.

## **15.3 Configuration governance**

Configuration must be controlled centrally and deployed through an approved process.

A useful configuration record should track:

```
Terminal Configuration
  |
  +-- Configuration ID
  +-- Version
  +-- Effective Date
  +-- Device Model
  +-- Supported AIDs
  +-- Kernel Versions
  +-- Contactless Parameters
  +-- Country / Currency
  +-- Approval Reference
  +-- Deployment Status
```

This is an important link between EMV engineering and the TMS architecture discussed in Chapter 11.

# **16. EMV Level 1, Level 2, and Level 3 Testing**

EMV testing is divided into different layers.

Understanding these levels is essential when developing, integrating, and deploying payment terminals.

## **16.1 Level 1 — Physical and electrical interface**

Level 1 concerns the physical communication interface.

For contact devices, this includes the relevant electrical and mechanical interface requirements.

For contactless devices, it includes the relevant RF and communication-interface requirements.

Examples of test areas include:

- Electrical characteristics.
- Communication timing.
- Signal behavior.
- Physical interface compliance.
- Contactless RF performance.
- Interoperability at the physical interface level.

## **16.2 Level 2 — Payment kernel software**

Level 2 concerns the payment kernel's implementation of the relevant EMV application protocol.

Test areas include:

- Application selection.
- Data exchange.
- Transaction processing.
- Risk-management behavior.
- Cardholder verification processing.
- Cryptogram processing.
- Protocol compliance.

## **16.3 Level 3 — End-to-end integration**

Level 3 concerns the interaction between the terminal and the payment acceptance environment.

It includes the integration of:

- Terminal.
- Payment application.
- Acquirer host.
- Payment network.
- Issuer processing environment.
- Relevant scheme requirements.

Typical areas include:

- Authorization message mapping.
- Transaction types.
- Online and offline behavior.
- Reversal handling.
- Terminal configuration.
- Host response processing.
- End-to-end interoperability.

## **16.4 Comparison**

| Level | Focus                  | Primary question                                           |
| ----- | ---------------------- | ---------------------------------------------------------- |
| L1    | Physical interface     | Does the hardware interface work correctly?                |
| L2    | Payment kernel         | Does the kernel implement the required protocol correctly? |
| L3    | End-to-end integration | Does the complete acceptance solution work correctly?      |

A terminal passing one level does not automatically prove compliance with the others.

Certification requirements and approval processes depend on the applicable EMVCo and payment-scheme programs.

# **17. EMV Data Mapping to ISO 8583**

EMV data collected by the terminal must be represented appropriately in the authorization message sent to the acquiring infrastructure.

ISO 8583 is widely used for card transaction messaging.

EMV data is commonly carried in a dedicated chip-data field in applicable ISO 8583 implementations.

## **17.1 EMV-to-ISO 8583 mapping**

A simplified conceptual mapping:

| EMV data                        | Typical ISO 8583 mapping                       |
| ------------------------------- | ---------------------------------------------- |
| Application Cryptogram          | DE 55                                          |
| TVR                             | DE 55                                          |
| Application Interchange Profile | DE 55                                          |
| Transaction Date                | DE 55 and/or other message fields              |
| Transaction Amount              | DE 4                                           |
| Transaction Currency            | Relevant scheme/acquirer-defined field mapping |
| POS Entry Mode                  | DE 22                                          |
| Terminal ID                     | DE 41                                          |
| Merchant ID                     | DE 42                                          |
| STAN                            | DE 11                                          |
| RRN                             | DE 37                                          |

The precise mapping varies by scheme, acquirer, ISO 8583 profile, and processor implementation.

## **17.2 DE 55 — ICC System Related Data**

DE 55 commonly carries EMV chip data in TLV format.

A conceptual example:

```
ISO 8583 Authorization Request
|
+-- DE 2   PAN or tokenized account reference
+-- DE 3   Processing Code
+-- DE 4   Amount
+-- DE 11  STAN
+-- DE 22  POS Entry Mode
+-- DE 41  Terminal ID
+-- DE 42  Merchant ID
+-- DE 55  EMV Data
```

DE 55 is not simply a copy of all data read from the card.

It should contain the relevant data elements required by the receiving processor and payment application.

## **17.3 Mapping architecture**

```
EMV KERNEL
    |
    v
EMV DATA OBJECTS
    |
    v
EMV TLV PROCESSOR
    |
    v
PAYMENT MESSAGE MAPPER
    |
    v
ISO 8583 MESSAGE
    |
    v
ACQUIRER HOST
```

The message mapper should be independently tested.

It must validate mandatory data, preserve correct lengths, handle binary fields correctly, and avoid introducing invalid or inconsistent values.

# **18. EMV Testing and Debugging**

EMV debugging requires visibility into protocol-level behavior.

A generic transaction failure message is insufficient for diagnosing complex card and terminal interoperability problems.

## **18.1 Diagnostic categories**

| Category              | Examples                                           |
| --------------------- | -------------------------------------------------- |
| Reader                | Card detection and electrical communication        |
| APDU                  | Command and response failures                      |
| Application selection | AID mismatch                                       |
| Data reading          | Missing or malformed record                        |
| Authentication        | SDA, DDA, or CDA failure                           |
| CAPK                  | Missing, invalid, or expired key                   |
| CVM                   | Unsupported or unsuccessful verification           |
| Risk management       | Incorrect parameter configuration                  |
| Cryptogram            | Unexpected or invalid cryptogram                   |
| Online authorization  | Host rejection or communication failure            |
| Completion            | Issuer authentication or script processing failure |
| Contactless           | RF, kernel, or timing failure                      |
| Message mapping       | Invalid DE 55 or incorrect field encoding          |

## **18.2 EMV trace analysis**

A useful diagnostic trace records:

- Transaction correlation identifier.
- Terminal model.
- Kernel version.
- Application version.
- Interface type.
- Selected AID.
- APDU command and response metadata.
- Processing phase.
- Relevant error codes.
- Configuration version.
- Final outcome.

Sensitive values must be protected. Full PAN, PIN-related data, cryptographic keys, and prohibited authentication data must not be exposed in ordinary application logs.

Use approved diagnostic mechanisms and controlled test cards or test environments.

## **18.3 Test scenarios**

A comprehensive EMV test suite should cover:

**Contact transactions**

- Supported application.
- Unsupported application.
- Expired application.
- Offline authentication success.
- Offline authentication failure.
- Online authorization.
- Offline approval where permitted.
- Decline.
- Card removal and interruption.

**Contactless transactions**

- Supported card.
- Unsupported card.
- Mobile wallet.
- CVM-required transaction.
- No-CVM transaction where permitted.
- Transaction limit conditions.
- RF interruption.
- Contactless kernel error.

**Authorization and recovery**

- Approved authorization.
- Declined authorization.
- Host timeout.
- Lost response.
- Reversal.
- Duplicate transaction prevention.
- Status inquiry.
- Issuer script processing.

# **19. EMV Security Considerations**

EMV improves card authentication, but its security depends on correct implementation and configuration.

## **19.1 Key security**

- Protect private keys and symmetric keys.
- Use approved key-management processes.
- Restrict cryptographic operations.
- Protect CAPK integrity.
- Maintain appropriate key and certificate lifecycle controls.
- Avoid exposing cryptographic secrets in logs or diagnostics.

## **19.2 Terminal security**

- Enforce secure boot.
- Verify application integrity.
- Restrict debug interfaces.
- Protect terminal configuration.
- Validate firmware updates.
- Monitor tamper events.
- Secure communication with acquiring infrastructure.

## **19.3 Data protection**

- Minimize cardholder-data exposure.
- Mask account numbers where required.
- Prevent prohibited sensitive authentication data storage.
- Encrypt data in transit.
- Control diagnostic exports.
- Apply appropriate retention policies.

## **19.4 Operational security**

- Maintain approved kernel versions.
- Manage AID and CAPK configuration.
- Monitor terminal configuration drift.
- Control software deployment.
- Test updates before production rollout.
- Preserve transaction traceability.

# **20. Advanced Engineering: EMV Software Design**

An EMV implementation should be modular and independently testable.

## **20.1 Suggested software modules**

```
emv/
|
+-- application_selection/
|
+-- apdu/
|
+-- tlv/
|
+-- application_data/
|
+-- processing_options/
|
+-- record_reader/
|
+-- offline_authentication/
|
+-- capk/
|
+-- processing_restrictions/
|
+-- cardholder_verification/
|
+-- terminal_risk_management/
|
+-- action_analysis/
|
+-- cryptogram/
|
+-- issuer_authentication/
|
+-- issuer_scripts/
|
+-- completion/
|
+-- diagnostics/
```

## **20.2 Suggested Rust module boundaries**

| Module        | Responsibility                         |
| ------------- | -------------------------------------- |
| `apdu`        | APDU construction and response parsing |
| `tlv`         | BER-TLV parsing and encoding           |
| `aid`         | Application identifier handling        |
| `records`     | Application record interpretation      |
| `capk`        | CAPK storage and lookup                |
| `oda`         | Offline authentication orchestration   |
| `cvm`         | Cardholder verification processing     |
| `risk`        | Terminal risk-management decisions     |
| `cryptogram`  | Cryptogram data handling               |
| `completion`  | Transaction completion processing      |
| `diagnostics` | Structured diagnostic reporting        |

A production EMV kernel is a standards-intensive and certification-sensitive component. Building one from scratch requires careful specification study, formal testing, and applicable approval. For production payment acceptance, use appropriately approved kernel implementations and validated vendor interfaces.

## **20.3 Design principles**

1. Treat every card response as untrusted input.
2. Use bounded parsing.
3. Validate lengths before accessing data.
4. Avoid integer overflow in offset calculations.
5. Distinguish missing data from malformed data.
6. Keep kernel state transitions explicit.
7. Maintain deterministic error handling.
8. Separate payment application logic from kernel internals.
9. Maintain versioned configuration.
10. Build repeatable test suites using approved test environments.

# **21. Common EMV Engineering Mistakes**

| Mistake                                                    | Consequence                            |
| ---------------------------------------------------------- | -------------------------------------- |
| Treating NFC as the EMV protocol                           | Incorrect architecture assumptions     |
| Treating all TLV tags as one byte                          | Parser failures                        |
| Ignoring PDOL definitions                                  | Incorrect processing initialization    |
| Using incomplete CAPK configuration                        | Authentication failures                |
| Confusing ARQC with approval                               | Incorrect transaction interpretation   |
| Treating TC as online issuer approval                      | Incorrect reporting                    |
| Ignoring second Generate AC where required                 | Incomplete transaction processing      |
| Logging unrestricted card data                             | Sensitive-data exposure                |
| Using incorrect AID configuration                          | Application selection failure          |
| Assuming L1 approval means complete terminal certification | Incomplete certification               |
| Treating a timeout as a decline                            | Duplicate or inconsistent transactions |
| Ignoring kernel version compatibility                      | Interoperability failures              |

# **22. Integrated Engineering Exercise**

## **Project: Build an EMV Transaction Processing Architecture**

**Objective:** Design the EMV subsystem of an Android or RTOS-based POS terminal and integrate it with an acquiring backend.

### **22.1 System architecture**

```
+------------------------------------------------+
|                  POS TERMINAL                  |
|                                                |
|  +------------------------------------------+  |
|  |          PAYMENT APPLICATION             |  |
|  +--------------------+---------------------+  |
|                       |                        |
|  +--------------------v---------------------+  |
|  |               EMV ADAPTER                |  |
|  +--------------------+---------------------+  |
|                       |                        |
|  +--------------------v---------------------+  |
|  |               EMV KERNEL                 |  |
|  |                                          |  |
|  | AID / APDU / TLV / ODA / CVM / Risk      |  |
|  | Cryptogram / Completion                  |  |
|  +--------------------+---------------------+  |
|                       |                        |
|  +--------------------v---------------------+  |
|  |           CARD READER / NFC              |  |
|  +------------------------------------------+  |
|                                                |
+------------------------+-----------------------+
                         |
                         v
                 ISO 8583 MAPPER
                         |
                         v
                   TLS CHANNEL
                         |
                         v
+------------------------------------------------+
|               ACQUIRER BACKEND                 |
|                                                |
| ISO 8583 Gateway                               |
| Transaction Switch                             |
| HSM                                            |
| Issuer Connectivity                            |
| Transaction Database                           |
| Reconciliation                                 |
+------------------------------------------------+
```

### **22.2 Required design deliverables**

1. EMV transaction state machine.
2. APDU communication architecture.
3. BER-TLV parser specification.
4. AID configuration model.
5. PDOL and AFL processing design.
6. CAPK inventory and deployment model.
7. ODA processing design.
8. CVM processing model.
9. Terminal risk-management configuration.
10. Cryptogram handling model.
11. ISO 8583 DE 55 mapping.
12. EMV diagnostic and test strategy.

### **22.3 Example EMV transaction data model**

```
emv_transactions
----------------
id
terminal_id
transaction_id
interface_type
aid
kernel_version
application_version
transaction_amount
currency
transaction_type
tvr
tsi
cvm_results
cryptogram_type
transaction_status
created_at
```

A production system must carefully determine which fields can be stored, how they are protected, and which sensitive values must never be persisted.

### **22.4 Practical exercises**

**Exercise A — TLV interpretation**

Interpret the following conceptual sequence:

```
9F02 06 000000001000
5F2A 02 0840
9C   01 00
9F37 04 A1B2C3D4
```

Identify each tag, length, and value.

**Exercise B — CAPK configuration**

Design a CAPK inventory model that supports:

- RID.
- Key index.
- Key metadata.
- Expiration.
- Deployment status.
- Device model compatibility.
- Configuration version.
- Audit history.

**Exercise C — Transaction recovery**

Design the behavior for this situation:

```
1. Card transaction begins.
2. Card generates ARQC.
3. Terminal sends authorization request.
4. Issuer approves.
5. Response is lost.
6. Terminal times out.
```

Your design must explain how the terminal recovers the original transaction without submitting an uncontrolled duplicate.

**Exercise D — Testing**

Build a test matrix covering:

- Contact EMV.
- Contactless EMV.
- Application selection.
- ODA.
- CVM.
- ARQC.
- TC.
- AAC.
- CAPK errors.
- DE 55 mapping.
- Authorization timeout.
- Reversal.

# **23. Chapter Knowledge Checklist**

- Explain EMV architecture and its role in card payments.
- Distinguish contact EMV from contactless EMV.
- Explain APDU command and response structures.
- Understand BER-TLV encoding.
- Recognize common EMV tags.
- Explain AID, RID, and PIX.
- Explain PDOL, AIP, and AFL.
- Understand SDA, DDA, and CDA.
- Explain CAPK and certificate validation.
- Understand terminal risk management.
- Explain TVR, TSI, TAC, and IAC.
- Understand CVM and CVM Results.
- Distinguish ARQC, TC, and AAC.
- Understand first and second Generate AC processing.
- Explain issuer authentication and issuer scripts.
- Understand NFC and contactless kernel architecture.
- Distinguish EMV L1, L2, and L3.
- Understand EMV data mapping into ISO 8583 DE 55.
- Design EMV diagnostics and test scenarios.
- Explain EMV security and certification considerations.

# **24. Chapter Summary**

EMV provides the technical foundation for secure chip and contactless payment interactions.

Its most important engineering components are:

1. Card-terminal APDU communication.
2. Application selection through AIDs.
3. Structured data exchange through BER-TLV.
4. Processing initialization through PDOL, AIP, and AFL.
5. Offline Data Authentication through SDA, DDA, and CDA.
6. CAPK-based certificate validation.
7. Cardholder Verification Methods.
8. Terminal risk management.
9. Application cryptograms: ARQC, TC, and AAC.
10. Issuer authentication and script processing.
11. Contactless NFC and kernel architecture.
12. Integration with ISO 8583 authorization messaging.

For payment-system engineers, understanding EMV means understanding how the terminal and chip cooperate to establish transaction authenticity before the transaction enters the wider acquiring and issuing infrastructure.

## **Chapter 08 — Progress**

Completed

**Volume III — Fintech and Payment Systems Engineering**

# **33.33%**

8 / 24 chapters completed · 16 remaining

**Completed chapters**

1. Foundations of Money, Finance, and Payment Systems
2. Evolution and History of Financial Systems and Payments
3. Financial Institutions, Participants, and Payment Ecosystem
4. Payment Instruments, Channels, and Transaction Models
5. Banking Systems, Core Banking, and Financial Ledgers
6. Card Payment Ecosystems: Issuing, Acquiring, and Schemes
7. POS Terminals, Payment Devices, and Acceptance Infrastructure
8. EMV, Contactless, NFC, and Card Transaction Engineering

**Next — Chapter 09: PIN Security, Cryptography, HSM, and Payment Key Management**

Upcoming focus:

1. Cryptographic foundations for payment systems.
2. Symmetric and asymmetric cryptography.
3. DES, 3DES, AES, RSA, and ECC in payment environments.
4. PIN security architecture.
5. PIN blocks and ISO 9564.
6. HSM architecture and operational models.
7. Payment cryptographic key hierarchies.
8. TMK, TPK, ZMK, ZPK, and related key concepts.
9. Key ceremonies and dual control.
10. Key rotation, compromise, revocation, and destruction.
11. HSM integration with payment switches and TMS.
12. PCI PIN Security and cryptographic governance.