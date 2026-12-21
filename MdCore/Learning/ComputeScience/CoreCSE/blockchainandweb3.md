

# 21 · BLOCKCHAIN & WEB3

## 21.1 Blockchain Fundamentals

### Blockchain

**Definition:** A blockchain is a replicated, append-oriented distributed ledger in which blocks of data are cryptographically linked and maintained according to a consensus protocol.

A blockchain combines:

- Distributed systems.
- Cryptographic hashing.
- Digital signatures.
- Data structures.
- Peer-to-peer networking.
- Consensus protocols.
- Economic incentives, in some systems.

### Block Structure

A simplified block:

```text
+---------------------------------------+
|              BLOCK HEADER             |
+---------------------------------------+
| Previous Block Hash                   |
| Merkle Root                           |
| Timestamp                             |
| Nonce / Consensus Data                 |
| Difficulty / Version / Other Metadata |
+---------------------------------------+
|              BLOCK BODY               |
+---------------------------------------+
| Transaction 1                         |
| Transaction 2                         |
| Transaction 3                         |
| ...                                   |
+---------------------------------------+
```

The exact header structure differs between blockchain implementations. Bitcoin and Ethereum, for example, have substantially different block formats.

### Cryptographic Linking

Each block commits to the preceding block through a cryptographic reference.

```text
BLOCK 100             BLOCK 101             BLOCK 102
+-----------+         +-----------+         +-----------+
| Data      |         | Data      |         | Data      |
| Prev Hash |         | Prev Hash |         | Prev Hash |
| Hash: A   |<--------| Hash: A   |<--------| Hash: B   |
+-----------+         +-----------+         +-----------+
```

Changing historical data changes its cryptographic commitment. Subsequent references would no longer match.

However, cryptographic linking does not make historical modification mathematically impossible. Security depends on consensus, economic incentives, validator or miner distribution, and the cost of rewriting history.

### Merkle Trees

A Merkle tree is a hash-based structure that efficiently commits to a collection of data items.

```text
                 ROOT HASH
                /         \
             H(AB)       H(CD)
             /  \        /  \
           H(A) H(B)   H(C) H(D)
            |    |      |    |
           T1   T2     T3   T4
```

Benefits:

- Efficient inclusion proofs.
- Compact verification.
- Detection of changes to individual records.
- Efficient synchronization of large datasets.

A Merkle proof can demonstrate that a transaction belongs to a committed block without transmitting every transaction in that block.

### Blockchain Properties

| Property | Meaning | Qualification |
|---|---|---|
| Immutability | Historical changes are difficult to accept | Depends on consensus and governance |
| Decentralization | Control is distributed | Degree varies by network |
| Transparency | Ledger data can be publicly inspectable | Privacy and permissioning vary |
| Pseudonymity | Addresses need not reveal real identities | Activity can often be analyzed |
| Replication | Multiple participants maintain ledger state | Replication models differ |
| Verifiability | Participants can verify protocol rules | Requires correct software and data |

**Important distinction:** A distributed database is not automatically a blockchain. A blockchain combines a particular data structure and validation model with a distributed agreement mechanism.

### Blockchain Categories

| Type | Access | Typical governance |
|---|---|---|
| Public permissionless | Open participation | Protocol and community governance |
| Private permissioned | Restricted participants | One organization |
| Consortium | Selected organizations | Shared governance |
| Hybrid | Public and restricted components | Mixed governance |

**Recall:** *Blockchain = replicated state + cryptographic commitments + consensus.*

---

## 21.2 Cryptographic Foundations

Blockchain systems depend on cryptographic primitives to establish integrity, ownership, and authorization.

### Cryptographic Hash Functions

A cryptographic hash function maps arbitrary-length input to a fixed-length digest.

\[
H(m)=d
\]

Where:

- \(m\) = input message.
- \(H\) = hash function.
- \(d\) = fixed-length digest.

Important properties:

- Deterministic output.
- Preimage resistance.
- Second-preimage resistance.
- Collision resistance.
- Avalanche effect.

Examples:

| Algorithm | Typical use |
|---|---|
| SHA-256 | Bitcoin hashing and general integrity |
| Keccak-256 | Ethereum-related hashing |
| SHA-3 | Standardized cryptographic hashing |
| BLAKE2 | Efficient hashing |
| BLAKE3 | High-performance hashing |

Bitcoin uses SHA-256 in its proof-of-work process. Ethereum uses Keccak-256 for several protocol-level hashing operations; Keccak-256 is not identical to standardized SHA3-256.

### Digital Signatures

Digital signatures allow a participant to authorize a message using a private key.

```text
              PRIVATE KEY
                   |
                   v
              SIGN MESSAGE
                   |
                   v
              SIGNATURE
                   |
                   v
        MESSAGE + SIGNATURE
                   |
                   v
           PUBLIC VERIFICATION
                   |
                   v
          VALID / INVALID
```

A simplified mathematical representation:

\[
\sigma = Sign(sk,m)
\]

\[
Verify(pk,m,\sigma) \in \{true,false\}
\]

Where:

- \(sk\) = private key.
- \(pk\) = public key.
- \(m\) = message.
- \(\sigma\) = signature.

Common signature schemes include:

- ECDSA.
- EdDSA.
- Schnorr signatures.
- BLS signatures.

Different blockchains use different signature algorithms and transaction authorization models.

### Public-Key Cryptography

A wallet typically controls one or more private keys, from which public keys and addresses may be derived.

Private keys must remain secret. Public keys and addresses can be shared.

**Important:** An address is not necessarily a public key. Address derivation depends on the blockchain and account model.

### Elliptic Curve Cryptography

Elliptic curve cryptography provides public-key cryptographic operations using algebraic structures over finite fields.

A simplified elliptic curve equation:

\[
y^2 = x^3 + ax + b
\]

For suitable parameters, points on the curve form a group.

Private-key multiplication of a generator point produces a public key:

\[
Q = dG
\]

Where:

- \(d\) = private scalar.
- \(G\) = generator point.
- \(Q\) = public point.

The reverse problem—recovering \(d\) from \(Q\)—is computationally difficult for appropriately selected curves and parameters.

### Key Derivation and Wallet Standards

Common wallet concepts:

- Seed phrase.
- Entropy.
- Mnemonic encoding.
- Seed derivation.
- Hierarchical deterministic wallets.
- Derivation paths.
- Extended public/private keys.

Standards and families include:

- BIP-32: Hierarchical deterministic wallets.
- BIP-39: Mnemonic code for generating deterministic keys.
- BIP-44: Multi-account hierarchy for deterministic wallets.

A mnemonic is not simply a password. It represents sensitive recovery material from which wallet keys can be derived.

### Zero-Knowledge Proofs

A zero-knowledge proof allows a prover to demonstrate that a statement is true without revealing the underlying secret information.

The classic properties are:

1. Completeness.
2. Soundness.
3. Zero knowledge.

Example:

A user proves they satisfy an eligibility condition without revealing their complete identity record.

Applications:

- Private transactions.
- Identity and credential verification.
- Scaling proofs.
- Selective disclosure.
- Confidential computation.

**Recall:** *Hashing commits; signatures authorize; public keys verify; zero-knowledge proofs demonstrate without revealing.*

---

## 21.3 Distributed Systems and Consensus

### Why Consensus Is Necessary

In a distributed network, independent participants may receive messages in different orders, experience failures, or disagree about the current state.

Consensus mechanisms establish an accepted ordering or state-transition history.

```text
       NODE A          NODE B          NODE C
          |               |               |
          +---------------+---------------+
                          |
                    PROPOSE DATA
                          |
                          v
                  VALIDATE / AGREE
                          |
                          v
                   ACCEPTED STATE
```

### Consensus Requirements

Depending on the protocol, important properties include:

- Agreement.
- Validity.
- Termination or liveness.
- Fault tolerance.
- Safety.
- Finality.

**Safety:** Honest participants do not accept conflicting finalized histories under the protocol's assumptions.

**Liveness:** The system continues making progress under the assumed network and fault conditions.

### Proof of Work

In Proof of Work, miners compete to find a valid block hash satisfying a difficulty target.

Simplified condition:

\[
Hash(BlockHeader) < Target
\]

A miner repeatedly varies data such as the nonce until a valid result is found.

Characteristics:

- Permissionless participation.
- Computational competition.
- Energy consumption.
- Probabilistic confirmation.
- Security tied to mining economics and hash power.

Bitcoin uses Proof of Work.

### Proof of Stake

In Proof of Stake, validators participate by locking or committing stake according to protocol rules.

Typical functions:

- Propose blocks.
- Attest to blocks.
- Participate in finality.
- Receive rewards.
- Face penalties or slashing for specified misconduct.

Characteristics:

- No mining race of the PoW type.
- Economic security based on stake.
- Validator selection and participation rules.
- Protocol-specific finality and slashing.

Ethereum transitioned to Proof of Stake in 2022.

### Byzantine Fault Tolerance

Byzantine fault tolerance addresses failures in which participants may behave arbitrarily or maliciously.

In classical BFT models, a system with \(n\) participants can tolerate up to \(f\) Byzantine participants when:

\[
n \geq 3f+1
\]

For example, four participants can tolerate one Byzantine participant under the assumptions of the corresponding classical model.

This is not a universal rule for every consensus protocol. Network assumptions, synchrony, validator structure, and protocol design matter.

### Consensus Comparison

| Mechanism | Main idea | Typical trade-off |
|---|---|---|
| PoW | Computational work | Energy and throughput |
| PoS | Economic stake | Stake concentration and protocol complexity |
| PBFT-style | Multi-round voting | Communication overhead |
| Delegated PoS | Elected or selected validators | Governance concentration |
| Avalanche-style | Repeated probabilistic sampling | Protocol-specific assumptions |

### DAG-Based Ledgers

A Directed Acyclic Graph is a data structure in which directed edges do not form cycles.

DAG-based ledgers may organize transactions or events in a graph rather than a single linear block sequence.

```text
       A -----> C -----> F
        \       ^       ^
         \     /       /
          v   /       /
           B -----> D
                    |
                    v
                    E
```

A DAG is not itself a consensus algorithm. A DAG-based system still needs a protocol to determine validity, ordering, conflict resolution, and finality.

**Recall:** *Consensus is about agreement; DAG and blockchain describe data organization, not necessarily the same thing as consensus.*

---

## 21.4 Bitcoin Architecture

### Bitcoin Overview

Bitcoin is a decentralized peer-to-peer payment system that maintains a shared transaction ledger through Proof of Work.

Core components:

- Bitcoin nodes.
- Transaction validation.
- UTXO ledger model.
- Digital signatures.
- Mining.
- Block propagation.
- Difficulty adjustment.
- Peer-to-peer networking.

### UTXO Model

Bitcoin uses the Unspent Transaction Output model.

A UTXO represents an output created by a previous transaction that has not yet been spent.

```text
TRANSACTION A
     |
     v
+----------+       +----------+
| Output 1 |       | Output 2 |
| 0.5 BTC  |       | 0.3 BTC  |
+----------+       +----------+
     |                  |
     v                  v
   Spent              Unspent
                        |
                        v
                 Available UTXO
```

A transaction consumes existing UTXOs and creates new outputs.

### Transaction Structure

A simplified Bitcoin transaction contains:

- Version.
- Inputs.
- Outputs.
- Locktime.
- Witness data where applicable.

Each input references a previous transaction output.

Each output specifies a value and a spending condition, commonly expressed through a locking script.

### Change Outputs

Suppose a wallet controls one UTXO worth 1 BTC and wants to send 0.3 BTC.

Illustrative transaction:

| Item | Amount |
|---|---:|
| Input | 1.000 BTC |
| Recipient output | 0.300 BTC |
| Change output | 0.699 BTC |
| Transaction fee | 0.001 BTC |

The wallet creates a new change output for itself.

### Mining and Block Rewards

Miners:

1. Collect eligible transactions.
2. Construct a candidate block.
3. Calculate the block header hash.
4. Search for a valid Proof of Work.
5. Broadcast the candidate block.
6. Receive the block reward and transaction fees if the block is accepted under network rules.

### Bitcoin Script

Bitcoin Script is a stack-based scripting system used to define spending conditions.

It supports transaction authorization conditions, but is intentionally more limited than a general-purpose smart-contract platform.

### Confirmation and Finality

Bitcoin confirmations are probabilistic.

As more blocks build on top of a transaction's block, the practical cost of reversing that history generally increases.

There is no absolute universal confirmation count suitable for every transaction value or risk model.

### Bitcoin Scaling

Important approaches include:

- Segregated Witness (SegWit).
- Transaction batching.
- Lightning Network.
- Taproot.
- Fee estimation and mempool management.

**Recall:** *Bitcoin = UTXOs + signatures + Proof of Work + decentralized validation.*

---

## 21.5 Ethereum Architecture

### Ethereum Overview

Ethereum is a programmable blockchain that supports accounts, transactions, smart contracts, and a general-purpose execution environment.

Core components:

- Execution layer.
- Consensus layer.
- Ethereum Virtual Machine.
- Accounts.
- Transactions.
- Gas.
- Smart contracts.
- Validators.
- State.

### Account-Based Model

Ethereum uses an account-based state model.

Two major account categories:

| Type | Description |
|---|---|
| Externally Owned Account (EOA) | Controlled by a private key |
| Contract Account | Controlled by deployed contract code |

An account can have:

- Address.
- Balance.
- Nonce.
- Code, for contract accounts.
- Storage, for contract accounts.

### Ethereum Transaction

A transaction can:

- Transfer ETH.
- Invoke a smart contract.
- Deploy a smart contract.

A simplified transaction includes:

- Sender.
- Recipient or contract creation indicator.
- Value.
- Nonce.
- Gas limit.
- Fee parameters.
- Input data.
- Signature.

### Gas

Gas measures computational and resource consumption for Ethereum operations.

A transaction's fee depends on gas used and applicable fee parameters.

In the EIP-1559 model:

\[
TransactionFee =
GasUsed \times (BaseFee + PriorityFee)
\]

The actual effective fee is subject to the transaction's fee cap and network conditions.

The base fee is burned under the protocol's fee mechanism, while the priority fee incentivizes block proposers.

### Ethereum Virtual Machine

The EVM executes contract bytecode in a deterministic execution environment.

```text
Solidity / Vyper
       |
       v
  Compiler
       |
       v
  EVM Bytecode
       |
       v
  Transaction
       |
       v
  EVM Execution
       |
       v
  State Transition
```

All validating nodes must agree on the result of valid state transitions.

### Ethereum State

Ethereum state includes account balances, nonces, contract code, and contract storage.

Ethereum uses authenticated data structures to commit to state and other block data.

**Recall:** *Ethereum = account-based state + EVM + gas-metered execution + smart contracts.*

---

## 21.6 Smart Contract Engineering

### Smart Contracts

A smart contract is a program deployed to a blockchain and executed according to the network's protocol.

A contract can:

- Maintain state.
- Validate conditions.
- Transfer digital assets.
- Interact with other contracts.
- Emit events.
- Enforce protocol-defined rules.

A smart contract does not automatically have legal status as a contract. Legal enforceability depends on jurisdiction, agreement, and applicable law.

### Solidity

Solidity is a high-level programming language commonly used for EVM-compatible smart contracts.

Example:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleStorage {
    uint256 private value;

    function set(uint256 newValue) external {
        value = newValue;
    }

    function get() external view returns (uint256) {
        return value;
    }
}
```

This is a minimal storage example, not a production contract.

### Contract Components

| Component | Purpose |
|---|---|
| State variables | Persist contract data |
| Functions | Execute contract operations |
| Modifiers | Apply reusable access conditions |
| Events | Emit logs for external observers |
| Errors | Define structured failure conditions |
| Constructor | Initialize contract deployment |
| Inheritance | Reuse and extend contract behavior |
| Interfaces | Define callable function specifications |
| Libraries | Reuse common logic |

### Function Mutability

| Modifier | Meaning |
|---|---|
| `view` | Reads state without modifying it |
| `pure` | Does not read or modify contract state |
| `payable` | Can receive native cryptocurrency |
| None | May modify state, subject to function behavior |

### Storage, Memory and Calldata

Solidity distinguishes data locations.

- **Storage:** Persistent contract state.
- **Memory:** Temporary data during execution.
- **Calldata:** Read-only call input data.

Incorrect data-location choices can cause unnecessary gas consumption or implementation errors.

### Events and Logs

Contracts can emit events for off-chain applications.

Example:

```solidity
event PaymentRecorded(
    address indexed payer,
    uint256 amount
);
```

Events are useful for:

- Indexing.
- Monitoring.
- Analytics.
- User-interface updates.
- Off-chain integration.

Events are not a substitute for contract state when the contract itself needs to read the information later.

### Access Control

Common approaches:

- Owner-based access.
- Role-based permissions.
- Multi-signature authorization.
- Timelocks.
- Governance-controlled permissions.

A contract must carefully define who can:

- Pause operations.
- Upgrade logic.
- Withdraw funds.
- Change critical parameters.
- Grant or revoke roles.

### Upgradeability

Smart contracts are often treated as immutable once deployed. Upgradeability introduces mechanisms for changing logic while preserving a contract address or storage arrangement.

Common patterns:

- Proxy contracts.
- Transparent proxies.
- Universal Upgradeable Proxy Standard (UUPS).
- Beacon proxies.
- Diamond pattern.

Upgradeability creates additional risks involving storage layout, administrator privileges, initialization, and malicious upgrades.

**Recall:** *Smart contracts are public state machines; deployment is easy, safe upgrades and secure state management are difficult.*

---

## 21.7 Smart Contract Security

### Common Vulnerabilities

| Vulnerability | Explanation |
|---|---|
| Reentrancy | External calls enable unexpected repeated execution |
| Access control failure | Unauthorized users invoke privileged functions |
| Integer errors | Arithmetic or conversion mistakes |
| Oracle manipulation | External data is manipulated |
| Front-running | Transactions are reordered or acted upon |
| Denial of service | Contract operations become unavailable |
| Signature replay | A signature is reused in an unintended context |
| Incorrect initialization | Contract is deployed with unsafe initial state |
| Upgradeability flaw | Proxy or implementation is improperly controlled |
| Flash-loan abuse | Temporary capital is used to exploit protocol assumptions |

### Reentrancy

A vulnerable pattern:

```text
User requests withdrawal
         |
         v
Contract sends funds
         |
         v
External contract executes
         |
         v
Callback re-enters withdrawal
         |
         v
Unexpected repeated execution
```

Mitigations include:

- Checks-effects-interactions.
- Reentrancy guards.
- Careful external-call design.
- State invariants.
- Auditing.

### Checks-Effects-Interactions

A common safe coding principle:

1. Validate conditions.
2. Update internal state.
3. Interact with external contracts.

This reduces certain reentrancy risks but does not replace comprehensive security analysis.

### Front-Running and MEV

**Front-running:** An actor uses knowledge of a pending transaction to submit a transaction intended to execute first.

**MEV (Maximal Extractable Value):** Value that block producers or other transaction-ordering participants can obtain through transaction inclusion, exclusion, or ordering.

Related concepts:

- Sandwich attacks.
- Arbitrage.
- Liquidation ordering.
- Transaction censorship.
- Private transaction submission.

### Smart Contract Testing

Important testing techniques:

- Unit testing.
- Integration testing.
- Fuzz testing.
- Property-based testing.
- Invariant testing.
- Static analysis.
- Symbolic execution.
- Formal verification.

Tools:

- Foundry.
- Hardhat.
- Slither.
- Echidna.
- Mythril.
- Certora (formal verification platform).

### Audit Principles

A contract audit should examine:

- Business logic.
- Authorization.
- Asset accounting.
- External calls.
- Arithmetic.
- Oracle assumptions.
- Upgrade paths.
- Governance.
- Economic attack scenarios.
- Deployment configuration.

**Recall:** *Smart contract security requires code correctness, state invariants, economic analysis, and operational controls.*

---

## 21.8 Web3 Architecture

### Web3

Web3 commonly describes applications that use blockchain-based assets, decentralized protocols, and user-controlled cryptographic credentials.

It is not a single protocol or universally agreed technical architecture.

### dApp Architecture

```text
                 USER
                  |
                  v
             WEB / MOBILE UI
                  |
                  v
               WALLET
                  |
                  v
            SIGNED REQUEST
                  |
                  v
             RPC PROVIDER
                  |
                  v
             BLOCKCHAIN
                  |
                  v
           SMART CONTRACT
                  |
          +-------+-------+
          |               |
          v               v
        EVENTS          STATE
          |               |
          v               v
       INDEXER         RPC READS
          |               |
          +-------+-------+
                  |
                  v
             APPLICATION
```

### Major Components

| Component | Role |
|---|---|
| Frontend | User interface |
| Wallet | Key management and transaction signing |
| RPC provider | Blockchain communication |
| Smart contract | On-chain application logic |
| Indexer | Makes blockchain data easier to query |
| Storage | Stores off-chain application data |
| Oracle | Supplies external information |
| Relayer | Submits transactions on behalf of users in supported designs |

### Wallet Types

**Hot wallet:** Connected to an online environment.

**Cold wallet:** Private keys are kept offline or in an isolated environment.

**Hardware wallet:** Dedicated device protecting signing keys.

**Custodial wallet:** A provider controls the keys on behalf of users.

**Non-custodial wallet:** Users control their own private keys or recovery mechanism.

Wallet security includes:

- Seed phrase protection.
- Hardware isolation.
- Phishing prevention.
- Transaction simulation.
- Address verification.
- Recovery procedures.
- Approval management.

### Account Abstraction

Account abstraction enables programmable account behavior beyond basic private-key-controlled accounts.

Possible features:

- Social recovery.
- Spending limits.
- Multi-signature policies.
- Session keys.
- Gas sponsorship.
- Batch transactions.
- Programmable authorization.

Ethereum's ERC-4337 is one prominent account-abstraction approach. Other networks may implement related functionality differently.

**Recall:** *A dApp is not only a smart contract; it is a complete application stack.*

---

## 21.9 Tokens and Digital Assets

### Token Fundamentals

A token is a digital representation of an asset, right, unit, or utility implemented under a blockchain's token model.

Token categories:

- Fungible tokens.
- Non-fungible tokens.
- Semi-fungible tokens.
- Governance tokens.
- Utility tokens.
- Security or asset-backed tokens, where legally applicable.

### ERC-20

ERC-20 is a widely used Ethereum token interface for fungible tokens.

Common functions:

- `totalSupply()`
- `balanceOf()`
- `transfer()`
- `approve()`
- `allowance()`
- `transferFrom()`

Applications:

- Stablecoins.
- Utility tokens.
- Governance tokens.
- Protocol assets.

### ERC-721

ERC-721 defines a common interface for non-fungible tokens.

Each token is individually identifiable.

Applications:

- Collectibles.
- Digital art.
- Membership credentials.
- Game assets.
- Asset representations.

An NFT does not automatically prove legal ownership of an associated real-world object or copyright.

### ERC-1155

ERC-1155 supports multiple token types within one contract.

It can represent:

- Fungible assets.
- Non-fungible assets.
- Semi-fungible assets.

It can also support batch operations.

### Token Lifecycle

```text
CREATE / MINT
      |
      v
DISTRIBUTE
      |
      v
TRANSFER / USE
      |
      v
REDEEM / BURN
```

Token design must consider:

- Supply rules.
- Ownership.
- Transfer restrictions.
- Permissions.
- Metadata.
- Upgradeability.
- Governance.
- Legal classification.

**Recall:** *ERC-20 = fungible; ERC-721 = unique assets; ERC-1155 = multiple token types.*

---

## 21.10 Decentralized Finance (DeFi)

### DeFi Fundamentals

DeFi uses blockchain protocols and smart contracts to provide financial functions without relying exclusively on traditional centralized intermediaries.

Major areas:

- Trading.
- Lending and borrowing.
- Stablecoins.
- Derivatives.
- Liquidity provision.
- Asset management.
- Payments.
- Insurance-like products.

### Automated Market Makers

AMMs use mathematical functions and liquidity pools to facilitate asset exchange.

A common constant-product model:

\[
x \times y = k
\]

Where:

- \(x\) = quantity of asset A.
- \(y\) = quantity of asset B.
- \(k\) = pool invariant.

If a trade increases one reserve, the other reserve changes to maintain the invariant, subject to fees and implementation details.

### Liquidity Pools

Liquidity providers deposit assets into a pool.

They may earn:

- Trading fees.
- Incentive rewards.
- Other protocol-defined income.

Risks include:

- Impermanent loss.
- Smart-contract vulnerabilities.
- Oracle manipulation.
- Liquidity shortages.
- Governance changes.

### Lending Protocols

Typical lending protocol functions:

- Supply collateral.
- Borrow assets.
- Calculate collateral ratios.
- Charge interest.
- Monitor liquidation thresholds.
- Liquidate undercollateralized positions.

**Collateralization ratio:**

\[
Collateralization =
\frac{Collateral\ Value}{Debt\ Value}
\]

A higher collateralization ratio generally provides a larger safety margin, although volatility, oracle accuracy, and protocol rules still matter.

### Liquidation

When collateral value falls below a protocol-defined threshold, liquidators may repay some debt and receive collateral according to protocol rules.

### Stablecoins

Stablecoins aim to maintain a reference value, often against a fiat currency.

| Type | Mechanism |
|---|---|
| Fiat-backed | Reserves held by an issuer or custodian |
| Crypto-collateralized | Overcollateralized crypto assets |
| Algorithmic | Supply and incentive mechanisms |
| Commodity-backed | Claims or representations linked to commodities |

Stablecoins carry issuer, reserve, redemption, legal, operational, smart-contract, and market risks.

### Oracles

Smart contracts cannot automatically access arbitrary external information.

An oracle provides external data to a blockchain application.

Examples:

- Market prices.
- Exchange rates.
- Weather.
- Sports results.
- Real-world event outcomes.

Oracle risks:

- Incorrect data.
- Manipulated sources.
- Stale updates.
- Single-source dependency.
- Compromised oracle infrastructure.

**Recall:** *DeFi = smart-contract financial services; AMMs trade; lending protocols collateralize; oracles connect external data.*

---

## 21.11 Layer 2 and Blockchain Scaling

### The Scalability Problem

Blockchain systems balance:

- Security.
- Decentralization.
- Throughput.
- Latency.
- Data availability.
- Execution cost.

The so-called blockchain trilemma is a useful conceptual model, not a mathematical law proving that only two properties can ever be achieved.

### Layer 1

Layer 1 is the base blockchain that maintains the underlying protocol state and security model.

Examples include Bitcoin and Ethereum.

### Layer 2

Layer 2 systems process transactions outside the base layer while relying on it for some security, settlement, or data-availability guarantees.

### Optimistic Rollups

Optimistic rollups generally assume submitted state transitions are valid unless challenged through a fraud-proof mechanism during a challenge period.

Typical architecture:

```text
USER TRANSACTIONS
        |
        v
ROLLUP SEQUENCER
        |
        v
EXECUTION / BATCHING
        |
        v
DATA COMMITMENT
        |
        v
LAYER 1
        |
        v
CHALLENGE / FINALIZATION
```

Examples include Optimism and Arbitrum.

### ZK Rollups

ZK rollups use validity proofs to demonstrate that a batch of state transitions follows the required rules.

```text
TRANSACTIONS
     |
     v
ROLLUP EXECUTION
     |
     v
STATE TRANSITION
     |
     v
GENERATE VALIDITY PROOF
     |
     v
VERIFY PROOF ON LAYER 1
     |
     v
ACCEPT STATE UPDATE
```

ZK rollups can offer strong correctness guarantees, but proof generation, data availability, withdrawal design, and finality still matter.

A validity proof does not automatically mean that every user can withdraw instantly.

### Sidechains

Sidechains are separate blockchains connected to another blockchain through a bridge or interoperability mechanism.

They generally have their own consensus and security assumptions.

A sidechain is not automatically secured by the main chain in the same way as a rollup.

### State Channels

State channels allow participants to conduct multiple interactions off-chain while periodically anchoring or settling results on-chain.

The Lightning Network is a prominent example of a payment-channel network built around Bitcoin.

### Scaling Comparison

| Approach | Main mechanism | Main consideration |
|---|---|---|
| Optimistic rollup | Fraud-proof model | Challenge period and proof systems |
| ZK rollup | Validity proofs | Proof generation and data availability |
| Sidechain | Separate consensus | Independent security model |
| State channel | Off-chain interactions | Participant and channel management |
| Plasma-style | Off-chain child chains | Exit and data-availability assumptions |

### Modular Blockchain Architecture

A modular blockchain separates functions such as:

- Execution.
- Settlement.
- Consensus.
- Data availability.

A system may use different components for each responsibility rather than implementing every function in one monolithic chain.

**Recall:** *Rollups inherit important security properties from a base layer; sidechains have separate security assumptions; channels move interactions off-chain.*

---

## 21.12 Interoperability and Cross-Chain Systems

### Why Interoperability Matters

Different blockchains maintain independent states and consensus mechanisms.

Interoperability allows assets, messages, and application operations to cross network boundaries.

### Bridges

A bridge connects two blockchain environments.

Common designs:

- Lock-and-mint.
- Burn-and-mint.
- Liquidity-based bridges.
- Light-client bridges.
- Validator or multisignature bridges.

### Lock-and-Mint Model

```text
CHAIN A
 User locks asset
       |
       v
Bridge contract
       |
       v
Cross-chain proof / message
       |
       v
CHAIN B
 Wrapped asset minted
```

When the asset returns, the wrapped representation is burned or otherwise retired and the original asset is released according to the bridge protocol.

### Bridge Risks

- Compromised validator keys.
- Incorrect message verification.
- Smart-contract bugs.
- Replay attacks.
- Incorrect finality assumptions.
- Liquidity shortages.
- Governance compromise.

### Cross-Chain Messaging

Cross-chain messaging can transfer instructions or data rather than assets.

Use cases:

- Governance.
- Cross-chain applications.
- Asset transfers.
- Synchronization.
- Protocol coordination.

**Recall:** *A bridge is a security-critical system, not merely a connection between two blockchains.*

---

## 21.13 Decentralized Identity and Governance

### Decentralized Identity

Decentralized identity systems aim to give individuals greater control over identifiers and credentials.

Key concepts:

- Decentralized Identifiers (DIDs).
- Verifiable Credentials (VCs).
- Issuers.
- Holders.
- Verifiers.
- Credential revocation.
- Selective disclosure.

Typical flow:

```text
ISSUER
  |
  | Issues credential
  v
HOLDER WALLET
  |
  | Presents proof
  v
VERIFIER
  |
  v
VERIFY SIGNATURE / STATUS
  |
  v
ACCEPT OR REJECT
```

A blockchain may be used for identifiers, public keys, or registry information. Personal credential data should not automatically be placed on a public blockchain.

### DAOs

A Decentralized Autonomous Organization coordinates participants through governance rules, smart contracts, and community processes.

Components:

- Membership.
- Governance tokens or credentials.
- Proposal system.
- Voting.
- Execution.
- Treasury.
- Timelock.
- Emergency controls.

### Governance Models

| Model | Description |
|---|---|
| Token voting | Voting power based on token holdings |
| One-person-one-vote | Equal voting power per verified participant |
| Delegated voting | Participants delegate voting rights |
| Reputation-based | Voting power based on reputation or contribution |
| Multisig governance | Required number of authorized signers approve actions |

DAOs face governance capture, low participation, voter concentration, bribery, and coordination risks.

**Recall:** *DIDs identify; credentials prove claims; DAOs coordinate governance.*

---

## 21.14 Privacy and Confidentiality

### Public Ledger Privacy

Public blockchains often expose transaction information permanently.

Even when addresses are pseudonymous, activity can be correlated through:

- Transaction graph analysis.
- Address reuse.
- Exchange records.
- Timing patterns.
- Network metadata.
- Known service addresses.

### Privacy Techniques

| Technique | Purpose |
|---|---|
| Zero-knowledge proofs | Prove statements without revealing underlying data |
| Stealth addresses | Reduce public linkage between recipients and transactions |
| Confidential transactions | Hide transaction amounts in supported systems |
| Mixers | Obscure transaction relationships |
| Ring signatures | Hide a signer among a group |
| Secure multi-party computation | Joint computation without revealing private inputs |
| Homomorphic encryption | Computation over encrypted data |

These techniques have different security, performance, regulatory, and usability properties.

### Privacy vs Compliance

Privacy engineering must account for:

- Data protection law.
- AML obligations.
- Sanctions compliance.
- Recordkeeping.
- Audit requirements.
- Lawful disclosure processes.

Privacy does not mean the absence of accountability.

**Recall:** *Pseudonymous does not mean anonymous.*

---

## 21.15 Blockchain Economics and Tokenomics

### Tokenomics

Tokenomics studies the economic design of a token and its surrounding system.

Important variables:

- Total supply.
- Circulating supply.
- Issuance schedule.
- Distribution.
- Utility.
- Demand.
- Incentives.
- Governance.
- Burning.
- Staking.
- Vesting.
- Liquidity.

### Supply Models

**Fixed supply:** A maximum issuance limit is defined.

**Inflationary:** New tokens are issued over time.

**Deflationary:** Mechanisms reduce circulating supply under specified conditions.

**Dynamic:** Supply changes based on protocol-defined mechanisms.

### Incentive Design

A blockchain's incentive model attempts to encourage participants to:

- Validate transactions.
- Maintain network availability.
- Provide liquidity.
- Report invalid behavior.
- Participate in governance.
- Protect network security.

Poorly designed incentives can lead to:

- Validator concentration.
- Sybil attacks.
- Short-term speculation.
- Governance capture.
- Economic exploits.

### Staking Economics

Staking returns may be influenced by:

- Total stake.
- Validator performance.
- Protocol issuance.
- Fees.
- Slashing.
- Token price.
- Liquidity restrictions.

A nominal staking yield is not equivalent to a guaranteed financial return.

**Recall:** *Tokenomics is mechanism design applied to digital assets and network incentives.*

---

## 21.16 Blockchain Security and Threat Modeling

### Threat Categories

| Layer | Example threats |
|---|---|
| Wallet | Seed theft, phishing, malicious signing |
| Application | Authentication and business-logic flaws |
| Smart contract | Reentrancy, access-control bugs |
| Protocol | Consensus attacks, network disruption |
| Bridge | Message verification compromise |
| Oracle | Price manipulation |
| Governance | Proposal manipulation, vote capture |
| Infrastructure | RPC compromise, key leakage |
| Supply chain | Malicious dependencies or build artifacts |

### Common Attacks

**51% attack:** An attacker obtains majority influence over the relevant consensus resource in a PoW system and may reorganize recent history or censor transactions. The exact capabilities depend on the protocol.

**Sybil attack:** An attacker creates multiple identities to influence a system that does not adequately account for identity duplication.

**Eclipse attack:** A node is isolated from honest network peers and fed manipulated network information.

**Replay attack:** A valid message or signature is reused in an unintended context.

**Oracle manipulation:** External data is manipulated to trigger incorrect contract behavior.

**Flash-loan attack:** Temporary uncollateralized liquidity is used within a transaction or sequence of transactions to exploit protocol assumptions.

### Security Controls

- Hardware-backed key protection.
- Multisignature authorization.
- Timelocks.
- Role-based permissions.
- Rate limits.
- Circuit breakers.
- Oracle aggregation.
- Invariant testing.
- Independent audits.
- Monitoring.
- Incident response.
- Secure deployment procedures.

### Incident Response

A blockchain incident response plan should consider:

1. Contract pause capability, if available.
2. Exposure and affected assets.
3. Compromised keys or credentials.
4. On-chain transaction tracing.
5. Governance and emergency authority.
6. Communication with users and exchanges.
7. Recovery and remediation.
8. Legal and regulatory obligations.

Not every protocol has an emergency pause mechanism. The availability and use of such controls must be considered during design.

**Recall:** *Blockchain security spans keys, contracts, consensus, economics, infrastructure, and governance.*

---

## 21.17 Blockchain Development Ecosystem

### Languages

| Language | Common ecosystem |
|---|---|
| Solidity | Ethereum and EVM-compatible networks |
| Vyper | EVM smart contracts |
| Rust | Solana and other blockchain ecosystems |
| Move | Aptos and Sui |
| Cairo | Starknet |
| Go | Blockchain clients and infrastructure |
| C++ | Blockchain nodes and protocol implementations |

### Development Frameworks

| Tool | Purpose |
|---|---|
| Foundry | Solidity development, testing, deployment |
| Hardhat | EVM development environment |
| Remix | Browser-based Solidity IDE |
| Truffle | Historical EVM development framework |
| Anchor | Solana program development |
| Move CLI | Move package and contract development |

### Infrastructure Tools

- Geth and Nethermind: Ethereum execution clients.
- Lighthouse and Prysm: Ethereum consensus clients.
- Bitcoin Core: Bitcoin full node.
- Anvil: Local EVM development node.
- Ganache: Local blockchain development environment.
- IPFS: Distributed content-addressed storage.
- The Graph: Blockchain data indexing.
- Block explorers: Transaction and state inspection.

### Testing and Security

- Foundry.
- Slither.
- Echidna.
- Mythril.
- OpenZeppelin Contracts.
- Tenderly.
- Static analysis.
- Fuzz testing.
- Formal verification tools.

### Storage Systems

Blockchain storage is expensive and often unsuitable for large files.

Off-chain storage options include:

- IPFS.
- Arweave.
- Conventional object storage.
- Distributed storage systems.

A contract may store a content identifier or cryptographic commitment rather than the entire file.

**Recall:** *On-chain state should be minimal, verifiable, and economically justified.*

---

## 21.18 Blockchain Applications Beyond Cryptocurrency

### Supply Chain

Blockchain can record product provenance, custody changes, and certification events.

```text
MANUFACTURER
      |
      v
DISTRIBUTOR
      |
      v
LOGISTICS
      |
      v
RETAILER
      |
      v
CUSTOMER
```

The ledger can improve traceability, but it cannot guarantee that incorrect physical-world data was not entered in the first place.

### Digital Identity

Applications include:

- Verifiable credentials.
- Educational certificates.
- Professional credentials.
- Identity attestations.
- Selective disclosure.

### Healthcare

Potential applications:

- Consent tracking.
- Audit trails.
- Data access logs.
- Credential verification.
- Cross-organization data integrity.

Sensitive health data should generally not be stored directly on a public blockchain.

### Financial Services

Applications:

- Tokenized securities.
- Digital asset custody.
- Cross-border transfers.
- Settlement automation.
- Collateral management.
- Trade finance.
- Stablecoin payments.

### Government and Public Services

Potential uses:

- Land registry integrity.
- Public procurement audit trails.
- Credential verification.
- Document notarization.
- Transparent grant distribution.

Blockchain is not inherently necessary for these applications. A conventional database may be cheaper, faster, and easier to govern when a trusted central operator already exists.

**Recall:** *Blockchain is useful when shared verification and multi-party coordination justify its complexity.*

---

## 21.19 Emerging Topics and Research Directions

### Zero-Knowledge Systems

Research areas:

- zk-SNARKs.
- zk-STARKs.
- Recursive proofs.
- Proof aggregation.
- zkVMs.
- Privacy-preserving computation.

### Restaking

Restaking allows staked assets or validator security mechanisms to support additional services.

Potential benefits:

- Shared economic security.
- New service models.
- Capital efficiency.

Risks:

- Correlated slashing.
- Complex risk dependencies.
- Validator concentration.
- Cascading failures.

### Account Abstraction

Research and development focus:

- Smart accounts.
- Programmable signing.
- Gas sponsorship.
- Recovery.
- Transaction batching.
- Session keys.

### Modular Blockchain

Modular architectures separate execution, consensus, data availability, and settlement responsibilities.

### Intent-Based Systems

An intent expresses a desired outcome rather than specifying every transaction step.

A solver or network of participants attempts to fulfill the user's intent.

Example:

```text
USER INTENT
"Exchange asset A for at least X units of B"
          |
          v
       SOLVERS
          |
          v
    ROUTE / LIQUIDITY
          |
          v
      EXECUTION
          |
          v
    VERIFIED RESULT
```

### Real-World Asset Tokenization

Real-world asset tokenization represents claims or interests associated with external assets through blockchain tokens.

Examples:

- Bonds.
- Fund shares.
- Real estate interests.
- Commodities.
- Receivables.

Critical requirements include legal enforceability, custody, ownership records, redemption rights, and regulatory compliance.

### AI and Blockchain

Potential intersections:

- Smart-contract security analysis.
- On-chain anomaly detection.
- Wallet risk analysis.
- Decentralized identity.
- Agent-controlled wallets.
- Verifiable AI computation.
- Data provenance.

AI-generated transactions and autonomous agents require strict authorization limits, spending controls, monitoring, and human oversight for high-impact actions.

**Recall:** *The frontier is not only faster blockchains; it is safer, more private, interoperable, and programmable coordination.*

---

## 21.20 Practical Labs and Project Portfolio

All labs should begin with local development networks, test assets, synthetic data, and non-production keys.

### Lab 1 — Cryptographic Hash Explorer

**Goal:** Understand hash functions and integrity.

Tasks:
- Hash text and files.
- Change one byte and compare output.
- Compare SHA-256 and Keccak-256.
- Build a simple hash chain.
- Detect modified records.

Deliverable: Hash integrity explorer.

### Lab 2 — Merkle Tree Implementation

**Goal:** Understand Merkle roots and inclusion proofs.

Tasks:
- Create leaf hashes.
- Build parent nodes.
- Generate a root.
- Produce a proof for one leaf.
- Verify the proof independently.

Deliverable: Merkle tree implementation.

### Lab 3 — Digital Signature Demonstrator

**Goal:** Understand asymmetric authorization.

Tasks:
- Generate a test key pair.
- Sign a message.
- Verify the signature.
- Modify the message.
- Observe verification failure.

Deliverable: Digital signature demonstrator.

Use established cryptographic libraries rather than implementing production cryptographic primitives yourself.

### Lab 4 — Simplified Blockchain

**Goal:** Understand block linking and validation.

Tasks:
- Define a block structure.
- Include previous block hash.
- Generate a block hash.
- Add transactions.
- Implement simple Proof of Work.
- Detect tampering.

Deliverable: Educational blockchain prototype.

### Lab 5 — Bitcoin UTXO Simulator

**Goal:** Understand UTXO transactions.

Tasks:
- Create sample UTXOs.
- Select transaction inputs.
- Generate outputs and change.
- Calculate transaction fees.
- Prevent double-spending in the simulator.

Deliverable: UTXO transaction simulator.

### Lab 6 — Solidity Smart Contract

**Goal:** Develop and deploy an EVM contract.

Tasks:
- Install Foundry or Hardhat.
- Write a storage contract.
- Compile bytecode.
- Deploy to a local network.
- Call contract functions.
- Inspect events and transactions.

Deliverable: A locally deployed smart contract.

### Lab 7 — Token Contract

**Goal:** Understand token interfaces.

Tasks:
- Create an ERC-20 test token.
- Implement transfer and allowance tests.
- Explore access control.
- Test mint and burn permissions.
- Review event logs.

Deliverable: Token contract with automated tests.

### Lab 8 — Smart Contract Security

**Goal:** Learn vulnerability identification.

Tasks:
- Study reentrancy using a local vulnerable example.
- Write a safer implementation.
- Run static analysis.
- Add invariant tests.
- Test unauthorized access.
- Document findings.

Deliverable: Security assessment report.

### Lab 9 — Wallet and dApp Integration

**Goal:** Build a simple Web3 application.

Tasks:
- Connect a browser wallet.
- Read contract state.
- Request a transaction signature.
- Submit a transaction.
- Display confirmation status.
- Handle rejected and failed transactions.

Deliverable: Minimal dApp.

### Lab 10 — AMM Simulator

**Goal:** Understand automated market makers.

Tasks:
- Implement constant-product pricing.
- Simulate trades.
- Calculate pool reserves.
- Add trading fees.
- Model liquidity provision.
- Explore impermanent loss.

Deliverable: AMM simulation.

### Lab 11 — Oracle and Lending Simulator

**Goal:** Understand external price dependencies.

Tasks:
- Generate synthetic price feeds.
- Calculate collateralization.
- Simulate price changes.
- Trigger liquidation thresholds.
- Introduce stale and manipulated price data.
- Test safeguards.

Deliverable: Lending and oracle risk simulator.

### Lab 12 — Layer 2 Architecture Study

**Goal:** Understand rollup processing.

Tasks:
- Compare optimistic and validity-proof systems.
- Trace transaction lifecycle.
- Study sequencer roles.
- Examine data availability.
- Compare withdrawal processes.
- Document trust assumptions.

Deliverable: Layer 2 architecture report.

### Lab 13 — Blockchain Explorer

**Goal:** Understand on-chain data.

Tasks:
- Connect to a local node or testnet RPC.
- Query blocks.
- Query transactions.
- Decode logs.
- Index contract events.
- Build transaction search.

Deliverable: Small blockchain explorer.

### Lab 14 — Payment and Blockchain Integration

**Goal:** Connect the concepts from Topic 20 and Topic 21.

Tasks:
- Model a payment represented by an on-chain transaction.
- Compare centralized ledger and blockchain ledger.
- Design a stablecoin settlement flow.
- Model custody and redemption.
- Identify AML and compliance boundaries.
- Compare transaction finality and reversibility.

Deliverable: Payment-to-blockchain architecture document.

---

## 21.21 Mastery Checklist

### Blockchain and Cryptography
- [ ] Explain blocks, hashes, and Merkle trees.
- [ ] Distinguish blockchain from distributed databases.
- [ ] Understand hash functions and digital signatures.
- [ ] Explain elliptic curve cryptography.
- [ ] Understand seed phrases and deterministic wallets.
- [ ] Explain zero-knowledge proofs.

### Distributed Consensus
- [ ] Explain Proof of Work.
- [ ] Explain Proof of Stake.
- [ ] Understand Byzantine fault tolerance.
- [ ] Distinguish consensus from data structures.
- [ ] Understand probabilistic and deterministic finality.
- [ ] Explain validator and miner incentives.

### Bitcoin and Ethereum
- [ ] Understand Bitcoin's UTXO model.
- [ ] Explain transaction inputs and outputs.
- [ ] Understand mining and confirmations.
- [ ] Explain Ethereum accounts and state.
- [ ] Understand gas and EVM execution.
- [ ] Distinguish execution and consensus layers.

### Smart Contracts and Web3
- [ ] Understand Solidity fundamentals.
- [ ] Explain storage, memory, and calldata.
- [ ] Understand events and contract logs.
- [ ] Explain wallet signing.
- [ ] Understand dApp architecture.
- [ ] Explain account abstraction.
- [ ] Understand ERC-20, ERC-721, and ERC-1155.

### DeFi and Scaling
- [ ] Explain AMMs and liquidity pools.
- [ ] Understand collateralized lending.
- [ ] Explain stablecoin mechanisms.
- [ ] Understand oracle dependencies.
- [ ] Distinguish optimistic and ZK rollups.
- [ ] Understand sidechain security assumptions.
- [ ] Explain state channels and bridges.

### Security and Economics
- [ ] Understand smart-contract vulnerabilities.
- [ ] Explain MEV and transaction ordering.
- [ ] Understand bridge and oracle risks.
- [ ] Understand tokenomics.
- [ ] Explain governance risks.
- [ ] Understand privacy limitations of public ledgers.

---

## 21.22 Quick Revision

| Concept | Core idea |
|---|---|
| Blockchain | Cryptographically linked distributed ledger |
| Block | Header and transaction data |
| Hash | Fixed-length cryptographic digest |
| Merkle tree | Efficient commitment to data collections |
| Digital signature | Cryptographic authorization |
| Consensus | Agreement on valid state and history |
| PoW | Consensus based on computational work |
| PoS | Consensus based on economic stake |
| PBFT | Byzantine fault-tolerant voting protocol family |
| DAG | Directed acyclic graph data structure |
| UTXO | Unspent transaction output |
| EVM | Ethereum smart-contract execution environment |
| Gas | Metering of execution resources |
| Smart contract | On-chain executable state machine |
| Wallet | Key and transaction authorization interface |
| dApp | Application interacting with decentralized protocols |
| ERC-20 | Fungible token interface |
| ERC-721 | Non-fungible token interface |
| ERC-1155 | Multi-token interface |
| AMM | Automated liquidity-based exchange |
| Oracle | External data interface |
| Rollup | Layer 2 transaction execution and settlement approach |
| ZK proof | Proof without revealing underlying secret data |
| Bridge | Cross-chain asset or message mechanism |
| DAO | Blockchain-enabled governance organization |
| Tokenomics | Economic design of a token ecosystem |
| MEV | Value extracted through transaction ordering and inclusion |

---

## 21.23 Transition to Next Topic

**Next: #22 · CLOUD & EDGE COMPUTING**

Blockchain development introduces distributed execution, replicated state, network protocols, cryptographic services, and infrastructure operations. Cloud and edge computing extend these concepts into scalable computing environments.

Planned areas:

1. Cloud computing fundamentals.
2. IaaS, PaaS, SaaS, and serverless.
3. Virtualization and containers.
4. Docker and Kubernetes.
5. Cloud networking.
6. Storage and distributed databases.
7. AWS, GCP, and Azure architectures.
8. Infrastructure as Code.
9. CI/CD and DevOps.
10. Observability and reliability engineering.
11. Edge computing and IoT.
12. Fog computing.
13. Cloud security and IAM.
14. Distributed edge AI.
15. Hybrid and multi-cloud architecture.
16. Practical cloud and edge engineering projects.

**Conceptual bridge:** Blockchain distributes trust and shared state across participants. Cloud computing distributes compute, storage, and services across infrastructure. Edge computing moves computation closer to devices, users, and physical processes.

