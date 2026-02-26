# Security Model & Settlement Architecture

> **Framework**: Polygon CDK Enterprise (ZK Rollup / Validium on Ethereum)
> **Previous version**: Custom DPoS-BFT consensus from scratch
> **Revised**: Inherited ZK validity proof settlement via CDK Enterprise

---

## Overview

We do NOT build a custom consensus mechanism. CDK Enterprise provides a
ZK validity proof security model that inherits Ethereum's security guarantees.
This document covers the security properties we inherit, the security
boundaries we must defend, and the threat model for the application layer.

---

## 1. Security Model: Inherited from CDK Enterprise + Ethereum

### How Settlement Works

```
Mortgage transaction on our chain
        │
        ▼
Sequencer orders and executes transactions
        │
        ▼
ZK prover generates validity proof for state transition batch
        │
        ▼
Validity proof posted to Ethereum L1 smart contract
        │
        ▼
Ethereum L1 verifies the ZK proof (cryptographic finality)
```

**Key property**: It is mathematically impossible to generate a valid ZK proof
for an invalid state transition. Unlike optimistic rollups (Arbitrum, OP Stack)
which assume validity and allow 7-day challenge windows, ZK proofs provide
**cryptographic certainty** that every batch of transactions was executed
correctly.

### What This Means for a Mortgage Chain

| Property | Value | Why It Matters |
|---|---|---|
| Finality type | **Cryptographic** (ZK proof verified on Ethereum) | Mortgage state changes are provably final |
| Reorg risk | **None** (once ZK proof is verified on L1) | No risk of mortgage status reverting |
| Data availability | **Configurable** (Validium for MVP) | Sensitive mortgage data not on public Ethereum |
| Settlement security | **Ethereum L1** (~$800B economic security) | Strongest settlement layer in crypto |
| Censorship resistance | Sequencer-controlled (semi-permissioned) | Acceptable — we control who transacts |

### Validium Mode (Recommended for Mortgage Chain)

In Validium mode, transaction data is stored off-chain by a permissioned
Data Availability Committee (DAC), while ZK proofs are posted to Ethereum.

**Why Validium for mortgages:**
- Mortgage data (even hashed) should not be on public Ethereum calldata.
- DAC members are institutional participants (lenders, servicers) who have
  a business interest in data availability.
- Significantly lower costs than posting all data to Ethereum.
- Privacy is a feature, not a limitation, for regulated financial data.

**DAC composition (recommended):**
- 3-5 institutional nodes (lenders, servicers, legal firms)
- Threshold: 2/3 majority must attest to data availability
- Each node: 4 cores, 16 GB RAM, 200 GB SSD

---

## 2. What We Do NOT Need to Build

| Custom L1 Component | CDK Enterprise Equivalent | Status |
|---|---|---|
| BFT consensus engine | ZK validity proofs + Ethereum finality | Inherited |
| Validator set management | Sequencer + CDK aggregator | Inherited |
| Staking / delegation | Not needed (ZK security, not stake-weighted) | N/A |
| Slashing logic | Not needed | N/A |
| VRF leader election | Single sequencer (us) | Inherited |
| P2P gossip protocol | CDK networking | Inherited |
| Light client protocol | ZK proofs are the light client proof | Inherited |
| Block propagation | CDK node sync | Inherited |
| Epoch management | CDK batching | Inherited |

**Critical insight**: ZK rollups have a fundamentally simpler trust model than
PoS chains. There are no validators to coordinate, no staking economics to
balance, no slashing to implement, no nothing-at-stake problems, no long-range
attacks. The ZK proof IS the security.

---

## 3. Threat Model (Application Layer — What We Must Defend)

Since the infrastructure layer is inherited, our security focus is entirely on
the application layer.

### 3.1 Sequencer Risks

**Single sequencer model** (CDK Enterprise default):

| Threat | Impact | Mitigation |
|---|---|---|
| Sequencer downtime | Transactions queue, no new blocks | Redundant sequencer (hot standby) |
| Sequencer censorship | Can refuse to include transactions | Acceptable for semi-permissioned chain (we control admission) |
| Sequencer front-running | Can reorder transactions | Low risk — mortgage transactions aren't MEV-extractable |
| Sequencer key compromise | Attacker controls tx ordering | HSM for sequencer keys; multi-sig rotation procedure |

**Why single sequencer is acceptable for a mortgage chain:**

Unlike a DeFi chain where MEV extraction is a major concern, mortgage
transactions are not time-sensitive or extractable. The sequencer cannot forge
transactions (ZK proofs would reject them) or steal funds (smart contract
logic enforces). The worst case is liveness disruption, which hot standby
mitigates.

### 3.2 Smart Contract Risks

| Threat | Impact | Mitigation |
|---|---|---|
| State machine bypass | Mortgage skips required stages | Formal verification of state transitions + audit |
| Access control bypass | Unauthorised role performs action | CDK Enterprise RBAC + contract-level guards + tests |
| Re-entrancy | Fund drainage | Solidity checks-effects-interactions + ReentrancyGuard |
| Integer overflow | Incorrect calculations | Solidity 0.8+ built-in overflow checks |
| Upgradability exploit | Malicious contract upgrade | Timelock + multi-sig for upgrades; transparent proxy |
| Oracle manipulation | Fake property valuation | Multi-source oracle with outlier detection |
| Document hash collision | Fake document attestation | SHA-256 + multiple attestation signers |

### 3.3 ZK Circuit Risks

| Threat | Impact | Mitigation |
|---|---|---|
| Unsound circuit | Fake KYC/affordability proof accepted | Specialist ZK audit + formal verification |
| Trusted setup compromise (Groth16) | Anyone can forge proofs | Use PLONK/Halo2 (universal setup) or well-attended ceremony |
| Proof replay | Reuse old proof for new application | Include nonce/mortgage-ID in circuit public inputs |
| Information leakage | Private inputs inferable from proof | Circuit design review; use established patterns |

### 3.4 Key Management

| Key | Holder | Protection |
|---|---|---|
| Sequencer private key | Operations team | HSM (AWS CloudHSM or dedicated) |
| Contract admin keys | Multi-sig (3-of-5) | Hardware wallets (Ledger) + timelock |
| Deployer key | Single use | Burn after deployment; admin transferred to multi-sig |
| Oracle relayer keys | Backend service | Rotating keys; rate-limited permissions |
| DAC node keys | Institutional partners | Each partner manages own key security |

---

## 4. Regulatory Security Alignment

### FCA Digital Securities Sandbox Requirements

CDK Enterprise features that align with FCA expectations:

| FCA Requirement | CDK Enterprise Feature |
|---|---|
| Audit trail | Immutable transaction log + event emission |
| Data privacy | Validium (off-chain data) + private explorer |
| Regulatory access | Selective disclosure for Regulator role |
| Compliance verification | ZK proofs for KYC/AML at the protocol level |
| Operational resilience | Redundant sequencer + Ethereum settlement |
| Client asset segregation | Per-borrower MIT tokens with role-gated access |

### Data Residency (UK GDPR / Data Protection Act 2018)

- **On-chain**: Only hashes, ZK proofs, and state transitions. No PII.
- **Off-chain (DAC)**: Transaction data stored by UK-based institutional nodes.
- **Document storage**: IPFS pinning via UK-based service or institutional DMS.
- **Right to erasure**: On-chain data is pseudonymous hashes; off-chain data
  can be deleted while preserving on-chain integrity (hash remains, data gone).

---

## 5. Security Parameters

| Parameter | Value |
|---|---|
| Settlement layer | Ethereum mainnet |
| Proof system | ZK validity proofs (Groth16 or PLONK) |
| Data availability | Validium (2/3 DAC attestation) |
| Sequencer model | Single + hot standby |
| Contract upgrades | Timelock (48h) + 3-of-5 multi-sig |
| Key storage | HSM for sequencer; Ledger for admin multi-sig |
| Encryption | TLS 1.3 for RPC; ECDSA (secp256k1) for signing |
| Address format | Ethereum-standard (0x...) |

---

## 6. Comparison: Old Plan vs. New Plan

| Dimension | Custom DPoS-BFT (old) | CDK Enterprise ZK (new) |
|---|---|---|
| Security budget | $333M to attack (at $1B FDV) | **$800B+ Ethereum economic security** |
| Finality | 800ms deterministic BFT | ZK proof finality on Ethereum (minutes, but cryptographic) |
| Attack surface | Consensus + VM + networking + state + bridge | **Smart contracts + ZK circuits only** |
| Audit scope | Full protocol (6+ months, $500K+) | Application layer only (~$100K-$150K) |
| Validator coordination | 150 validators to recruit and manage | **None** (single sequencer) |
| Staking economics | Complex tokenomics design | **Not needed** |
| Ongoing security | Monitor validators, slashing, upgrades | Monitor sequencer + contract upgrades |

**The attack surface reduction is the biggest security win.** A custom L1 has
thousands of potential failure modes across consensus, networking, VM, and
state management. CDK Enterprise reduces our attack surface to smart contracts
and ZK circuits — well-understood, auditable, and formally verifiable.
