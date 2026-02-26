# Consensus & Security Layer Design

## Overview

This document defines the consensus mechanism, validator economics, and security
model for the Layer 1 chain. The design prioritises three properties in order:
**security > liveness > throughput**, while targeting performance that is
competitive with current-generation chains (10k+ TPS, sub-second finality).

---

## 1. Consensus Mechanism: Delegated Proof-of-Stake with BFT Finality (DPoS-BFT)

### Why DPoS-BFT?

| Property | Pure PoS (Ethereum) | Nakamoto PoW | DPoS-BFT (this chain) |
|---|---|---|---|
| Finality | ~12 min (probabilistic → slot) | ~60 min | **< 1 second (deterministic)** |
| TPS | ~30 (L1) | ~7 | **10,000–50,000** |
| Energy cost | Low | Extreme | **Negligible** |
| Validator count | ~900k | Pool-dominated | **100–200 active set** |
| Decentralisation | High | Medium (pools) | Medium-High (delegation) |
| Sybil resistance | Stake-weighted | Hash-power | **Stake-weighted + reputation** |

### Mechanism Details

**Block Production — Rotating Leader with Pipelining**

- Active validator set of **150 validators** (top 150 by delegated stake).
- Leader rotation every **slot (400ms)** using a deterministic VRF-based schedule.
- Leaders propose blocks; 3 blocks can be in-flight simultaneously (pipelining)
  to hide network latency.
- Target block size: **2 MB**, dynamically adjustable via governance.

**Finality — HotStuff-derived BFT**

- We use a **two-phase HotStuff variant** (similar to Aptos/Diem lineage) for
  single-round-trip finality.
- Finality is reached when **2/3+1 of the active validator set** sign the block.
- Deterministic finality in **< 800ms** under normal conditions.
- This means no reorgs, no uncle blocks, and instant confirmation for users and
  applications.

**Epoch Structure**

- 1 epoch = **7,200 slots (~48 minutes)**.
- Validator set recalculated at each epoch boundary.
- Stake snapshots taken at epoch start; delegation changes take effect next epoch.
- Epoch rewards distributed at epoch close.

### Why Not Pure Nakamoto/Longest-Chain?

Probabilistic finality is a terrible UX for payments, DeFi, and bridging. Users
and applications need to know a transaction is final, not "probably final after
N confirmations". Deterministic BFT finality solves this.

---

## 2. Validator Economics & Staking

### Becoming a Validator

| Parameter | Value |
|---|---|
| Minimum self-stake | 100,000 tokens |
| Maximum active set | 150 validators |
| Selection criteria | Top 150 by total delegated stake |
| Unbonding period | 21 days |
| Slashing (downtime) | 0.1% of stake per missed epoch |
| Slashing (double-sign) | 5% of stake + permanent jail |
| Commission range | 5%–20% of delegator rewards |

### Delegator Model

- Any token holder can delegate to a validator.
- No minimum delegation amount (lowers barrier to entry).
- Delegators share in rewards proportional to their stake, minus the validator's
  commission.
- Delegators are also subject to slashing (skin in the game), but at a reduced
  rate (50% of the validator's penalty).
- Liquid staking tokens (LSTs) are natively supported at the protocol level via
  a system contract — no third-party wrapper needed.

### Reward Distribution

- **Base inflation**: 4% annually in year 1, declining 0.5%/year to a floor of 2%.
- **Transaction fee split**: 50% burned, 30% to validators, 20% to protocol treasury.
- **MEV redistribution**: Proposer-builder separation (PBS) built in from day 1.
  MEV tips go 80% to the proposing validator, 20% to the treasury.

---

## 3. Security Model

### Attack Vectors & Mitigations

**1. 33% Attack (BFT Safety Threshold)**

- Attacker needs 33%+ of staked tokens to halt the chain.
- Mitigation: Token distribution ensures no single entity controls >10% at
  launch. Foundation stake is spread across multiple independent validators.
- Economic cost at $1B market cap: ~$333M to acquire 33%.

**2. Long-Range Attacks**

- Mitigation: Weak subjectivity checkpoints published every epoch to the
  protocol's social layer and embedded in the client.
- New nodes sync from a recent checkpoint, not genesis.

**3. Nothing-at-Stake**

- Not applicable with deterministic BFT — validators cannot vote on multiple
  forks simultaneously because there is only one canonical chain at all times.

**4. Validator Collusion**

- Mitigation: Validators must KYC with the foundation (optional — community
  governance can remove this requirement post-launch).
- Geographic and jurisdictional diversity requirements for the initial validator
  set.
- Monitoring infrastructure detects correlated downtime or voting patterns.

**5. Smart Contract Exploits**

- Native re-entrancy guard at the VM level.
- Formal verification tooling shipped with the SDK.
- Protocol-level rate limiting on high-value transfers (configurable per
  contract via governance).

### Network Security Parameters

| Parameter | Value |
|---|---|
| BFT safety threshold | 2/3+1 (101 of 150) |
| Minimum stake for safety | 33.4% of total staked |
| Finality guarantee | Deterministic (no reorgs) |
| Slashing enabled | Yes (day 1) |
| Encryption | TLS 1.3 for P2P, Ed25519 for signing |
| Address format | Bech32m (human-readable, error-detecting) |

---

## 4. Execution Environment

### Virtual Machine: WASM-based with EVM Compatibility Layer

**Why WASM (WebAssembly)?**

- Performance: 10–100x faster than EVM interpretation for compute-heavy tasks.
- Language diversity: Rust, AssemblyScript, C/C++ all compile to WASM.
- Industry standard: Backed by W3C, massive tooling ecosystem outside of crypto.
- Future-proof: WASM is the execution target for the broader web.

**EVM Compatibility**

- A precompiled EVM interpreter runs inside the WASM VM.
- Solidity/Vyper contracts can be deployed with zero modifications.
- Existing Ethereum tooling (Hardhat, Foundry, Remix) works out of the box.
- This captures the largest developer community while offering a superior native
  execution path.

### Parallel Execution

- Transactions declare their read/write sets (similar to Sui/Aptos object model).
- Non-conflicting transactions execute in parallel across all available CPU cores.
- Optimistic concurrency control with rollback on conflict.
- Target: **10,000–50,000 TPS** depending on transaction complexity.

### State Model

- Account-based (not UTXO) for developer familiarity.
- State stored in a **Merkle-Patricia Trie** with pruning for old state.
- State rent: accounts that are inactive for >1 year pay a small rent fee or are
  archived to cold storage (reclaimable).

---

## 5. Networking Layer

- **Gossip protocol**: Structured gossip using a Kademlia-derived DHT.
- **Block propagation**: Erasure-coded block chunks distributed in parallel
  (similar to Ethereum's DAS research), reducing propagation time to ~200ms for
  2 MB blocks.
- **Mempool**: Per-validator local mempools with priority fee ordering.
  No global mempool (reduces spam and front-running surface).
- **Light clients**: Protocol-native light client support using BFT finality
  proofs. A light client can verify any transaction with a single BFT quorum
  certificate — no need to sync the full chain.
